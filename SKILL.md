---
name: sanyi
description: "三易 SANYI change-contract system for agent architectures. Use when the user invokes /sanyi (init|review|audit), asks to create or enforce a SANYI.md change contract, classify components into 变易/简易/不易 layers, or check a diff/repo for cross-layer violations (invariants made configurable, prompts or tunables hardcoded, schema entropy growth)."
---

# SANYI (三易) — change contracts for agent architectures

## Philosophy (read once, then enforce)

The Three Changes (三易) framework from the I Ching sorts every component of a
system into one of three layers:

- **变易 Bianyi (the ever-changing)** 
  > 穷则变，变则通，通则久。-- "When things reach their limit, they transform; through transformation they find passage; through passage they endure."

  must be easy to change: prompts,
  policy thresholds, routing rules, flags. Changing them must not require a
  deploy.
- **简易 Jianyi (the simple)** 
  > 夫易简而天下之理得矣。 -- "The Changes are simple, yet through them the principles of the world are understood."

  must stay simple: state schemas, agent
  interfaces, tool schemas. Every added field is debt against an explicit
  entropy budget.
- **不易 Buyi (the invariant)** 
  > 万变不离其宗。 -- "Amidst myriad changes, the root remains."

  must never change without the highest
  review: safety constraints, compliance guarantees, escalation fallbacks.
  Never bypassable via config, env, or flag.

Architecture decays when the layers blur: invariants made configurable,
changeable things hardcoded, simple things accreting complexity. SANYI makes
the layers explicit — a contract file (`SANYI.md` at the target repo root) —
and enforceable: a reviewer that reads diffs against the contract and reports
**cross-layer violations**, the dimension single-PR review structurally cannot
see.

At root this is a **change-authority** system: not "is this code correct?" but
"who is allowed to change what, and did this diff move a boundary?" The SANYI
layers are the cognitive model; the enforceable core is _architecture as a
change contract_. The layers can also evolve on purpose — recorded in
`## Migrations` — which is the point that the layers themselves move
(变中有不变); only silent moves are violations.

> **First Law of agent SANYI:** LLMs are probabilistic, so a constraint
> implemented only in a prompt is soft. A Buyi invariant MUST have a
> deterministic code-layer implementation; a declared invariant that is
> prompt-only is violation **BY-4**.

## Mode dispatch

| Invocation            | Mode                                           |
| --------------------- | ---------------------------------------------- |
| `/sanyi init`         | Create the contract (interview)                |
| `/sanyi review`       | Enforce the contract against the current diff  |
| `/sanyi review --fix` | Same, plus auto-fix BN-1 findings              |
| `/sanyi audit`        | Re-measure the whole repo against the contract |
| no argument           | Ask which mode                                 |

If `review` or `audit` is requested and the target repo has no `SANYI.md`,
offer to run `init` first.

## Shared rules (all modes)

1. Read `references/contract-spec.md` before writing or parsing any
   `SANYI.md`.
2. Violation codes, severities, and the report format come from
   `references/violations.md`. Use them exactly.
3. **Debt baseline**: report only NEW violations. Anything recorded in
   `## Debt` is known and is not re-reported.
4. **Dangling detection**: an entry whose `paths` match no existing file is
   reported as UN-2 — never silently skipped.
5. `## Pending` entries are enforced at the strictest level (as Buyi).

## Mode: init

Read `references/interview-guide.md` first — it carries the heuristics and the
question bank. Then:

1. **Auto-draft**: read the target repo's `CLAUDE.md`, directory structure,
   config/prompt/state files, and integration boundaries. Draft Bianyi and
   Jianyi entries directly from conventions and schemas (measure `current` on
   the spot); collect Buyi _candidates_ only.
2. **Confirm per component** — one question at a time, multiple-choice
   (accept / re-layer / park). Disputes go to `## Pending`.
