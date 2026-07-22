# Zero OS — Engineering Case Study

**Agentic infrastructure for a multi-tenant business platform.**
Architected and built solo. Running in production.

> **Zero OS itself is closed source.** This repository is the engineering account of
> how it is built: the architecture, the decisions, and the tradeoffs — plus
> **[five annotated code excerpts](zero-os-code-snippets.md)** from the parts that
> carry the security model.
>
> The capability layer described below has since been generalised into a standalone,
> installable, MIT-licensed library with 50 tests you can run —
> **[zero-guard](https://github.com/Adamsautomations/zero-guard)**. If you want to see
> the design executing rather than described, start there.
>
> ~334,000 lines of strict TypeScript across 28 modules, 149 SQL migrations,
> ~3,500 commits since August 2025.

![Zero OS architecture](zero-os-architecture.svg)

> **On how this was built.** One person, no team — and AI coding agents wrote a
> large share of the lines. I set the architecture, decide the tradeoffs, review
> and debug what comes back, and own every decision in this document. That is
> also why the emphasis throughout is on *enforced* invariants: when you direct
> agents at a codebase this size, the type system, the database and the test
> suite are what keep the design honest, because you cannot personally re-read
> 28 modules every week. Every claim below is checkable in the repository.

---

## The problem

Zero OS is a multi-tenant business platform — CRM, accounting, HR, email, inventory,
projects, calendar and more, on one shared data model. The product rule that shaped
every architectural decision is a single sentence:

> The assistant must be able to do **everything a user can do** — view, create, edit,
> delete, act — across **every** module.

That rule is easy to say and dangerous to implement. Give a language model write access
to a real business system and the naive version fails in four predictable ways:

1. **It invents numbers.** "Your overdue balance is €4,200" — sourced from nothing.
2. **It leaks.** Salaries, national IDs, IBANs, API tokens are all just columns.
3. **It acts irreversibly.** A model that can send email can send the wrong email to a
   real customer, once, permanently.
4. **It can't be audited.** When something goes wrong, there is no record of which tool
   ran with what arguments on whose behalf.

The thesis of Zero OS is that **agent safety is an architecture problem, not a prompt
problem.** Every mitigation below is enforced in code, in the type system, in the
database, or in a test that fails the build — not in an instruction the model is
politely asked to follow.

---

## The shape: four primitives, one runtime

Everything intelligent in the system is built from four primitives:

| Primitive | What it is |
|---|---|
| **Skills** | The typed toolbelt. Zod schema in, Zod schema out, a server-side handler. |
| **Agents** | Stateful workers with a model, a skill scope, a data scope, and a trust level. |
| **Recipes** | Deterministic event → condition → action pipelines. Support `wait`, branch, `run_agent`. |
| **Monitors** | Always-on background checks an agent owns, on a cadence, with auto-disable. |

One runtime, one AI SDK, model swappable per agent. The load-bearing constraint:

> **No module ever imports an LLM SDK directly.** Every action funnels through a single
> typed entrypoint.

This is what makes the rest of the architecture possible. If any module could reach for
a model on its own, there would be no chokepoint to secure.

---

## The read rail: the model never sees raw PII

Every readable table is exposed to the assistant as a **catalog entity** with a
deny-by-default column whitelist. Entities are usually derived from the Drizzle schema
rather than hand-authored, so new tables inherit the safety posture automatically:

- Columns ending in `Enc` (the encrypted-column convention) are dropped.
- Free-form JSON blobs are dropped — an unstructured payload can hide anything.
- Any column name containing `secret`, `token`, `password`, `nationalid`, `ssn`,
  `passport`, `salary`, `wage`, `compensation`, `iban`, or `birth` is dropped.
- A table with no org-scoping column **throws at construction** rather than being
  exposed unscoped.
- If the deny rules leave nothing to expose, that **also throws** — a silently empty
  entity is a bug, not a safe default.

Aggregation is deliberately kept away from the model. `count`, `aggregate`, `groupBy`
and `dateRange` are computed **server-side in SQL**. The model receives safe columns and
finished numbers; it never does arithmetic it could get wrong, and never receives a raw
row it could quote from.

The heuristics are a floor, not the whole story — so there is a **global build-time
test** that fails the deploy if *any* catalog entity, derived or hand-authored, exposes
a column matching the never-expose patterns. A future column that dodges the substring
list still can't ship.

---

## The write rail: one typed, gated, logged entrypoint

`invokeSkill()` is the single legitimate path from model to mutation. It is a fixed
pipeline that no skill can bypass or reorder:

```
lookup  →  validate in  →  trust gate  →  handler  →  validate out  →  log
```

1. **Lookup** — resolve the skill in a boot-time registry. Unknown name throws.
2. **Validate in** — the skill's Zod input schema. Bad arguments die here with field-level
   errors, before any business logic runs.
3. **Trust gate** — a `restricted` agent calling a `high` or `destructive` skill is
   rejected outright.
4. **Handler** — a *thin adapter* over an existing repository function. No new business
   logic lives in a skill. Every handler honours a `sandbox` flag with a deterministic
   mock, so agent runs can be dry-run.
5. **Validate out** — the skill's Zod output schema. A mismatch throws with an explicit
   message that this is a handler bug, not a caller bug.
6. **Log** — one row per invocation: org, skill, module, actor kind (user vs agent),
   actor id, run id, sandbox flag, success, error, truncated input/output, duration,
   and cost in cents.

Two details that matter more than they look:

**Logging is best-effort and never fails the call.** Observability breaking must not turn
a successful mutation into a failure. This mirrors audit-log semantics — the same
decision every mature audit system eventually makes.

**Logged payloads are size-capped.** A chatty skill can't blow up a row; oversized
payloads are replaced with a truncation marker that records the original size. Without
this, one verbose tool call can degrade the whole invocation table.

Sensitivity is declared per skill — `low` (read), `medium` (mutate one row), `high`
(sensitive), `destructive` (irreversible or large blast radius) — and enforced at call
time.

---

## The autonomy gate: two gates, two actors

This is the part most often described too simply, so here it is precisely. There are
**two distinct gates**, because there are two distinct actors.

**Gate 1 — the assistant (a human is driving).** Enforced server-side inside each tool's
execution, so neither the model nor the client can bypass it:

- **Read-only** blocks every write.
- **Cautious mode** confirms every action above `low` sensitivity.
- **Autonomous mode** confirms only deletions and destructive actions.
- **Payments and bulk operations always require an org admin**, regardless of mode. A
  non-admin's request goes to the approvals queue; an admin gets a fast inline confirm,
  because they *are* the approver.

Risk classification is deliberately redundant: effective risk tags are the union of what
the skill author **declared** and what is **inferred from the skill's name**. A skill
called `record_payment` is tagged `payment` even if whoever wrote it forgot. You cannot
un-tag a dangerous action by being careless.

**Gate 2 — agents (no human in the loop).** A per-agent `trust_level` crossed with
per-skill sensitivity. `restricted` is enforced hard at `invokeSkill`; `supervised` and
`autonomous` are arranged by the agent runtime *upstream* of execution, because an
approval has to happen before the call, not during it.

Gated actions park in an **approval queue** as diff-previewed rows — approve and run, or
deny. Unactioned approvals **expire after 7 days**, swept by the nightly maintenance pass
and propagated exactly like a rejection: the recipe run fails, a suspended agent task is
resumed with an explicit "this expired, do not retry" note, and the requester's
conversation says so. A forgotten request fails closed rather than lingering as a live
grant.

That sweeper is recent, and the gap it closed is worth stating. The 7-day `expiresAt` was
written from the beginning but **nothing ever read it** — the column only made the inbox
render "stale". A separate job already failed the *waiting task*, so nothing hung; but the
approval row itself stayed `pending` indefinitely, and a pending approval is still
actionable. An admin could have opened a month-old request and green-lit a payment drafted
against facts that had since changed. An authorisation with no expiry is the wrong default
for a system that claims deny-by-default.

---

## The event backbone: transactional outbox

40+ event types across every module, delivered through a transactional outbox:

```
module action (emitEvent inside its own transaction)
   → outbox row
   → dispatcher (LISTEN/NOTIFY hot path + 30s poll fallback)
   → pg-boss (durable, at-least-once, retry with backoff)
   → recipes · monitors · agents
```

Events are written **in the same transaction as the mutation**. No commit, no event —
the two can't diverge.

The dispatcher is stateless and idempotent, so multiple worker processes can run in
parallel:

- Each outbox row is claimed with a **conditional UPDATE that returns the row only if we
  won the race**. Losers exit silently. No double fan-out.
- pg-boss enqueues use a **singleton key per (event, recipe) pair** with a 60-second
  window — belt-and-braces against a poll-vs-notify race slipping past the claim.
- A failed fan-out **unclaims the row** so the poller retries it, but gives up after 5
  attempts so a poisoned row can't hot-loop forever.
- Cross-org enumeration runs on an explicit bypass path; per-row processing then re-enters
  that row's org scope. The privilege boundary is narrow and deliberate.
- Outbound webhook fan-out is **isolated in its own try/catch** — a webhook failure must
  not throw out of the handler, because that would unclaim the event and re-dispatch every
  recipe attached to it.

That last point is the kind of bug that only shows up in production at 3am. It's handled.

Recipe runs are a durable state machine: append-only step log, re-runnable from the failed
step, version-pinned so an edit to a recipe doesn't retroactively change a run in flight.

---

## Two backstops

Safe by construction, not by prompt alone.

**The honesty layer.** An always-sent system prompt with a hard rule: state only
tool-derived facts. On an empty read, say "there is no data" — never fill the gap. Never
fake success; return an explicit empty or blocked result. Tool names are humanised in the
UI (`email.send` becomes "Send an email"), tense-aware and localised, so no raw
identifiers ever reach a user's screen.

This is the one mitigation that *is* a prompt — which is exactly why it isn't trusted
alone.

**Row-level security.** Postgres RLS is `ENABLE`d and `FORCE`d on every org-scoped table,
with an isolation policy keyed off a per-connection context variable set by the auth
layer. An unset context yields **zero rows and rejected writes** — fail-closed. The
application connects as a role that is subject to FORCE RLS; a separate bypass role
exists only for admin, org-switching, identity bootstrap and cross-org workers.

The point: a missing or wrong org filter in application code **cannot** leak or mutate
across tenants. The database enforces isolation independently of the code above it. A
dedicated test proves two-org isolation, `WITH CHECK` enforcement, and fail-closed
behaviour.

---

## Invariants enforced by tests, not discipline

Architecture decays unless something mechanical defends it. These run in CI:

| Test | Invariant it defends |
|---|---|
| data-catalog | No entity exposes a secret or PII column |
| skills | Every skill's schemas and sensitivity are well-formed |
| assistant-access | Module access is honoured per skill |
| RLS | Two-org isolation, `WITH CHECK`, fail-closed on unset context |
| UI/assistant parity | **Every mutating capability is reachable both as a skill and as a UI action** |

That last one deserves emphasis. "The assistant can do everything a user can do" is not a
slogan here — it is a test that fails the build. Ship a UI action without its skill and
CI stops you.

---

## Tradeoffs I made, and would make again

**Owned auth instead of a provider.** The core is ~430 lines — session, password and
magic link (Argon2id, opaque session IDs in signed cookies, CSRF double-submit, rate
limiting); `src/platform/auth` is ~1,560 lines across 15 files once TOTP/MFA, API tokens
and route guards are counted. No JWTs anywhere — revocation is a row delete instead of a
key-rotation problem.

**Deny-by-default over allow-by-default, everywhere.** More friction when adding a table;
far less chance of a silent leak. Every place I had the choice, I took the version that
fails loudly at boot over the one that fails quietly in production.

**One AI SDK abstraction, model swappable per agent.** No framework owns the agent loop
(see below).

**Nine separate encryption keys, one per sensitive domain**, for blast-radius isolation —
HR PII, mail credentials, SIP credentials, data-box credentials, bank feeds, AI provider
keys, MFA secrets, webhook secrets and payment-gateway secrets never share a key. A
compromise of one never forces rotating the others.

**A generic resource framework.** Modules declare resources as config; the framework
generates list, create, detail, edit, server actions, audit hooks, soft delete and CSV
export. This is the lever that keeps a 28-module platform maintainable by one person.

### What I'd change

- The trust×sensitivity matrix is enforced in **two places** — `restricted` at the
  execution chokepoint, `supervised`/`autonomous` upstream in the agent runtime. It
  works, but the enforcement story would be easier to reason about if the whole matrix
  resolved at one layer.
- The assistant turn is **client-anchored**: if the browser closes mid-stream the turn
  aborts and its database writes roll back. The module event path is transactionally
  sound, but this path needs the same guarantee.
- The architecture document has drifted from the implementation as the system grew. A
  stale source of truth is worse than an honest changelog. Partly addressed: `§13a` now
  records what the AI-provider decision actually shipped as, rather than editing the
  original decision to match. The drift is real and the fix is incremental.
- **A column can promise something no code enforces.** The 7-day approval expiry was
  written, stored and displayed for months before anything read it. The lesson generalises
  past that one bug: a value that only ever feeds a UI label looks identical to a value
  that enforces a rule. Worth an audit of every other `expiresAt`-shaped column in the
  schema, since nothing structural stopped this one.
- **Extracting the capability layer into [zero-guard](https://github.com/Adamsautomations/zero-guard)
  and writing unit tests against it surfaced two more of exactly this shape** — bugs a type
  checker cannot see. `invokeSkill` returned an invocation id of `''` with a comment claiming
  it was "filled in below"; nothing filled it in, so every invocation was unlinkable to its
  run. And the catalog's searchable-column heuristic anchored on `(^|_)`, matching `full_name`
  but not `fullName` — so with camelCase keys, every compound name column was silently absent
  from the assistant's search. Both fixed. The recurring theme is the whole reason the tests
  exist: the failures that survive a type system are the ones where the code runs fine and
  quietly does the wrong thing.

---

## Why not LangChain or LangGraph

This was decided up front and written down, not rationalised afterwards. `@langchain/*`
appears in the original architecture document's **explicitly excluded** list, replaced by
a single provider-agnostic AI SDK.

Two reasons:

**Consolidation.** The predecessor system had four parallel AI stacks. The goal was one
abstraction across providers, with the model swappable per agent.

**The safety model needs to own the loop.** The core invariant — *no module imports an
LLM SDK; every action funnels through one typed, gated, logged entrypoint* — only holds
if I control what happens between the model deciding to act and the mutation landing. A
framework that owns the agent loop would have to be bent into that shape, and a bent
framework is worse than a small amount of code you fully understand.

What the frameworks would genuinely have given me: durable execution and checkpointing.
I built that anyway — the recipe runner is a durable state machine with an append-only
step log, re-run from the failed step, and version pinning.

Where the comparison lands honestly:

| Zero OS | Closest framework equivalent | Difference |
|---|---|---|
| Skills | Framework tools | Typed both directions, gated at a single chokepoint |
| Recipes | Graph / state machine | Durable, version-pinned, re-runnable from failure |
| Agents | Framework agents | Plus a data scope and a trust level |
| Monitors | *no clean equivalent* | — |
| `invokeSkill()` + trust×sensitivity gate | *nothing equivalent* | The actual differentiator |

The frameworks solve orchestration. The hard part of putting an agent in a real business
system isn't orchestration — it's the capability-security model around it. That part I
had to build regardless.

---

*Zero OS — the operating system for the whole company.*
*Architected and built solo, directing AI coding agents. frameworkzero.com*
