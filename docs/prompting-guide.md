# Loop Architect Prompting Guide

This is a practical guide for asking Codex to run strong autonomous loops.

Run this in **Codex only**: the Codex CLI or Codex desktop app. Recommended
runtime is **GPT-5.5 with high reasoning effort or higher**. Do not use lower
models for real autonomous loops; the pattern depends on sustained planning,
repo inspection, verification discipline, and stop-condition judgment.

The point of `$loop-architect` is not to make you write a perfect checklist.
The point is:

> you give intent -> Codex compiles goals -> Codex builds a backlog -> Codex ships one safe slice at a time -> Codex stops only when the remaining frontier is honest.

Use it when you want a project moved forward end-to-end, not when you want one small edit.
If you add new instructions in the same chat while the loop is running, the loop
can fold them into the backlog by re-ranking, appending, deferring, or marking
items as needs-decision without throwing away its current state.

## The Best Short Prompt

```text
Use $loop-architect.

I care about the outcome, not the exact implementation.
Generate the backlog yourself from the repo and product context.
Ship one safe high-impact slice at a time.
Verify before every commit/deploy.
Do not fake proof or create expensive external state unless I explicitly approve.
Stop only when the immediate P0/P1 work is shipped, blocked-on-proof with an evidence route, needs-decision, or intentionally deferred.
```

That is usually enough if the repo is obvious from the current thread.

## Recommended Workflow

Use two Codex sessions:

1. **Design session.** In a normal Codex chat, read the repo, README, relevant
   docs, and this skill. Turn the desired outcome into a complete
   `$loop-architect` prompt: scope, safety boundaries, verification commands,
   ship policy, and stop condition.
2. **Loop session.** Open a separate fresh Codex CLI or desktop session and run
   the generated prompt with `$loop-architect` in Goal mode.

The first session is for thinking and prompt design. The second session is for
execution. Keeping them separate gives the loop a clean, self-contained objective
instead of making it inherit the planning chat.

## Best Full Prompt Template

```text
Use $loop-architect in Goal mode.

Repo:
<absolute path>

Intent:
<what I want to be true, in plain language>

Autonomy:
Generate the backlog yourself. Infer workstreams from the code, product, UX, performance, reliability, trust, docs, deploy, and proof surface.

Scope:
In scope:
- <areas/features>

Out of scope:
- <areas/features>

Hard rules:
- One safe high-impact item at a time.
- Verify before commit/push/deploy.
- Do not weaken tests or success signals.
- Do not fake proof.
- Do not create expensive/external state unless I explicitly approve.
- Mark subjective product/legal/customer decisions as needs-decision.
- Mark real-world proof gaps as blocked-on-proof with the exact evidence route.

Verification:
- <lint command>
- <typecheck command>
- <test/build command>
- <extra project-specific checks>

Ship policy:
<PR only | commit and push | deploy through this exact command>

Stop condition:
All immediate P0/P1 items are shipped, blocked-on-proof with evidence route, deferred intentionally, or needs-decision with a clear question.
Write a stop audit table before claiming completion.
```

## Good Prompts

### Product Quality Loop

```text
Use $loop-architect.

Repo: /path/to/your-app

Make the client portal feel pilot-ready for a real design partner.
I care about speed, clarity, trust, no weird session behavior, and a client feeling like "this just works."

Generate the backlog yourself from the repo and current product.
Ship one safe high-impact slice at a time.
Do not send synthetic agent messages or create probe sessions unless explicitly approved.
Stop when P0/P1 items are shipped, blocked-on-proof with evidence route, or deferred intentionally.
```

Why this is good:
- It gives the outcome.
- It gives taste and safety boundaries.
- It lets the loop discover work.
- It defines a real stop condition.

### Performance Loop

```text
Use $loop-architect in Goal mode.

Repo: /path/to/my-app

Make the app feel instant for normal users. Generate the performance backlog yourself.

Prioritize:
- slow initial load
- slow interactions
- unnecessary network calls
- oversized client bundles
- expensive re-renders
- broken loading states

Verify with:
- pnpm lint
- pnpm exec tsc --noEmit
- pnpm build
- any existing performance checks you discover

Do not change product behavior just to improve a benchmark.
Stop when P0/P1 performance issues are shipped, blocked-on-proof with benchmark evidence route, needs-decision, or deferred with rationale.
```

### Reliability / Bug Sweep