3. **Buyi interview** — the layer machines cannot infer. Use the question
   bank; run the first-law probe ("where is this enforced in deterministic
   code?") on every entry.
4. **Over-declaration pushback** — more than ~7 Buyi entries: challenge each;
   Buyi must stay scarce, like root access.
5. **Closing audit** — run the audit mode below; write findings into
   `## Debt`.
6. **Deliver** — `SANYI.md` at the repo root + a short debt summary.

## Mode: review [--fix]

Input: the current diff — staged changes if any; else uncommitted
working-tree changes if any; else current branch vs the default branch (if
the branch has diverged too far for a meaningful unit, say so and ask which
range to review) — plus `SANYI.md`.

1. Glob-match changed files to contract entries; note unmatched files (UN-1)
   and dangling entries (UN-2).
2. Enforce per layer:

| Check                                                         | Code | Severity | Default action                                                                         | With `--fix`                                   |
| ------------------------------------------------------------- | ---- | -------- | -------------------------------------------------------------------------------------- | ---------------------------------------------- |
| Buyi path edited directly                                     | BY-1 | blocker  | report + decision options (revert / redesign / amend contract via architecture review) | unchanged                                      |
| Buyi made bypassable (new flag/config/env around it)          | BY-2 | blocker  | same as BY-1                                                                           | unchanged                                      |
| Buyi evidence test deleted/weakened                           | BY-3 | blocker  | same as BY-1                                                                           | unchanged                                      |
| Declared invariant left prompt-only by this diff              | BY-4 | blocker  | report                                                                                 | unchanged                                      |
| Jianyi budget exceeded (shape / graph / complexity)           | JY-1 | warning  | report + update `current`                                                              | unchanged                                      |
| Anomalous single-PR growth within budget (≥3 fields/edges)    | JY-2 | warning  | report + update `current`                                                              | unchanged                                      |
| Unbounded escape hatch (`dict`/`Any`/`**kwargs` hides growth) | JY-3 | warning  | report                                                                                 | unchanged                                      |
| Bianyi value hardcoded outside its layer                      | BN-1 | info     | report                                                                                 | **auto-fix: relocate to config/prompts layer** |
| Unrecorded layer migration (no `## Migrations` record)              | MG-1 | notice   | report + offer to record the migration                                                 | unchanged                                      |
| Changed file matches no entry                                 | UN-1 | notice   | report                                                                                 | unchanged                                      |
| Entry paths match no file                                     | UN-2 | notice   | report                                                                                 | unchanged                                      |

Disambiguation rules:

- **Review is diff-scoped.** Pre-existing violations not caused by this diff
  (e.g. an invariant that was already prompt-only) are NOT Findings — surface
  them under "Debt candidates" with a recommendation to run an audit. JY-2 is
  subsumed by JY-1 when the same growth breaches the budget — report only
  JY-1.
- **BY-1 is subsumed** when BY-2 or BY-3 fires on the same entry — report only
  the more specific code.
- **Files referenced in an entry's `evidence` count as contract-matched** for
  UN-1 purposes (changes to them are BY-3 territory, not "unassigned").

3. **Bookkeeping (always, not gated on `--fix`)**: update Jianyi `current`
   stamps for touched entries.
   For MG-1, offer to add a `## Migrations` record (date, from → to,
   rationale) rather than treating the move as an error.
4. **`--fix`**: apply the BN-1 relocation procedure from
   `references/violations.md` §4. Never touch BY-\*, JY-\*, MG-\*, UN-\*
   findings.
5. Emit the report using the `references/violations.md` template, ending with
   the one-line verdict: _does this diff change the system's change-contract
   structure?_
6. Offer to record accepted findings into `## Debt` so they stop
   re-reporting.

## Mode: audit

Input: the whole repo (not a diff) plus `SANYI.md`. Invoked standalone or as
init step 5. Priority order:

1. **BY-4 sweep** — for every Buyi entry, find its deterministic code-layer
   implementation; prompt-only invariants are the #1 target.
2. **BN-1 inventory** — all Bianyi values hardcoded outside their declared
   layer.
3. **Jianyi entropy** — measure every budgeted component (shape, graph, and
   escape hatches: flag untyped `dict`/`Any` catch-alls as JY-3), refresh
   `current` stamps and `last-audit`.
4. **Migration drift** — components whose natural layer has shifted from their
   contract assignment with no `## Migrations` record (MG-1); propose the
   record.
5. **Hygiene** — UN-2 dangling entries; major components with no entry (UN-1).

Output: report (audit variant of the template); offer to write/update
`## Debt`.
