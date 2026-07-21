# Zero OS — Five Snippets

Zero OS is closed-source. These five excerpts are published deliberately: each one is
short, self-contained, and shows a decision rather than a volume of code. They are the
parts I would want to be asked about.

---

## 1. The chokepoint

**The problem.** A language model with write access needs exactly one door, and that door
has to do the same six things in the same order every time — no skill gets to opt out,
reorder, or skip a step.

```ts
export async function invokeSkill<TInput, TOutput>(
  skillName: string,
  rawInput: TInput,
  ctx: SkillContext,
  options: InvokeSkillOptions = {},
): Promise<SkillInvocationResult<TOutput>> {
  const skill = getSkill(skillName)
  if (!skill) throw new SkillError(`Unknown skill: "${skillName}".`, 'unknown_skill')

  // Trust-level enforcement for agents. `restricted` rejects writes outright.
  if (options.trustLevel === 'restricted') {
    if (skill.sensitivity === 'high' || skill.sensitivity === 'destructive') {
      throw new SkillError(
        `Skill "${skill.name}" (sensitivity=${skill.sensitivity}) is not callable by a restricted agent.`,
        'trust_level_violation',
      )
    }
  }

  const inputParse = skill.inputSchema.safeParse(rawInput)
  if (!inputParse.success) {
    throw new SkillError(
      `Invalid input for skill "${skill.name}": ${summariseZodIssues(inputParse.error.issues)}`,
      'invalid_input',
    )
  }

  try {
    const handlerOutput = await skill.handler(inputParse.data, ctx)
    const outputParse = skill.outputSchema.safeParse(handlerOutput)
    if (!outputParse.success) {
      throw new SkillError(
        `Skill "${skill.name}" returned an output that does not match its outputSchema. ` +
          `This is a handler bug, not a caller bug.`,
        'invalid_output',
      )
    }
    // …
  } finally {
    // Best-effort write of the invocation log. Mirrors logAudit semantics —
    // observability failing must not turn a successful call into a failure.
    void writeInvocationRow({ /* actor, args, duration, cost, sandbox, success */ })
  }
}
```

**The judgment.** Three things here are deliberate:

- **Output is validated, not just input.** Most tool layers validate what the model sends
  and trust what the handler returns. A handler that drifts from its own schema is a bug
  that will otherwise surface as a confused model, three layers away from the cause. The
  error message names the culprit explicitly.
- **Logging lives in `finally` and is best-effort.** If the invocation log is down, a
  successful mutation must still be a success. This is the same call every mature audit
  system eventually makes, and it is better to make it on purpose at the start.
- **This module imports no LLM SDK.** Skills are pure functions over typed I/O. The model
  never touches this layer directly — the agent runtime calls it from inside its tool-use
  loop. That separation is what makes the whole security model possible.

---

## 2. You cannot forget to tag a dangerous action

**The problem.** Risk tags drive the admin gate. If tagging is manual, then the day
someone adds `record_payment` and forgets `riskTags: ['payment']`, money moves without an
admin ever seeing it. Safety that depends on remembering is not safety.

```ts
/** Effective risk tags = declared tags ∪ inferred from name/sensitivity. */
export function classifyRisk(skill: AnySkill): Set<SkillRiskTag> {
  const tags = new Set<SkillRiskTag>(skill.riskTags ?? [])
  const n = skill.name.toLowerCase()
  if (/(payment|refund|payroll|charge|payout|wire|transfer)/.test(n)) tags.add('payment')
  if (/(issue_invoice|post_invoice|issue_receipt|record_payment)/.test(n)) tags.add('payment')
  if (/(delete|void|cancel|remove|destroy|purge)/.test(n)) tags.add('delete')
  if (/(bulk|batch|mass|import_all|_all$|delete_all)/.test(n)) tags.add('bulk')
  if (/(send|email|sms|notify|message|dispatch)/.test(n)) tags.add('comms')
  if (skill.sensitivity === 'destructive' && tags.size === 0) tags.add('delete')
  return tags
}
```

**The judgment.** The set is a **union**, never an override. A skill author can add
tags; they cannot remove one the name implies. The failure mode is deliberately
asymmetric — a false positive means one extra confirmation click, a false negative means
an unreviewed payment. The redundancy is the point.

---

## 3. Deny by default, fail loud at boot

**The problem.** Every table exposed to the assistant is a potential leak. Hand-authoring
a safe column whitelist per table works right up until someone is in a hurry.

```ts
const NEVER_EXPOSE_SUBSTR = [
  'secret', 'token', 'password', 'passwordhash', 'nationalid',
  'ssn', 'passport', 'salary', 'wage', 'compensation', 'iban', 'birth',
] as const

function isHeuristicallyDenied(key: string, dataType: string): boolean {
  const k = key.toLowerCase()
  if (k.endsWith('enc')) return true   // encrypted-column convention (nationalIdEnc)
  if (dataType === 'json') return true // free-form blob can hide anything
  return NEVER_EXPOSE_SUBSTR.some((s) => k.includes(s))
}

export function deriveCatalogEntity(table: PgTable, opts: DeriveCatalogOptions): CatalogEntity {
  const orgColumn = all[opts.orgColumnKey ?? 'orgId']
  if (!orgColumn) {
    throw new Error(
      `deriveCatalogEntity(${opts.key}): table has no "${orgKey}" column — ` +
        `every catalog entity must be org-scoped.`,
    )
  }

  for (const [key, col] of Object.entries(all)) {
    if (structural.has(key)) continue
    if (denySet.has(key)) continue
    if (!forceSet.has(key) && isHeuristicallyDenied(key, col.dataType)) continue
    columns[key] = col
  }

  if (exposed.length === 0) {
    throw new Error(`deriveCatalogEntity(${opts.key}): no columns left to expose after deny rules.`)
  }
  // …
}
```

