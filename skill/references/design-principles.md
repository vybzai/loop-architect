# Loop-design principles + Codex safety model + checklists

The "art" of a good autonomous loop, generalized and made Codex-native. Read this
to sanity-check a design, explain the WHY, or debug a loop that's misbehaving.

## Table of contents
- The 10 principles (Codex-mapped)
- Intent compiler + evidence ladder
- Substrates: the three engines + tie-breakers
- The Codex safety model (five layers) — the defining port delta
- Pitfalls checklist (what breaks a loop)
- Quick pre-flight checklist before launching

## The 10 principles (Codex-mapped)

1. **External persistent backlog.** A single markdown file OUTSIDE the repo:
   `~/.codex/<project>-<domain>-loop/backlog.md` (create the dir if missing). It
   survives context compaction (Goal mode auto-compacts; automations re-fire;
   `codex exec resume` carries context) and can never be committed or wiped by a
   branch switch. Each item is structured: `### [P0|P1|P2] <id> — <title>` then
   bullets: Status (open/in-progress/done/blocked/wontfix), Area (files/paths),
   Problem, Fix approach, PR (link), Notes. The backlog IS the loop's memory; the
   prompt re-reads it fresh every iteration.

2. **Audit-first seeding, then a review window.** Iteration 1 ONLY: create the
   file, seed pre-known items, compile fuzzy intent into likely workstreams, spawn
   read-only `explore` subagents (≤3 parallel) to self-generate goals across the
   audit dimensions, write deduped/prioritized findings with evidence levels —
   then RESCHEDULE/YIELD WITHOUT FIXING. The pause gives the human a window to
   re-prioritize before any mass changes land. In S1 "yield" = do the seeding then
   end the turn; in S2 = this wake seeds, the next fixes; in S3 = the wrapper's
   `sleep` is the window. **Codex won't infer this pause** — the body must spell out
   "make NO code changes this iteration." Never re-run the audit once the backlog
   exists.

3. **One item per iteration → one self-contained, reviewable change/PR.** Pick the
   highest priority (P0>P1>P2; oldest first), mark `in-progress`, finish it, then
   continue. Small units stay reviewable and revertible.

4. **Per-iteration heavy work runs in spawned subagents** (so intermediate results
   stay out of the main context): one `explore` to map, one `executor` to implement
   surgically and on-style, a BOUNDED self-repair loop to VERIFY (build shows the
   success signal; tests pass per cadence — full suite always for behavior-preserving
   work like migrations), one `critic` (AGENTS.md routes adversarial review here) or
   `code-reviewer` (read-only) to adversarially review the diff, then apply only the
   real findings. Use `executor` for the implementation step — AGENTS.md reserves
   `worker` for team/swarm mode. Explicit spawning is the
   faithful Codex equivalent of Claude's background workflow — Codex spawns
   subagents only when told. Caution: agents inherit the live sandbox/approval
   policy (here: none / full), so the verify gate and blocked valve are the only
   safety rails inside the spawned work.

5. **Verify-before-ship gate.** Never commit/push/merge/deploy unverified code.
   Never weaken, skip, delete, or comment out tests to force green, and never mutate
   the success signal. Green means `<BUILD_CMD>` showed `<SUCCESS_SIGNAL>` and
   `<TEST_CMD>` passed — nothing less. The read-only reviewer can't silently rewrite
   code to pass, which enforces this at the agent level.

6. **Subjective→blocked valve.** Under `approval_policy=never` this is the primary
   human-in-the-loop. If a fix needs a product/taste/behavior judgment — or any
   irreversible/destructive action — that can't be inferred from existing patterns,
   mark the item `blocked` with a one-line question and MOVE ON. Never guess.

7. **Measurable stop condition → converges and ends.** Bounded, not infinite (e.g.
   "no open/in-progress P0/P1 items remain"). The condition must be REACHABLE —
   exclude `blocked` from the predicate and mark intentional keeps `wontfix`, or it
   never converges. Pair it with an absolute iteration ceiling (tokenBudget in S1;
   a `<COUNTER_PATH>` counter in S2; `max_iters` in S3). On meeting it, write a stop
   audit classifying every immediate P0/P1 as shipped, blocked-on-proof, deferred,
   or needs-decision; then post a final summary and END — do NOT reschedule.

