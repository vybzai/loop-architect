# Loop variant skeletons (Codex-native)

Three ready shapes. Pick the one matching the DOMAIN from the interview, then fill
the `<PLACEHOLDERS>` exactly as in `loop-template.md`. They differ only in
`<DOMAIN>`, `<AUDIT_DIMENSIONS>`, the ship step, and — for audit-only — by dropping
the fixing steps entirely. Each runs on any of the three substrates (S1 Goal / S2
automation / S3 `codex exec`); see the matrix at the bottom.

## Contents
- A. Improvement loop (UX/UI, perf, polish)
- B. Migration loop (dependency / API / framework upgrade)
- C. Audit-only loop (read-only; no code changes)
- Substrate × variant matrix
- Choosing the right variant

---

## A. Improvement loop

Use for: UX/UI quality, performance, polish, general code-quality sweeps. This is
the full template in `loop-template.md` — fix one item per iteration. Set:

- `<DOMAIN>` = e.g. "UX/UI quality and consistency" or "runtime performance".
- `<AUDIT_DIMENSIONS>` = the review lenses for the domain. For UX/UI:
  dead/duplicated affordances, states that never resolve, view-lifecycle bugs,
  theming/spacing/typography inconsistencies, broken empty/error/loading states,
  accessibility gaps, copy inconsistencies, logic that contradicts the UI. For
  perf: N+1 queries, unbounded allocations in hot paths, missing memoization,
  blocking I/O on the main thread, oversized assets, missing pagination.
- `<PRIORITY_DEFINITIONS>` = e.g. "P0=broken/misleading, P1=clear user harm,
  P2=polish".
- The ship step ships per the chosen policy; deploy only if the deployable part
  changed. `<TEST_CADENCE>` = `if tests were touched` (most fixes are local).

---

## B. Migration loop

Use for: bumping a dependency, moving off a deprecated API, framework upgrade,
language-version migration. The unit of work is a call site / module / package
rather than a "bug". The iteration-1 audit ENUMERATES the migration surface instead
of finding defects.

Differences from the template:
- `<DOMAIN>` = e.g. "migration from `<OLD>` to `<NEW>`".
- `<BRANCH_PREFIX>` = `migrate`.
- `<TEST_CADENCE>` = `always` (full suite) — a migration must preserve behavior, so
  run the FULL suite every iteration, not just touched tests. This matters even more
  under no-approval: a behavior regression would ship with no human to catch it.
- `<STOP_CONDITION>` = "no remaining usages of `<OLD>` and the build + full suite are
  green". Ensure it's reachable: some usages may be intentionally kept — mark those
  `wontfix` so the predicate can converge (and exclude `blocked` from it).

Iteration-1 audit phrasing (replaces step 1):
```
1. If the backlog file does NOT exist: create it, SEED <SEED_ITEMS>, then spawn at most 3 read-only `explore` subagents to ENUMERATE every usage of <OLD> across the codebase (grep + AST), group them into coherent migration units, and prioritize them (P0=blocks build or widely depended on; P1=public API surface; P2=internal/leaf usage). Wait for all; write deduped units. Make NO code changes. Then yield WITHOUT FIXING. Never re-run this enumeration once the backlog exists.
```

Optional batch enumeration with `spawn_agents_on_csv` (if the tool is available in
the session — fall back to a normal sequential `explore`+`executor` wave per unit if
not): once the surface is enumerated, write one row per migration unit to a CSV and
fan one `executor` per row (each calls `report_agent_job_result` once). Cap the batch
to `max_threads` (≤6 concurrent) and still keep one PR per unit on the merge side —
the goal is small, reviewable, revertible units, not a single mega-diff.

Step 3 (verify) emphasizes behavior preservation:
```
3. Fix ONLY that unit, spawning in sequence: (a) one `explore` to map the exact call sites; (b) one `executor` to apply the new API surgically and on-style; (c) VERIFY, max <MAX_REPAIR> attempts — `<BUILD_CMD>` must show <SUCCESS_SIGNAL> AND `<TEST_CMD>` (FULL suite) must pass, since the migration must preserve behavior; on exhaustion `git checkout --` and mark `blocked`; (d) one `code-reviewer` (read-only) on the diff for behavior changes/regressions; (e) apply only the real findings.
```