**The judgment.** It **throws in both directions**. A table with no org column throws
rather than being exposed unscoped. A table where the deny rules ate everything also
throws — a silently empty entity is a bug, not a safe default, and I would rather find it
at boot than watch the assistant claim "there is no data" forever.

The heuristics are a floor, not the whole story, so a separate build-time test enforces a
global backstop: no exposed column on *any* entity — derived or hand-authored — may match
the never-expose patterns. A future column that dodges the substring list still cannot
ship.

---

## 4. Winning the race, and losing it gracefully

**The problem.** Multiple worker processes consume the same event outbox. Two dispatchers
that both fan out the same event run every downstream recipe twice — and one of those
recipes sends email.

```ts
// Claim the row via conditional UPDATE so concurrent dispatchers don't
// double-fan-out. The RETURNING clause confirms we won.
const [claimed] = await withoutOrgScope(() =>
  db.update(automationEventOutbox)
    .set({
      processedAt: new Date(),
      processingAttempts: sql`${automationEventOutbox.processingAttempts} + 1`,
    })
    .where(and(
      eq(automationEventOutbox.id, notify.id),
      isNull(automationEventOutbox.processedAt),
    ))
    .returning(),
)

if (!claimed) return // someone else got it (or it's already done)

// …fan out…

// Outbound webhooks — fan the SAME event out to subscribed endpoints.
// Strictly best-effort + isolated: a webhook enqueue failure must not
// throw out of here (that would unclaim the event and re-dispatch recipes).
try {
  await fanOutToWebhooks({ eventId, orgId, eventKind })
} catch (err) {
  console.error('[dispatcher] webhook fan-out failed for event', eventId, err)
}
```

**The judgment.** The claim is a single atomic statement — the `WHERE processed_at IS
NULL` and the `RETURNING` together mean exactly one dispatcher proceeds, with no lock held
across the fan-out. Losers exit silently.

The webhook `try/catch` is the part worth reading twice. The retry design deliberately
*unclaims* a row on failure so the poller retries it. That is correct for recipe fan-out
and catastrophic for webhooks: a flaky customer endpoint would unclaim the event and
**re-run every recipe attached to it**, sending duplicate email because someone else's
server was down. Isolating it is a three-line fix for a bug that only appears in
production, under load, at the worst possible time.

Belt-and-braces on top: pg-boss enqueues use a singleton key per `(event, recipe)` pair
with a 60-second window, and a poisoned row gives up after five attempts rather than
hot-looping forever.

---

## 5. The subtlety that makes tenant isolation actually hold

**The problem.** Row-level security keys off a per-connection Postgres GUC. The
application has to set that GUC for the right unit of work, in a framework (Next.js App
Router) that gives you no single async boundary to hang it on — and if the scope is
missing, the query must return nothing rather than everything.

```ts
export function withOrg<T>(orgId: string, fn: () => T | PromiseLike<T>): Promise<T> {
  // We MUST start fn()'s work inside `storage.run` so that lazy query builders
  // (a bare `db.select()...` returns an unawaited thenable that only executes
  // when awaited) run while the org scope is still active. `storage.run(store,
  // () => db.x())` would return the thenable and EXIT the scope before it ever
  // executes → fail-closed. Wrapping in `Promise.resolve(fn())` adopts the
  // thenable from inside the scope (the adoption microtask inherits the ALS
  // context), so the query executes scoped.
  return storage.run({ orgId }, () => Promise.resolve(fn()))
}
```

**The judgment.** Drizzle query builders are lazy thenables. The obvious implementation —
`storage.run(scope, () => db.select()…)` — returns the *unexecuted* builder and exits the
scope before the query ever runs. Under FORCE RLS with an unset GUC, that query then
returns zero rows.

Which is the good news: the bug fails **closed**, not open. A missing scope produces an
empty result a developer notices immediately, never a cross-tenant leak. The whole design
is arranged so that every way of getting it wrong lands on the safe side.

Getting the scope to the query at all needed three different carriers for three different
server contexts — an `AsyncLocalStorage` wrap for explicit blocks and workers, a React
`cache()` holder for RSC render (where children fork from the request root and
`enterWith` doesn't reach them), and a `WeakMap` keyed by Next's per-request work-unit
store for Server Actions and route handlers (where the guard runs in a *child* frame and
the body runs in the parent). They are read in priority order so an explicit `withOrg`
block always wins over the ambient request scope.

None of that is elegant. It is the honest shape of the problem, and the alternative —
trusting every query to remember its `org_id` filter — is the thing RLS exists to make
unnecessary.

---

*Zero OS · built solo · frameworkzero.com*
