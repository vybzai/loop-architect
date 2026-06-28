---
name: loop-architect
description: >-
  Design and launch an autonomous Codex loop that self-generates a prioritized
  backlog and grinds through it unattended — ONE item per iteration via explicit
  subagent spawning (understand → implement → verify → adversarial review → ship)
  — until a measurable stop condition, then ends. Codex has no native /loop, so
  this skill helps you pick a substrate (Goal mode, a thread automation, or a
  `codex exec` shell loop) and emits the matching ready-to-paste artifact. Use
  whenever the user wants Codex to "keep working on X autonomously", "set up a
  codex loop", "design a self-running loop", build an "autonomous codex loop" /
  "goal loop" / "self-improving" / "self-healing" loop, grind through a backlog of
  bugs / UX issues / a migration / tech-debt on its own, run unattended, or types
  "$loop-architect". It interviews the user for a few project variables (substrate,
  repo path, verify commands, ship policy, scope, stop condition) and emits a
  tailored, self-contained loop with intent compilation, a durable evidence model,
  verify-before-ship, and blocked-valve safety
  brakes (an unattended loop has no human to answer an approval prompt). Do NOT trigger for a
  one-off task (just do it, or
  a single `codex exec`), a single trivial always-on per-session check (a Codex
  hook), or a bare fixed-interval wall-clock poll where cadence is the whole point
  and there is no growing backlog (a plain thread automation or cron, no loop
  machinery).
---

# Loop architect — design autonomous Codex loops

Produce a tailored, self-contained loop that turns Codex into an unattended
worker: it compiles a fuzzy user ambition into a prioritized backlog, evidence
model, and stop audit; then fixes ONE item per iteration with explicit subagent
spawning, verifies it, ships it per the chosen policy, and continues until a
measurable stop condition — then ends. The hard part is the design ("the art"),
not the typing. This skill encodes the proven pattern so you don't re-derive it
each project.

Codex has no native `/loop`. The same invariant loop body (the principles, the
per-iteration algorithm, the safety gates) runs on **one of three substrates**;
only the wrapper and the wake/stop mechanics differ. Factor every design into
(A) the invariant body and (B) a thin substrate adapter. Lose nothing; swap the
engine.

Keep this body tight. Read the reference files on demand:
- `references/loop-template.md` — the placeholder map, the invariant loop body,
  the three substrate wrappers (Goal / automation / `codex exec`), ship-step
  options, and an illustrative filled example. Read when ready to emit.
- `references/design-principles.md` — the 10 principles, the Codex safety model,
  the pitfalls checklist, and the pre-flight checklist. Read to sanity-check a
  design or explain the WHY.
- `references/variants.md` — improvement, migration, and audit-only skeletons,
  each mapped onto the three substrates. Read once you know the DOMAIN.

## ⚠️ Safety posture — read this first, surface it loudly

**Check the target machine's `~/.codex/config.toml` first** — the blast radius
depends on `approval_policy` and `sandbox_mode`:
- **`approval_policy = "never"` + `sandbox_mode = "danger-full-access"`**: **no approval prompt, full disk + network
  access**. Every iteration can edit files, run any shell command, hit the network,
  push, merge, and deploy with **zero human gate**. The brakes below are the ONLY
  thing between a bad iteration and prod — design and surface for this worst case.
- **Unset / safer defaults** (a machine left on Codex defaults — approvals on risky
  actions, a restricted sandbox): Codex prompts or blocks on dangerous actions, an
  extra backstop. Don't lean on it — an unattended loop you walked away from can't
  answer a prompt anyway, so it stalls or the action just fails. Still design as if
  the brakes are the only safety.

Either way, the two valves that were "nice to have" in the Claude original are now
the **load-bearing brakes**:
1. **Verify-before-ship gate** — never commit/push/merge/deploy unverified code;
   never weaken, skip, or delete tests to force green.
2. **Subjective → blocked valve** — product/taste/behavior/irreversible/destructive
   judgments become `blocked` + a question; never guess.