---

## C. Audit-only loop

Use for: a read-only review pass that PRODUCES a prioritized backlog but makes NO
code changes. Good as a first step before deciding whether to run an improvement
loop, or when the user only wants findings. No fixing, no shipping, no deploy — so
the never-approval blast radius is near zero (read-only `explore`/`code-reviewer`
agents can't write anyway).

Two sensible shapes — pick one with the user:
1. **One-shot audit (recommended):** run the audit once, write the backlog, post a
   summary, and END. Cleanest and cheapest. Maps to a single `codex exec` (S3) or a
   one-turn `/goal` (S1) — no loop machinery needed.
2. **Re-auditing watcher:** re-run the audit on a schedule to catch newly introduced
   issues (only useful if the codebase is actively changing). Use an S2 thread
   automation and dedupe against the existing backlog each pass; stop after N clean
   passes so it still converges.

One-shot audit-only body (drops the safety preamble's ship clauses since nothing
ships; keep the denylist for paranoia, though read-only agents enforce it):
```
You are running a one-time read-only <DOMAIN> audit of <PROJECT_ID>. Repo: <PROJECT_PATH> (<LAYOUT>). Make NO code changes. Produce a prioritized backlog of findings, then END.

BACKLOG FILE: <BACKLOG_PATH> (outside the repo; create the dir if needed). Each item: "### [P0|P1|P2] <id> — <title>" then bullets: Status (open), Area (files), Problem, Fix approach (suggested, not applied), Notes.

RUN ONCE: create the backlog file, then spawn at most 3 read-only `explore` subagents (depth 0; they must not spawn) to audit the codebase for: <AUDIT_DIMENSIONS>. Wait for all; write deduped, prioritized findings (<PRIORITY_DEFINITIONS>). Do NOT modify any code; do NOT commit; do NOT deploy. Follow <CONVENTIONS_FILE>; scope = <SCOPE>; never report on <OFF_LIMITS>.

STOP: after writing the backlog, post a summary (counts by priority + the top items) and END.

Begin.
```

Run it as a single `codex exec -s read-only "<body>"` (S3, cheapest), or paste it
into `/goal` (S1). For the re-auditing watcher (S2), replace "RUN ONCE" with "EACH
PASS: if the backlog exists, only APPEND newly found issues not already recorded
(dedupe by area+problem); otherwise create it and do the full audit", add the
`<COUNTER_PATH>` ceiling, and set a stop condition like "after N consecutive passes
with no new findings OR iter>=MAX_ITERS, tell the user to delete this automation and
stop" (the ceiling guarantees convergence even if the codebase never stops churning).

---

## Substrate × variant matrix

| | S1 Goal mode | S2 Thread automation | S3 `codex exec` loop |
|---|---|---|---|
| **A. Improvement** | default; one unit/turn, tokenBudget ceiling | survives the sitting; counter ceiling; worktree | headless box; `max_iters` + sentinel; `-s workspace-write` |
| **B. Migration** | objective must hold the full-suite cadence; watch the 4000-char cap (enumeration can be long) | good for long surfaces over days; full suite each wake | best for big surfaces; `spawn_agents_on_csv` for enumeration |
| **C. Audit-only** | one-turn `/goal`, no loop needed | re-auditing watcher only | one-shot `codex exec -s read-only` (cheapest) |

---

## Choosing the right variant

- Many heterogeneous defects to fix and ship → **A. Improvement loop**.
- A mechanical, behavior-preserving sweep over one API/dependency → **B. Migration
  loop** (full test suite always, `migrate/` branches, converge to zero usages,
  intentional keeps → `wontfix`).
- Just want findings, no changes → **C. Audit-only** (one-shot unless the codebase is
  actively churning, in which case an S2 watcher).

Then pick the substrate independently (Q0 / `design-principles.md#substrates`): the
variant decides WHAT the loop does; the substrate decides WHERE it runs and how it
wakes and stops.
