# Loop template — the invariant body + three substrate wrappers

Codex has no native `/loop`. Fill every `<PLACEHOLDER>` from the interview
answers (see `SKILL.md`), then emit **one** artifact matching `<SUBSTRATE>`:
- **S1 — Goal mode:** paste the filled body into `/goal` as the objective.
- **S2 — Thread automation:** use the filled body as the durable wake prompt.
- **S3 — `codex exec` loop:** run the filled body under the shell wrapper.

The body is identical across substrates — only the wrapper and the wake/stop
mechanics differ. This is the IMPROVEMENT / bug-sweep / migration shape (it fixes
items). For an audit-only loop, see `variants.md` (it drops the fixing steps).

## Placeholder map

| Placeholder | From | Notes |
|---|---|---|
| `<SUBSTRATE>` | Q0 | S1 Goal / S2 automation / S3 `codex exec` — picks the wrapper |
| `<PROJECT_ID>` | derived | short human name of the project |
| `<DOMAIN>` | Q2 | what the loop improves (e.g. "UX/UI quality") |
| `<PROJECT_PATH>` | Q1 | absolute repo path |
| `<LAYOUT>` | Q1 | where the relevant code lives |
| `<STOP_CONDITION>` | Q7 | measurable, reachable end state |
| `<BACKLOG_PATH>` | derived | `~/.codex/<project>-<domain>-loop/backlog.md`, OUTSIDE the repo |
| `<COUNTER_PATH>` | derived | sibling `iter-count` file (S2/S3 iteration ceiling) |
| `<SEED_ITEMS>` | Q6 | short list referenced in step 1 |
| `<SEED_ITEMS_DETAIL>` | Q6 | full seed items, implementable as-is |
| `<AUDIT_DIMENSIONS>` | derived from Q2 | what the audit explorers look for |
| `<EVIDENCE_LADDER>` | derived from Q2/Q5 | evidence levels for this loop; default ladder is static → build/test → runtime/browser → deploy → real-world observed → customer/legal/operator approved |
| `<PRIORITY_DEFINITIONS>` | Q5 | what P0/P1/P2 mean here |
| `<BUILD_CMD>` | Q3 | exact build command |
| `<SUCCESS_SIGNAL>` | Q3 | machine-checkable: real exit code / specific line |
| `<TEST_CMD>` | Q3 | exact test command |
| `<TEST_CADENCE>` | Q3 | "if tests were touched" OR "always" (full suite) — see note |
| `<MAX_REPAIR>` | Q3 | integer cap on self-repair attempts (default 3) |
| `<SHIP_POLICY>` | Q4 | PR-only OR auto-merge+deploy |
| `<SHIP_STEP>` | Q4 | pick EXACTLY ONE ready line from "Ship step" below |
| `<BRANCH_PREFIX>` | Q4 | e.g. `fix`, `chore`, `migrate` |
| `<VCS_CONVENTIONS>` | Q4 | commit/PR format from AGENTS.md, optional Co-Authored-By |
| `<DEPLOY_TRIGGER>` | Q4 | which component change triggers deploy |
| `<DEPLOY_CMD>` | Q4 | deploy command + health check |
| `<SCOPE>` | Q5 | in-scope boundary |
| `<OFF_LIMITS>` | Q5 | files/areas to never touch |
| `<DENYLIST>` | Q5 | destructive commands that must NEVER run |
| `<PACING>` | Q8 | per-substrate cadence |
| `<TOKEN_BUDGET_OR_CAP>` | Q8 | `tokenBudget` (S1) or `max_iters` (S2/S3) |
| `<CONVENTIONS_FILE>` | derived | `AGENTS.md` |
| `<LOOP_DIR>` | derived | the backlog's directory (`dirname <BACKLOG_PATH>`); holds the counter + STOP sentinel |
| `<S2_CEILING>` | derived | empty for S1/S3; for S2, the ITERATION CEILING block (below) |