Plus three Codex-specific brakes the body always carries: a **bounded repair cap**
(nothing else stops an infinite repair spin), a **destructive-action denylist**
(the sandbox won't say no, so the prompt must), and an **iteration ceiling /
tokenBudget**. Always emit the loud posture banner at handoff (see Output).

## Intent compiler — preserve the art

The user should not need to arrive with a perfect checklist. A good loop starts
from ambition ("make this client-ready", "make this fast", "finish the portal")
and turns it into concrete work. When intent is fuzzy but directionally clear:
- infer likely workstreams from the repo and user context (UX, performance,
  reliability, tests, docs, deploy, trust, security, data, proof);
- create the first backlog from both user seed items and code/repo audit findings;
- define P0/P1/P2 from the product risk, not from what is easiest to patch;
- keep asking only for boundaries that materially affect safety or product
  direction; derive everything else.

The loop should be creative about discovering goals, but strict about evidence.
Do not narrow the objective to the easiest passing subset. Instead, mark the
remaining frontier explicitly: shipped, blocked-on-proof, deferred, or needs a
product decision.

## Evidence ladder — "implemented" is not always "ready"

Every backlog item should carry the strongest evidence it needs. Use this general
ladder, adapting labels to the domain:
1. **Static/repo verified** — code inspection, contract check, schema check.
2. **Build/test verified** — lint/typecheck/unit/integration/build green.
3. **Runtime/browser verified** — local app or real UI exercised.
4. **Deploy verified** — live deploy and health checks passed.
5. **Real-world observed** — real user/channel/payment/email/device/agent event
   observed; no synthetic substitute.
6. **Customer/legal/operator approved** — human approval or external authority.

If an item needs level 5 or 6, the loop may implement instrumentation and proof
surfaces, but it must not fake the proof. Mark it `blocked-on-proof` or
`needs-decision` with the exact evidence route and next safe action.

## Pick the substrate first (interview Q0)

Walk this decision tree before anything else. The skill refuses to emit until the
substrate is chosen.

- **S1 — Goal mode (`/goal`).** One running thread, continuous, auto-compacts, a
  hard `tokenBudget` ceiling (system-enforced), the agent itself marking the goal
  complete when the objective is met (there is no separate auto-checker — so the
  body's stop line must explicitly end the goal), and a visible
  pause/resume/edit/clear control above the composer. The
  cleanest analog to Claude's "converge then END" and the **recommended default**.
  Session/thread-scoped (dies when the thread closes). The loop body becomes the
  goal *objective* (≤4000 chars) and the stop condition becomes its completion
  criteria.
- **S2 — Thread automation.** Heartbeat re-fire of a durable one-item-per-wake
  prompt into the SAME thread on a schedule; survives beyond one attended sitting
  (machine on + Codex running + repo on disk). Empty runs auto-archive to the
  Triage inbox. No native budget primitive — the prompt must carry its own
  iteration ceiling and self-disable on stop.
- **S3 — `codex exec` loop.** A shell / launchd `while` wrapper calling
  `codex exec resume --last`; fully headless, no app, survives logout/reboot.
  Highest blast radius, fewest native guardrails — emit it with a hard
  `max_iters`, a STOP sentinel the wrapper greps, and least-privilege
  `-s workspace-write` (escalate only if Q3/Q4 prove network/deploy is needed).

**Decision rule (state it back to the user):** "One sitting, want a hard budget
and a one-click kill switch → Goal mode. Must outlive the sitting but the app
stays up → thread automation in a worktree. Headless box, no app, cron/launchd →
`codex exec` wrapper with `max_iters` + `workspace-write`." Default to S1 unless a
hard requirement (no-app, or outlive-the-session) forces S2/S3. S1↔S3 are
convertible — same body — so a user can start in `/goal` and later wrap it in
`codex exec` without redesign. **Anti-pattern:** don't pick S2/S3 just because they
sound "more autonomous"; that throws away S1's budget ceiling and goal-checker.

See `references/loop-template.md` for each wrapper and
`references/design-principles.md#substrates` for the full tie-breakers.

## When NOT to use this

Codex's `/goal` is now substrate S1 — one of OUR engines — so the Claude-era
"if it's one goal, use /goal instead" off-ramp is gone. Don't build loop machinery
when:
- **A single verifiable end state with NO growing backlog and NO audit/seed phase.**
  Run plain `/goal <condition>` with the condition as the objective. The
  self-generated, multi-item backlog is the discriminator: it's the only thing that
  makes this skill worth more than bare `/goal` — no backlog, no loop machinery.
- **A one-off task.** Just do it, or a single `codex exec "<task>"`.
- **A pure fixed-interval wall-clock poll** where cadence is the whole point and
  nothing accumulates (e.g. "ping the deploy every 5 min") → a bare thread
  automation or cron, not this self-paced backlog design.
- **A deterministic always-on per-session check** you want enforced every session
  → a Codex hook (`session_start` or `stop` event) in `~/.codex/hooks.json` (global)
  or a project `.codex/hooks.json`, not a session-scoped loop.

If the request is genuinely one of these, say so and don't build a loop the user
didn't want.

## The interview (gather the variables, then fill the template)

Ask in order; keep it short. Each answer maps to a `<PLACEHOLDER>` in
`references/loop-template.md`. Derive the rest yourself.

0. SUBSTRATE — "How will this run? (a) I'll sit with an open Codex thread and watch
   it converge this session → **Goal mode** [recommended]; (b) it should wake on a
   schedule / survive closing the thread, Codex app stays running → **thread
   automation**; (c) fully headless on a box, no app, cron/launchd → **`codex exec`
   loop**. If unsure, I'll pick (a)." → `<SUBSTRATE>`
1. PROJECT PATH & LAYOUT — absolute repo path and where the relevant code lives
   (e.g. app under `app/`, backend under `server/`). → `<PROJECT_PATH>`, `<LAYOUT>`
2. DOMAIN / LOOP TYPE — UX/UI quality · dependency or API migration · bug sweep ·
   audit-only · test-coverage · performance · other. Drives the audit dimensions
   and which variant skeleton to use. → `<DOMAIN>`
3. EXACT VERIFY COMMANDS & SUCCESS SIGNAL — the precise build command and how
   success is detected (a **real exit code or specific stdout line**, not "looks
   done"), and the precise test command and pass signal. Ask whether tests run
   ALWAYS or only when touched (migrations want ALWAYS — behavior preservation).
   **Because an unattended loop has no human to answer a prompt, the success signal
   MUST be machine-checkable** — refuse to emit otherwise. Also ask the
   **max repair attempts** before an item is marked `blocked` rather than thrashed
   (default 3). → `<BUILD_CMD>`, `<TEST_CMD>`, `<SUCCESS_SIGNAL>`, `<TEST_CADENCE>`,
   `<MAX_REPAIR>`
4. SHIP POLICY — auto-merge+deploy, or PR-only (human is the merge gate)? A real
   choice; elicit it, never assume. **Default PR-only for unattended substrates
   (S2/S3) and say why: with no approval prompt, auto-merge can land on main and
   hit prod with nobody watching** — make auto-merge a typed-back opt-in. If
   deploying: the deploy command, the health check, and which component change
   triggers a deploy. Confirm branch/commit/PR conventions from **AGENTS.md** (not
   CLAUDE.md) and any `Co-Authored-By` line (ask; don't hardcode). Note `gh` must
   be authed in the sandbox. → `<SHIP_POLICY>`, `<DEPLOY_CMD>`, `<DEPLOY_TRIGGER>`,
   `<VCS_CONVENTIONS>`
5. SCOPE & PRIORITIES — what's in scope vs explicitly off-limits; what defines
   P0/P1/P2 for this domain; files/areas to never touch. Plus a **destructive-action
   denylist**: any commands the sandbox would allow but must NEVER run (prod DB
   migrations, `rm -rf` outside the build dir, force-push, secret rotation, network
   writes to prod APIs). → `<SCOPE>`, `<PRIORITY_DEFINITIONS>`, `<OFF_LIMITS>`,
   `<DENYLIST>`
6. PRE-KNOWN SEED ITEMS — already-diagnosed issues to seed, each detailed enough to
   implement without re-diagnosing. → `<SEED_ITEMS>`, `<SEED_ITEMS_DETAIL>`
7. STOP CONDITION — the measurable end state. Default: "no open/in-progress P0/P1
   items remain". Stress-test reachability out loud: name one way it could be
   UNreachable (e.g. a permanently `blocked`-subjective P1) and fix it — exclude
   `blocked` from the predicate, mark intentional keeps `wontfix`, and pair it with
   an absolute iteration ceiling. Require a final stop audit that classifies each
   immediate P0/P1 as `shipped`, `blocked-on-proof`, `deferred`, or `needs-decision`
   with evidence. → `<STOP_CONDITION>`
8. PACING — per substrate. S1: continuous within the goal (one unit per turn, then
   yields); confirm a `tokenBudget`. S2: the automation schedule (short minutes for
   active loops, or daily/weekly/cron) + an iteration ceiling. S3: the shell loop
   `sleep` + a hard `max_iters`. Confirm: session/run-scoped, token-costly, and HOW
   TO STOP for the chosen substrate. → `<PACING>`, `<TOKEN_BUDGET_OR_CAP>`

Derive without asking: `<BACKLOG_PATH>` = `~/.codex/<project>-<domain>-loop/backlog.md`
(a markdown file OUTSIDE the repo); `<COUNTER_PATH>` = a sibling `iter-count` file
(S2/S3 ceiling); `<AUDIT_DIMENSIONS>` (from the domain); `<PROJECT_ID>`;
`<BRANCH_PREFIX>`; `<CONVENTIONS_FILE>` = `AGENTS.md`.

## The per-iteration algorithm the loop runs

What the emitted body encodes — keep intact. Claude's implicit "dynamic workflow /
fan reviewers" becomes EXPLICIT Codex subagent spawning, because Codex spawns
subagents only when told. **Respect `agents.max_threads = 6` and
`agents.max_depth = 2`:** the driver is depth 0, spawned agents are depth 1 and
must NOT spawn further; never request more than ~3 parallel children (leave
headroom under 6). The read-only `explore`/`critic`/`code-reviewer` agents can't
write, which enforces the verify gate at the agent level. (`worker` is reserved by
AGENTS.md for team/swarm mode — use `executor` for implementation here.)

1. **Iteration 1 only** (backlog file does not exist): create it, SEED the
   pre-known items, compile the fuzzy intent into likely workstreams, then spawn
   READ-ONLY `explore` subagents (≤3 in parallel, each scoped to a distinct
   area/dimension) to audit the codebase for the domain's audit dimensions. Wait
   for all; merge, dedupe, prioritize into the backlog, and assign an evidence
   level to each item.
   Make NO code changes. Then **reschedule/yield WITHOUT FIXING** — the human's
   review window. Never re-run the audit once the backlog exists.
2. Otherwise: re-read the backlog fresh (it is the loop's only memory — tolerate
   Goal-mode compaction and `codex exec resume` gaps). Pick the highest-priority
   `open` item (P0>P1>P2, oldest first); mark it `in-progress` immediately (so a
   crash mid-iteration doesn't lose the lock).
3. Fix ONLY that item, spawning subagents in sequence (each depends on the prior,
   which also keeps you under max_threads): (a) one `explore` to map the exact
   code/call-sites; (b) one `executor` to implement surgically and
   on-style per AGENTS.md; (c) VERIFY in a BOUNDED self-repair loop, max
   `<MAX_REPAIR>` attempts — `<BUILD_CMD>` must show `<SUCCESS_SIGNAL>`, and per
   `<TEST_CADENCE>` `<TEST_CMD>` must pass; on exhaustion `git checkout --` the
   touched files, mark the item `blocked` with the failing output, move on;
   (d) one `critic` (AGENTS.md routes adversarial review here; or `code-reviewer`),
   read-only, to adversarially review the diff for
   correctness/regressions/contract-consistency; (e) apply only the real findings
   (re-verify within the cap if you change code).
4. If GREEN: `<SHIP_STEP>`. Mark the item `done` with the PR link.
5. If the fix needs a subjective PRODUCT/taste/behavior/irreversible judgment not
   inferable from existing patterns: mark it `blocked` with a one-line question,
   DON'T guess, move on. Under no-approval autonomy this valve is the main thing
   keeping you from shipping an opinion as fact.
6. Append newly discovered in-scope issues.
7. STOP CHECK: if `<STOP_CONDITION>` is met (or the iteration ceiling is hit), first
   write a stop audit in the backlog: each immediate P0/P1 is `shipped`,
   `blocked-on-proof`, `deferred`, or `needs-decision`, with the strongest evidence
   route. Then post a final summary and TERMINATE per substrate — S1: the goal's
   completion criteria are satisfied, stop; S2: state the automation should be
   paused/deleted; S3: write the STOP sentinel so the wrapper breaks. Otherwise
   yield (S1: end turn; S2: end this wake; S3: return so the wrapper sleeps then
   re-fires).

One item per iteration is load-bearing: it keeps every change a small, reviewable,
revertible unit.

## How to ship (elicit the policy, don't assume)

Two policies; the user picks. PR-only is the default for unattended substrates.
- **PR-only** — the human is the merge gate. Branch `<BRANCH_PREFIX>/<id>` off
  main, commit per AGENTS.md conventions, push, `gh pr create`, and STOP at the PR.
- **Auto-merge+deploy** — the agent is the gate (typed-back opt-in). Everything in
  PR-only, plus `gh pr merge --merge --delete-branch`, then deploy + health check
  **only when the deployable component (`<DEPLOY_TRIGGER>`) actually changed**.

Never deploy when the deployable part didn't change. Never weaken/skip/delete tests
to force green. Verify `gh auth status` at launch, or the ship step fails silently
under no-approval.

## Monitor & stop, per substrate

Surface at handoff:
- **S1 (Goal):** watch progress above the composer + `/agent` to inspect subagents;
  stop via the pause/clear control above the composer (or `thread/goal/clear`).
- **S2 (automation):** watch the Automations pane + the Triage inbox (empty runs
  auto-archive there — a user who never checks Triage may think the loop died);
  stop by pausing/deleting the automation (or `codex://automations`).
- **S3 (`codex exec`):** watch the wrapper's stderr / heartbeat log; stop with
  Ctrl-C, killing the wrapper PID, `touch <STOP sentinel>`, or `launchctl unload`.

The backlog markdown is hand-editable any time and re-read fresh each iteration —
mark items `wontfix`/`blocked` to steer or converge faster. For S2/S3 the
`<COUNTER_PATH>` / sentinel files are also human-editable kill valves.

## Output

Emit ONE artifact matching `<SUBSTRATE>`, built from `references/loop-template.md`
with every placeholder filled — the `/goal` objective block (≤4000 chars, with a
recommended `tokenBudget`), AND/OR the durable thread-automation prompt + how to
schedule it, AND/OR the `codex exec` shell wrapper. For S1, measure the filled
objective; if it exceeds 4000 chars apply the documented trim order and re-check —
never emit a truncated objective; if it still won't fit, fall back to S2/S3. Then
append the **loud safety posture banner** (no-approval + full access; the only
brakes are the verify gate, the blocked valve, the denylist, and the repair cap),
the backlog path, the stop condition, the ship policy, and the per-substrate
monitor/stop commands above. If the domain is audit-only, use the audit-only
variant (no fixing steps).
