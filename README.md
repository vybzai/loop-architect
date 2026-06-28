<div align="center">

# loop-architect

**A prompt architecture for autonomous coding-agent loops that actually stop.**

Turn a fuzzy ambition into a durable backlog, ship one verified slice at a time,
and end with an honest audit instead of a runaway token furnace.

Recommended runtime: **Codex only**, in the **Codex CLI or Codex desktop app**,
using **GPT-5.5 with high reasoning effort or better**. Do not run this with a
weaker model: the loop relies on sustained planning, repo understanding,
verification discipline, and stop-condition judgment.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

</div>

---

## The Idea

Most agent prompts fail in one of two ways:

- They are too small: a checklist of edits the human already had to know.
- They are too loose: "improve everything" with no proof model, no stop condition,
  and no safety brakes.

`loop-architect` sits between those extremes. It is a Codex skill for designing
self-running loops where the agent:

1. compiles intent into a prioritized backlog,
2. audits the repo before changing code,
3. fixes exactly one item per iteration,
4. verifies before ship,
5. marks subjective or real-world proof gaps honestly, and
6. stops only when the remaining frontier is classified.

The useful part is not "run Codex repeatedly." The useful part is the operating
contract that makes repeated work safe enough to leave alone.

## Why This Exists

Autonomous coding agents are good at sustained local work, but they are bad at
knowing when a broad task is truly done. They will happily shrink the objective to
the part that passes tests, confuse "implemented" with "ready," or keep repairing
the same failure forever.

`loop-architect` treats autonomy as a systems-design problem:

- **Memory is external.** The backlog is a markdown file outside the repo, so it
  survives context compaction, branch switches, and resumed runs.
- **Discovery happens before fixing.** The first iteration audits and seeds the
  backlog, then yields. No code changes happen until there is a review window.
- **Work is granular.** One backlog item per iteration means each change is
  reviewable, revertible, and easy to reason about.
- **Evidence is explicit.** Each item carries the strongest evidence it needs:
  static inspection, build/test, runtime/browser, deploy, real-world observation,
  or human/operator approval.
- **Subjective calls block.** Product taste, irreversible actions, legal/customer
  approval, and real-world proof do not get guessed into existence.
- **The loop ends.** A measurable stop condition plus an audit table prevents the
  agent from calling partial progress complete or spinning indefinitely.
- **New instructions can land mid-loop.** If you add more context in the same
  chat while the loop is running, the loop treats it as a local update to the
  active objective: it can re-rank, append, defer, or mark items as
  needs-decision without throwing away the backlog or restarting the whole run.

## The Loop Shape

The invariant body is simple:

```text
Intent -> audit -> backlog -> pick highest-priority open item
       -> map -> implement -> verify -> adversarial review -> ship
       -> update backlog -> stop check -> repeat or end
```

The skill can wrap that body in three Codex substrates:

| Substrate | Use when | Stop/control model |
| --- | --- | --- |
| Goal mode | One attended session, strongest default | system token budget plus goal completion |
| Thread automation | Needs scheduled wakeups while the app stays running | prompt-level iteration ceiling and pause/delete automation |
| `codex exec` loop | Headless machine, no app | shell `max_iters` plus STOP sentinel |

The body stays the same. Only the wake and stop mechanics change.

## Codex Requirement

This skill is designed for **Codex**, not generic chatbots. Use it in the Codex
CLI or Codex desktop app, where the agent can inspect a repo, run commands,
track a goal, spawn subagents, and verify work.

Recommended model setting:

- **GPT-5.5 high reasoning effort or higher**

Lower-capability models may still follow the words, but the architecture depends
on holding a broad objective, maintaining a safety model, evaluating evidence,
and knowing when to stop. That is exactly where weaker models tend to fail.

## The Safety Model

The skill assumes the dangerous case: no approval prompts and broad filesystem /
network access. In that world, the prompt is the safety system.

The required brakes are:

- **Verify-before-ship gate:** never commit, push, merge, or deploy unverified code.
- **Bounded repair cap:** after a fixed number of failed repair attempts, revert
  the item and mark it blocked.
- **Destructive-action denylist:** force-push, history rewrite, non-local database
  migrations, secret rotation, and production network writes must be explicit
  blockers, not accidental commands.
- **Subjective-to-blocked valve:** if the agent needs a taste, product, customer,
  legal, or irreversible decision, it writes the question and moves on.
- **Iteration ceiling:** Goal mode uses a token budget; durable/headless loops use
  counters or sentinels.

This is the difference between an autonomous loop and a runaway script with an
LLM in the middle.

## The Evidence Ladder

Every backlog item declares the strongest proof it needs:

1. Static/repo verified
2. Build/test verified
3. Runtime/browser verified
4. Deploy verified
5. Real-world observed
6. Customer/legal/operator approved

Levels 5 and 6 cannot be faked by code. A good loop can build the proof surface,
instrument the workflow, or prepare the deploy, but it must mark the item
`blocked-on-proof` or `needs-decision` until reality supplies the evidence.

## Best Short Prompt

```text
Use $loop-architect.

I care about the outcome, not the exact implementation.
Generate the backlog yourself from the repo and product context.
Ship one safe high-impact slice at a time.
Verify before every commit/deploy.
Do not fake proof or create expensive external state unless I explicitly approve.
Stop only when the immediate P0/P1 work is shipped, blocked-on-proof with an evidence route, needs-decision, or intentionally deferred.
```

For a fuller guide, see [docs/prompting-guide.md](docs/prompting-guide.md).

## What Is In This Repo

- [skill/SKILL.md](skill/SKILL.md) — the Codex skill entrypoint.
- [skill/references/design-principles.md](skill/references/design-principles.md)
  — the design principles, safety model, and failure checklist.
- [skill/references/loop-template.md](skill/references/loop-template.md) — the
  substrate wrappers and invariant loop body.
- [skill/references/variants.md](skill/references/variants.md) — audit,
  migration, and improvement variants.
- [docs/prompting-guide.md](docs/prompting-guide.md) — a human-facing prompting
  guide with examples.

## Install

Copy the skill into your Codex skills directory:

```sh
mkdir -p ~/.codex/skills/loop-architect
cp -R skill/. ~/.codex/skills/loop-architect/
```

Then ask Codex:

```text
Use $loop-architect.
Repo: /absolute/path/to/project
Make this product ready for a serious pilot customer.
Generate the backlog yourself and ship one verified high-impact slice at a time.
```

## Recommended Workflow

Use two Codex sessions.

**Session 1: design the loop prompt.**

Use a normal Codex chat to read the repo, README, local docs, and any relevant
skill files. Ask Codex to compile your intent into a strong `$loop-architect`
prompt with scope, verification commands, safety rules, ship policy, and a stop
condition. This is the planning/design pass.

**Session 2: run the loop.**

Open a separate fresh Codex CLI or desktop session. Paste the generated prompt
there and run it with `$loop-architect` in Goal mode.

That separation matters. The first chat can be messy: research, discussion,
source reading, and prompt shaping. The second chat should be clean and
self-contained so the autonomous loop focuses on the backlog, evidence, and stop
condition instead of inheriting the planning conversation.

## Stop Audit

A loop is not done until it can produce a table like this:

| Item | Decision | Evidence / next proof |
| --- | --- | --- |
| p0-runtime-crash | shipped | PR link, lint, build, browser smoke |
| p0-real-customer-flow | blocked-on-proof | needs real user completion event |
| p1-product-choice | needs-decision | choose between compact vs guided onboarding |
| p1-polish | deferred | not required for pilot |

That table is the point. It converts "the agent worked for a long time" into a
truthful account of what is shipped, what needs reality, what needs a human, and
what can wait.

## License

[MIT](LICENSE) © VYBZ AI.