8. **Ship policy is an explicit, elicited choice.** Auto-merge+deploy (the agent is
   the gate) or PR-only (the human is the merge gate). Deploy and health-check ONLY
   when the deployable component actually changed. Ask; never assume. **Default
   PR-only for unattended substrates** — auto-merge under no-approval is the highest
   blast radius.

9. **Self-extending within scope.** Append newly discovered in-scope issues to the
   backlog; respect the declared scope and off-limits boundaries so the loop doesn't
   sprawl. Under full network access an in-scope-looking item could still reach the
   network/secrets — reinforce off-limits and "no unrelated code."

10. **Self-contained, stateless, rule-respecting prompt.** The body re-fires verbatim
    every iteration and re-reads the backlog fresh (robust to compaction). It follows
    `AGENTS.md` and the project's conventions (branch naming, commit/PR format),
    touches no unrelated code, and makes surgical on-style diffs only. Pacing is
    substrate-bound (S1: continuous; S2: schedule; S3: wrapper `sleep`). The run is
    session/run-scoped and token-costly — surface this; it's monitorable
    (`/agent` + goal progress / Automations pane + Triage / wrapper log) and stoppable
    (clear the goal / pause-delete the automation / kill the wrapper).

## Intent compiler + evidence ladder

The loop's job is not merely to execute a user-provided checklist. It should
compile a fuzzy but meaningful ambition into a living backlog.

**Intent compiler**
- Translate requests like "make it client-ready", "make it fast", or "finish the
  portal" into likely workstreams: UX, performance, reliability, tests, docs,
  deploy, trust, security, data, proof.
- Let repo inspection and product risk generate goals. Do not ask the user to
  pre-name every issue.
- Ask only for boundaries that materially affect safety, product direction, or
  irreversible actions.
- Preserve the broad objective; do not shrink it to the easiest verifiable subset.

**Evidence ladder**
Use the strongest needed evidence for each item:
1. Static/repo verified.
2. Build/test verified.
3. Runtime/browser verified.
4. Deploy verified.
5. Real-world observed.
6. Customer/legal/operator approved.

Items at levels 5-6 are not failures of the loop. The loop should ship the safe
instrumentation/proof surfaces it can, then mark the item `blocked-on-proof` or
`needs-decision` with the exact evidence route. Never create fake proof or mutate
expensive external state just to make a loop look complete.

## Substrates {#substrates}

Three engines map onto Claude's single `/loop` driver. The body is identical; only
the wrapper and wake/stop differ.

- **S1 — Goal mode (`/goal`).** The DEFAULT. The only engine with a system-enforced
  `tokenBudget` hard ceiling AND a visible pause/resume/edit/clear control. The agent
  itself marks the goal complete when the objective is met — there is no separate
  auto-checker, so the body's stop line must explicitly end the goal. The body is the
  objective (≤4000 chars). Session/thread-scoped — same blast radius as Claude's
  `/loop`.
- **S2 — Thread automation.** Pick when the run must survive past one attended
  sitting but the machine + app stay up. Re-fires a durable prompt on a timer; empty
  runs auto-archive to Triage. No `tokenBudget` primitive → it MUST carry its own
  iteration ceiling and self-disable on stop. Best in an isolated git worktree.
- **S3 — `codex exec` loop.** Pick for a headless box (no app, server/CI, survive
  logout). Highest blast radius, fewest native guardrails → only acceptable with
  `-s workspace-write` (not danger-full-access), a hard `max_iters`, and a STOP
  sentinel. Refuse to emit a bare `while true`.

**Tie-breakers:**
- *Convergence pressure:* S1 has a hard `tokenBudget` ceiling + the agent's own
  completion call → best guarantees. S2/S3 converge only because the PROMPT
  self-terminates (delete automation / `touch STOP`), so their stop condition must be
  phrased as an explicit executable self-terminate.
- *Cost/visibility:* S1/S2 bill against the interactive session; S3 bills
  continuously and is easiest to run away — pair it with `max_iters` and a heartbeat
  log.
- *Simplicity:* prefer S1 unless a hard requirement (no-app, or outlive-the-session)
  forces S2/S3. S1↔S3 are convertible (same body).

## The Codex safety model (five layers)