```text
Use $loop-architect.

Repo: /path/to/project

Run a reliability sweep. Find user-visible broken states, auth edge cases, stale data bugs, failed loading/error states, and risky deploy gaps.

Generate the backlog yourself.
Fix one item per iteration.
Prefer tests or static contract checks for every bug fixed.
Do not touch billing, production data, or secrets.
Stop when no open P0/P1 reliability issues remain except blocked-on-proof, needs-decision, or deferred ones with evidence.
```

### Migration Loop

```text
Use $loop-architect.

Repo: /path/to/project

Migrate <old thing> to <new thing> without changing behavior.
Generate the migration backlog yourself after reading the repo and official docs.

Verification must always run:
- <full test command>
- <build command>

Do not remove old paths until replacements are verified.
Stop when all P0/P1 migration surfaces are complete or blocked with exact failing evidence.
```

### Trust / Launch Readiness Loop

```text
Use $loop-architect.

Repo: /path/to/product

Make this ready for a serious pilot customer.
Generate a backlog across auth, data handling, logs, deploy, rollback, docs, customer trust copy, and proof gates.

Do not make legal/compliance claims we cannot prove.
Mark legal/customer approvals as needs-decision.
Mark live customer or real-world proof as blocked-on-proof with the exact evidence route.
Stop with a stop audit table.
```

## Bad Prompts

### Too Vague

```text
Use loop architect and improve everything.
```

Problem: no repo, no intent, no stop condition, no safety boundaries.

Better:

```text
Use $loop-architect.
Repo: /path/to/project
Make onboarding feel ready for a first pilot customer.
Generate the backlog yourself across UX, auth, reliability, docs, and deploy.
Stop when P0/P1 items are shipped, blocked-on-proof, or deferred.
```

### Too Prescriptive

```text
Use loop architect. Change file A, then file B, then add this exact component, then run this command.
```

Problem: this kills the loop's discovery advantage. If you already know the exact edit, just ask Codex to do the edit.

Better:

```text
Use $loop-architect.
The dashboard feels confusing and slow. Find the real causes and fix the highest-impact ones one at a time.
```

### No Verification

```text
Use loop architect and just keep shipping.
```

Problem: dangerous under full-access/no-approval setups.

Better:

```text
Use $loop-architect.
Ship only after lint, typecheck, build, and relevant project checks pass.
Never weaken tests to get green.
```

### Fake Proof Trap

```text
Use loop architect and prove all user flows work.
```

Problem: some proof may require real users, real email, real payments, real agent sessions, or real devices. The loop might be tempted to simulate the wrong thing.

Better:

```text
Use $loop-architect.
Prove what can be proven safely with code, tests, browser, and deploy checks.
For real-world proof, create the evidence route and mark the item blocked-on-proof until the real event happens.
Do not fake proof or create expensive external state.
```

## The Key Words To Use

Use these phrases when you want a strong loop:

- "Generate the backlog yourself."
- "Infer the workstreams."
- "One safe high-impact slice at a time."
- "Verify before ship."
- "Do not fake proof."
- "Do not create expensive external state unless I approve."
- "Mark subjective calls as needs-decision."
- "Mark real-world proof as blocked-on-proof."
- "Stop with a stop audit table."

## What To Include When You Know It

You do not need all of this, but the more you provide, the better the loop starts:

- Repo path
- Product intent
- In-scope areas
- Off-limits areas
- Verification commands
- Deploy command
- Whether deploy is allowed
- External systems not to touch
- What counts as P0/P1
- Any seed issues already known
- Real-world proof that must not be faked

## The Evidence Ladder

Ask the loop to classify evidence using this ladder:

1. Static/repo verified
2. Build/test verified
3. Runtime/browser verified
4. Deploy verified
5. Real-world observed
6. Customer/legal/operator approved

The higher levels are where loops should be honest. Code can create the proof surface, but only reality can provide the proof.

## Stop Audit Format

Ask for this at the end:

```markdown
## Stop Audit

| Item | Decision | Evidence / next proof |
| --- | --- | --- |
| p0-example | shipped | commit, tests, deploy URL |
| p0-real-world-proof | blocked-on-proof | needs real customer email landing outside spam |
| p1-product-choice | needs-decision | choose between A/B |
| p1-nice-to-have | deferred | not needed for pilot |
```

This is what keeps the loop honest.

## Best One-Liner

```text
Use $loop-architect: compile my intent into a backlog, ship one verified high-impact slice at a time, do not fake proof, and stop only with a shipped/blocked-on-proof/deferred/needs-decision audit.
```