**Runtime tokens** — resolved by the loop at run time, do NOT fill these now:
`<id>` (the picked backlog item's id), `<touched files>`, `<last error>`.

`<TEST_CADENCE>`: use `if tests were touched` for an improvement/bug-sweep loop
where most fixes are local, or `always` (full suite every iteration) when behavior
preservation matters — a migration, or any project where the user said tests
should always gate the ship. A migration loop should almost always be `always`;
the migration variant hardcodes the full suite (see `variants.md`).

---

## THE INVARIANT LOOP BODY (fill, then wrap per substrate)

The SAFETY PREAMBLE below assumes the worst case (no approval prompts, full access).
If the target machine's `~/.codex/config.toml` actually gates actions, you may soften
its first sentence to match — but always keep all four brakes.

```
SAFETY PREAMBLE: You run with no approval prompts and full disk + network access. Nothing external will stop a bad command. Your only brakes are: the verify-before-ship gate, the subjective→blocked valve, the destructive-action denylist, and the bounded repair cap. Honor all four every iteration. NEVER run: <DENYLIST>. If an item seems to require one, mark it `blocked` and move on.

You are autonomously improving <PROJECT_ID>'s <DOMAIN>. Repo: <PROJECT_PATH> (<LAYOUT>). Work ONE issue per iteration with explicit subagent spawning, verify it, ship it per policy, and continue until <STOP_CONDITION>.

BACKLOG FILE: <BACKLOG_PATH> (outside the repo so it is never committed; create the dir if needed). It is your ONLY memory — re-read it fresh every iteration and tolerate context compaction. Each item: "### [P0|P1|P2] <id> — <title>" then bullets: Status (open/in-progress/done/blocked/blocked-on-proof/deferred/needs-decision/wontfix), Area (files), Problem, Fix approach, Evidence needed, PR, Notes.

INTENT COMPILER: the user may have given ambition rather than a full checklist. Preserve the broad objective. Infer likely workstreams from the repo and context (UX, performance, reliability, tests, docs, deploy, trust, security, data, proof) and let the audit generate concrete goals. Do not narrow to the easiest passing subset.

EVIDENCE LADDER: <EVIDENCE_LADDER>. Every item must state the strongest evidence it needs. "Implemented" is not always "ready." If an item requires real-world observation or human/legal/customer/operator approval, implement the safe instrumentation/proof surfaces you can, but do NOT fake the proof; mark it `blocked-on-proof` or `needs-decision` with the exact evidence route.

SUBAGENT DISCIPLINE: you are at depth 0; spawned agents are depth 1 and must NOT spawn further (max_depth=2). Spawn at most 3 agents in parallel and never exceed 6 concurrent (max_threads=6). Use the read-only `explore`/`critic`/`code-reviewer` agents and the `executor` agent for implementation (AGENTS.md reserves `worker` for team/swarm mode — do NOT use `worker` here). Wait for each spawned agent before the next — no orphans. If a spawn fails or the cap is hit, do the step inline rather than queueing.

EACH ITERATION:
1. If the backlog file does NOT exist: create it, SEED <SEED_ITEMS>, compile the fuzzy intent into likely workstreams, then spawn READ-ONLY `explore` subagents (at most 3 in parallel, each scoped to a distinct area or dimension) to audit the codebase for: <AUDIT_DIMENSIONS>. Wait for all; merge, dedupe, prioritize their findings (<PRIORITY_DEFINITIONS>) into the backlog, and assign each item an Evidence needed value from the evidence ladder. Make NO code changes. Then RESCHEDULE/YIELD WITHOUT FIXING — the next wake starts fixing; this is the human's review window. Never re-run this audit once the backlog exists.
2. Otherwise: re-read the backlog fresh. Pick the highest-priority `open` item (P0>P1>P2; oldest first). Mark it `in-progress` immediately.
3. Fix ONLY that item, spawning subagents in sequence (wait for each): (a) one `explore` to map the exact code/call-sites; (b) one `executor` to implement the smallest on-style diff per <CONVENTIONS_FILE>; (c) VERIFY in a BOUNDED self-repair loop, max <MAX_REPAIR> attempts — run `<BUILD_CMD>` (GREEN only if <SUCCESS_SIGNAL>) and, <TEST_CADENCE>, `<TEST_CMD>` (must pass); if red, make ONE more surgical fix and retry; after <MAX_REPAIR> failures, `git checkout -- <touched files>`, mark the item `blocked` ("verify failed after <MAX_REPAIR> repairs: <last error>"), and move on. NEVER weaken, skip, delete, or comment out a test, and NEVER change the success signal, to force green; (d) one `code-reviewer` (read-only) to adversarially review `git diff` for correctness/regressions/contract consistency; (e) apply ONLY the real findings (re-verify within the cap if you change code).
4. If GREEN after review: <SHIP_STEP> Mark the item `done` with the PR link.
5. If the fix needs a subjective PRODUCT/taste/behavior/irreversible decision you cannot infer from existing patterns: mark it `needs-decision` with a one-line question, DON'T guess, move on. If the fix is implemented but the required evidence is real-world observation or external approval that you cannot safely produce, mark it `blocked-on-proof` with the exact proof route and next safe action.
6. Append any newly discovered in-scope issues to the backlog.

CONSTRAINTS: one issue per iteration; never commit/push/merge/deploy unverified code; never weaken/skip/delete tests to force green; surgical on-style diffs only; never touch <OFF_LIMITS> or unrelated code; follow <CONVENTIONS_FILE> and the project's conventions; scope = <SCOPE>; append only in-scope items; don't re-run the audit once the backlog exists.

<S2_CEILING>
STOP AUDIT: before ending, write a "Stop Audit" section in the backlog classifying every immediate P0/P1 item as `shipped`, `blocked-on-proof`, `deferred`, or `needs-decision`, with the evidence/proof route. Do not claim completion from intent or partial progress.

STOP: when <STOP_CONDITION> (or the iteration ceiling is hit), write the Stop Audit, post a final summary, and END — do not continue. <STOP_WRAPPER> Otherwise continue (<PACING>).

SEED — <SEED_ITEMS_DETAIL>.

Begin.
```

`<STOP_WRAPPER>` is substrate-specific — substitute one verbatim:
- **S1:** `The goal's completion criteria are now satisfied; treat the goal as complete.`
- **S2:** `Tell the user to pause/delete this automation in the Automations pane so it stops firing.`
- **S3:** `Write the STOP sentinel file so the wrapper loop breaks: \`touch <LOOP_DIR>/STOP\` (<LOOP_DIR> = the backlog's directory).`

---

## S1 — Goal mode wrapper

Paste the filled body as the `/goal` objective. The objective text is BOTH the
starting prompt AND the completion check. Codex has **no separate auto-checker**:
the agent itself marks the goal complete (via its goal tool) when the objective is
met — which is exactly what the S1 `STOP_WRAPPER` line instructs — so the stop
condition must read as explicit completion criteria. The `tokenBudget` ceiling is
enforced by the system separately. Note: the per-item `blocked` written into the
backlog is just a cell value the loop moves past; it is NOT Codex's goal-level
`blocked` status — never mark the whole goal `blocked` because one item is stuck.

```
/goal <the filled invariant body, with the S1 STOP_WRAPPER line>
```

Then, when prompted (or via the goal controls), set **`tokenBudget = <TOKEN_BUDGET_OR_CAP>`**
as a hard ceiling. Control it with the pause/resume/edit/clear buttons above the
composer.

**Hard constraint: the objective must be ≤4000 chars.** Measure the filled body.
If it overflows, apply this **trim order** and re-measure after each step:
1. Drop the worked example (it never goes in the objective anyway).
2. Fold `<AUDIT_DIMENSIONS>` to a terse comma list.
3. Inline each `<SEED_ITEMS_DETAIL>` to a single line.
4. Compress the subagent-discipline paragraph to one sentence ("depth 0, ≤3
   parallel, ≤6 concurrent, wait for each").
Never drop the safety preamble, the verify gate, the blocked valve, the repair
cap, or the stop condition. If it still won't fit, fall back to S2/S3 (no cap).

---

## S2 — Thread automation wrapper

The filled body is the durable wake prompt. Create the automation by asking Codex,
in the SAME thread you want it to run in:

> "Set up an automation on this thread that re-runs the following prompt every
> `<PACING>` (use `approval_policy="never"` if org policy allows). Prompt: «the
> filled invariant body, with the S2 STOP_WRAPPER line»"

Or open the create flow via the `codex://automations` deep link. The durable
prompt re-reads the backlog fresh each wake and does ONE item per fire; empty runs
auto-archive to Triage.

Add an **iteration ceiling** (no native budget): the `<S2_CEILING>` placeholder in
the invariant body (it sits just before the STOP line, and is empty for S1/S3)
becomes this block — so the ceiling is wired in by construction, not by remembering
to paste it:

```
ITERATION CEILING: read the integer in <COUNTER_PATH> (treat missing as 0), increment it, write it back. If it is >= <TOKEN_BUDGET_OR_CAP>, post a summary, tell the user to delete this automation, and stop.
```

On stop, the prompt must tell the user to pause/delete the automation (it will not
self-delete). Recommend running it in an isolated git worktree, not the live
checkout.

---

## S3 — `codex exec` shell wrapper

Fully headless. The body runs under `codex exec resume --last` (stateful — carries
prior context, but the body is self-contained so resume is an optimization, not a
dependency). The body's S3 STOP_WRAPPER writes a `STOP` sentinel the wrapper greps.

```bash
#!/usr/bin/env bash
set -euo pipefail
LOOP_DIR="$(dirname "<BACKLOG_PATH>")"        # ~/.codex/<project>-<domain>-loop
STOP="$LOOP_DIR/STOP"
LOG="$LOOP_DIR/loop.log"
MAX_ITERS=<TOKEN_BUDGET_OR_CAP>
PROMPT='<the filled invariant body, with the S3 STOP_WRAPPER line>'

mkdir -p "$LOOP_DIR"; rm -f "$STOP"
i=0
while [ ! -f "$STOP" ] && [ "$i" -lt "$MAX_ITERS" ]; do
  i=$((i+1))
  echo "$(date '+%F %T') iter $i" >> "$LOG"
  # least privilege: workspace-write. Escalate to danger-full-access ONLY if Q3/Q4
  # prove network/deploy is required. NOTE: the `resume` subcommand does NOT accept
  # `-s/--sandbox` (it errors) — set the sandbox via `-c sandbox_mode=...` instead.
  if [ "$i" -eq 1 ]; then
    codex exec -s workspace-write "$PROMPT" 2>>"$LOG"
  else
    codex exec resume --last -c sandbox_mode=workspace-write "$PROMPT" 2>>"$LOG"
  fi
  sleep <PACING>      # e.g. 30; or 0 for a tight loop
done
echo "$(date '+%F %T') loop ended at iter $i (stop=$( [ -f "$STOP" ] && echo sentinel || echo max_iters ))" >> "$LOG"
```

Run it: `chmod +x loop.sh && ./loop.sh`. Watch it: `tail -f "$LOG"`. Stop it:
Ctrl-C, kill the PID, or `touch "$STOP"`. To outlive logout, wrap in a launchd
plist (`launchctl load ~/Library/LaunchAgents/<label>.plist`; stop with
`launchctl unload`). Run it in an isolated git worktree so a bad iteration can't
corrupt the primary checkout.

---

## Ship step (pick EXACTLY ONE for `<SHIP_STEP>`, per Q4)

Substitute one of these verbatim. Never emit both, and never leave a deploy clause
in the PR-only variant. PR-only is the recommended default for unattended
substrates (S2/S3).

- **PR-only** (human is the merge gate):
  `ship per policy (PR-only): branch \`<BRANCH_PREFIX>/<id>\` off main, commit (<VCS_CONVENTIONS>), push, open a PR with \`gh pr create\`, and STOP at the PR — do NOT merge or deploy.`

- **Auto-merge+deploy** (typed-back opt-in only):
  `ship per policy (auto): branch \`<BRANCH_PREFIX>/<id>\` off main, commit (<VCS_CONVENTIONS>), push, \`gh pr create\`, then \`gh pr merge --merge --delete-branch\`. If <DEPLOY_TRIGGER> changed: run \`<DEPLOY_CMD>\` + health check.`

If the user picked PR-only, drop `<DEPLOY_TRIGGER>`/`<DEPLOY_CMD>` from the
placeholder map — they're unused.

---

## Filled example (illustrative, NEVER a default)

This shows a finished S3 `codex exec` loop for an improvement domain. Do NOT copy
these paths/commands into another project — they are illustrative. (For S1, the
same `PROMPT` string is what you'd paste after `/goal`; for S2 it's the automation
wake prompt.)

```bash
#!/usr/bin/env bash
set -euo pipefail
LOOP_DIR="$HOME/.codex/example-app-ux-loop"
STOP="$LOOP_DIR/STOP"; LOG="$LOOP_DIR/loop.log"; MAX_ITERS=40
PROMPT='SAFETY PREAMBLE: You run with no approval prompts and full disk + network access. Nothing external will stop a bad command. Your only brakes are: the verify-before-ship gate, the subjective→blocked valve, the destructive-action denylist, and the bounded repair cap. NEVER run: force-push, history rewrite, rm -rf outside the build dir, DB migrations against any non-local DB, secret rotation, or network writes to prod APIs. If an item seems to require one, mark it `blocked` and move on.

You are autonomously improving Example App'\''s UX/UI quality and consistency. Repo: /path/to/example-app (frontend under app/, shared components under components/). Work ONE issue per iteration with explicit subagent spawning, verify it, ship it per policy, and continue until no open/in-progress P0/P1 items remain.

BACKLOG FILE: $HOME/.codex/example-app-ux-loop/backlog.md (outside the repo so it is never committed; create the dir if needed). It is your ONLY memory — re-read it fresh every iteration. Each item: "### [P0|P1|P2] <id> — <title>" then bullets: Status (open/in-progress/done/blocked/wontfix), Area (files), Problem, Fix approach, PR, Notes.

SUBAGENT DISCIPLINE: you are depth 0; spawned agents are depth 1 and must not spawn (max_depth=2). At most 3 parallel, never exceed 6 concurrent (max_threads=6). Wait for each before the next.

EACH ITERATION:
1. If the backlog file does NOT exist: create it, SEED the two P0 items below, then spawn at most 3 read-only `explore` subagents to audit for: dead/duplicated affordances, states that never resolve, view-lifecycle bugs, theming/spacing/typography inconsistencies, broken empty/error/loading states, accessibility gaps, copy inconsistencies, logic that contradicts the UI. Wait for all; write deduped, prioritized findings (P0=broken/misleading, P1=clear UX harm, P2=polish). Make NO code changes. Then yield WITHOUT FIXING — the next wake starts fixing. Never re-run this audit once the backlog exists.
2. Otherwise: re-read the backlog fresh. Pick the highest-priority `open` item (P0>P1>P2; oldest first). Mark `in-progress`.
3. Fix ONLY that item, spawning in sequence (wait for each): (a) one `explore` to map the exact code; (b) one `executor` to implement the smallest on-style diff per AGENTS.md; (c) VERIFY, max 3 repair attempts — `xcodebuild ... build` must end with "** BUILD SUCCEEDED **"; if tests were touched, the test scheme must pass; after 3 failures, `git checkout --` the touched files, mark `blocked`, move on. Never weaken/delete a test to force green; (d) one `code-reviewer` (read-only) on `git diff`; (e) apply only real findings.
4. If GREEN: ship per policy (PR-only): branch `fix/<id>` off main, commit per AGENTS.md, push, `gh pr create`, STOP at the PR — do NOT merge or deploy. Mark `done` with the PR link.
5. If the fix needs a subjective PRODUCT/taste/behavior decision you cannot infer from existing patterns: mark `blocked` with a one-line question, do NOT guess, move on.
6. Append any newly discovered in-scope issues.

CONSTRAINTS: one issue per iteration; never commit unverified code; never weaken/skip/delete tests to force green; surgical on-style diffs only; never touch unrelated code; follow AGENTS.md; scope = UX/UI quality and consistency only; don'\''t re-run the audit once the backlog exists.

STOP: when no open/in-progress P0/P1 items remain (counting only `open`/`in-progress`, never `blocked` or `wontfix`), post a final summary and END. Write the STOP sentinel: `touch $HOME/.codex/example-app-ux-loop/STOP`. Otherwise continue.

SEED — [P0] dashboard-empty-state: the primary dashboard has an empty state with no next action. Area: app/dashboard/. [P0] artifact-preview-missing: generated documents are listed but cannot be previewed before handoff. Area: components/artifacts/.

Begin.'

mkdir -p "$LOOP_DIR"; rm -f "$STOP"; i=0
while [ ! -f "$STOP" ] && [ "$i" -lt "$MAX_ITERS" ]; do
  i=$((i+1)); echo "$(date '+%F %T') iter $i" >> "$LOG"
  if [ "$i" -eq 1 ]; then codex exec -s workspace-write "$PROMPT" 2>>"$LOG"
  else codex exec resume --last -c sandbox_mode=workspace-write "$PROMPT" 2>>"$LOG"; fi
  sleep 30
done
echo "ended at iter $i" >> "$LOG"
```

## After emitting

Append the handoff note: the loud safety posture banner (no-approval + full
access; brakes = verify gate, blocked valve, denylist, repair cap; for auto-merge,
"this loop will push, merge to main, and deploy without asking"), the backlog
path, the stop condition, the ship policy, and the per-substrate monitor/stop
commands. Remind: the backlog markdown is hand-editable and re-read fresh; the run
is session/run-scoped and token-costly.