THE DEFINING PORT DELTA. Check the target's `~/.codex/config.toml`. When it runs
`approval_policy=never` + `sandbox_mode=danger-full-access`, the harness stops
nothing — every "nice to have" guard is load-bearing. When a machine uses safer
defaults, Codex still prompts/blocks on risky actions, but
an unattended loop can't answer a prompt — so treat the guards as the only safety
regardless. Surface the posture loudly before emitting; bake in compensating controls.

1. **Success-signal gate (keystone).** No human catches a bogus signal, and the
   model may relax tests. REFUSE to emit unless the signal is machine-checkable
   (exit code or exact stdout line). The prompt forbids mutating the signal or tests
   to reach green. Stands between an unverified diff and prod.

2. **Bounded self-repair, hard cap + auto-revert.** "Bounded" = a literal integer
   (`<MAX_REPAIR>`, default 3). On exhaustion `git checkout --` the item's files and
   mark `blocked` — never leave half-applied broken changes for the next iteration
   to build on. The tree is always clean or shipped. Mandatory: refuse to emit a
   body without a repair cap (nothing interrupts an infinite repair spin under
   never+full-access).

3. **Destructive-action denylist in the prompt.** The sandbox allows `rm -rf`,
   force-push, prod migrations, secret access, prod network writes — the PROMPT is
   the only "no". Emit it explicitly: "NEVER run: force-push, history rewrite,
   `rm -rf` outside the build dir, DB migrations against any non-local DB, secret
   rotation, or network writes to prod APIs. If an item needs one, mark it
   `blocked`."

4. **PR-only default + auto-merge as typed opt-in.** Agent-as-merge-gate under
   no-approval can land on main and deploy to prod with zero humans. Default
   PR-only; require explicit typed-back confirmation for auto-merge; even then
   deploy fires ONLY when `<DEPLOY_TRIGGER>` changed. Verify `gh auth status` at
   launch or the ship step fails silently.

5. **Absolute iteration ceiling atop the stop condition.** S1: set `tokenBudget`,
   never unbounded. S2/S3: no native budget → increment a `<COUNTER_PATH>` counter
   each iteration and make the predicate "stop-condition OR iter>=MAX_ITERS"; S3 also
   carries the `max_iters` guard in the `while`. Defends against a non-converging
   condition looping forever unattended.

**Required loud-surfacing block at handoff** (not optional prose): the no-approval +
full-access posture and that it will edit/run shell — and push/merge/deploy if
auto-merge was chosen — without asking; the exact STOP control per substrate; where
to watch; the two human-editable valves (the backlog markdown, re-read fresh; and
the counter/sentinel files); and the blast radius (the worktree/checkout, the branch
prefix, network reachability).

Sandbox scope is **least-privilege per loop**: the emitted S3 wrapper passes
`-s workspace-write` by default and only escalates to `danger-full-access` if Q3/Q4
prove network/deploy is required — this overrides the global default at the exec
layer. Recommend running S2/S3 in an isolated git worktree.

## Pitfalls checklist (what breaks a loop)

Ported, plus Codex-specific traps.
- **Unbounded loop.** No measurable stop condition, or one that can never be reached
  (e.g. a permanently `blocked`-subjective P1 left in the predicate) → never
  converges, burns tokens forever.
- **No repair cap under never+full-access.** An uncapped self-repair spins forever
  with nothing to interrupt it. Always cap.
- **Committing/shipping unverified code**, or weakening/deleting tests, or mutating
  the success signal to force green.
- **Fake-green ships unattended.** A non-machine-checkable signal ("looks done")
  passes with no human to catch it. Refuse to emit without an exact signal.
- **Guessing subjective calls** instead of marking `blocked` with a question.
- **Confusing implemented with ready.** If an item needs real-world observation,
  customer/legal/operator approval, or other external proof, mark it
  `blocked-on-proof` / `needs-decision` after shipping safe support. Do not fake the
  proof.
- **No stop audit.** Ending with only a prose summary makes it unclear whether
  remaining P0/P1s are shipped, blocked, deferred, or forgotten. Always write the
  audit table to the backlog.
- **Backlog inside the repo.** Gets committed and/or wiped by branch switches. Keep
  it outside (`~/.codex/...`).
- **Prompt not self-contained.** Relies on prior context → breaks after compaction /
  on a fresh wake / across `codex exec resume`. It re-fires verbatim and must
  re-read the backlog fresh.
- **No review window.** Fixing on iteration 1 instead of audit-then-yield → mass
  unreviewed changes land before the human can re-prioritize. Codex won't infer the
  pause — spell it out.
- **Re-running the audit every iteration.** Duplicates findings, churns, never
  progresses.
- **More than one item per iteration.** Fat, hard-to-review/revert changes.
- **Scope creep / destructive shell.** Appending out-of-scope issues; touching
  off-limits code; running `rm -rf`/force-push/prod migrations the sandbox would
  allow. The denylist is the only "no."
- **Goal objective overflow.** A filled body >4000 chars silently truncates in S1,
  potentially dropping the blocked valve or stop condition. Measure; apply the trim
  order; fall back to S2/S3 if needed.
- **Over-spawning subagents.** Requesting >6 concurrent (max_threads) or letting a
  spawned agent spawn (max_depth=2) → the step stalls/queues or silently fails. Cap
  parallel at 3; run the per-item explore→implement→review sequentially.
- **Auto-merge+deploy under no-approval.** A green-but-wrong change merges and
  deploys with nobody watching. PR-only default; deploy only when the deployable
  component changed.
- **Wrong substrate.** S1 for work that must outlive the thread (it dies on close);
  S3 headless for a one-sitting bounded job that S1 does more cheaply and visibly;
  picking S2/S3 because they "sound more autonomous" and losing the goal-checker +
  budget.
- **Triage blind spot (S2).** Empty automation runs auto-archive to Triage; a user
  who never checks it thinks the loop died. Point them at the Automations pane +
  Triage inbox.
- **`gh`/auth/env silent failure.** Under no-approval an unauthenticated `gh` or a
  deploy missing creds fails without a prompt; items may be marked `done` with broken
  PR links. Verify auth at launch; the ship step should confirm the PR was created.
- **Forgetting it's session/run-scoped** and token-expensive — not surfacing the
  cost, the monitor surface, the STOP control, and that the backlog is hand-editable.

## Quick pre-flight checklist before launching

- [ ] Substrate chosen (Q0) and matches the run model (one sitting / outlive-sitting /
      headless).
- [ ] Backlog path is OUTSIDE the repo (`~/.codex/...`).
- [ ] Stop condition is measurable AND reachable (excludes `blocked`; intentional
      keeps → `wontfix`); the loop ENDS on it.
- [ ] Fuzzy user intent has been compiled into likely workstreams and audit
      dimensions; the objective has not been narrowed to the easiest subset.
- [ ] Evidence ladder is defined; items needing real-world/human proof can end as
      `blocked-on-proof` / `needs-decision` with an evidence route.
- [ ] Final stop audit is required before the loop claims completion.
- [ ] Verify commands are exact; success signal is machine-checkable (exit code /
      exact line).
- [ ] `<MAX_REPAIR>` set; on exhaustion → `git checkout --` + `blocked`.
- [ ] Iteration ceiling set: `tokenBudget` (S1) / counter (S2) / `max_iters` (S3).
- [ ] Ship policy explicitly chosen; PR-only default for S2/S3; auto-merge is a
      typed opt-in; deploy only when the deployable component changed.
- [ ] Destructive-action denylist present in the body.
- [ ] One item per iteration; subjective/irreversible calls → `blocked`.
- [ ] Iteration 1 audits + seeds, then yields WITHOUT fixing; audit never re-runs.
- [ ] Subagent fan-out ≤3 parallel, ≤6 concurrent, depth ≤2; sequential per item.
- [ ] Prompt is self-contained and re-reads the backlog fresh.
- [ ] S1 objective fits ≤4000 chars (measured; trim order applied if needed).
- [ ] S3 sentinel wired and grep-exact; least-privilege `-s workspace-write` unless
      network/deploy proven needed; consider a worktree.
- [ ] S2 will be deleted on stop; user pointed at Automations pane + Triage.
- [ ] `gh auth status` verified; AGENTS.md conventions confirmed.
- [ ] Unattended posture surfaced loudly; user knows the STOP control and that the
      backlog is hand-editable.
