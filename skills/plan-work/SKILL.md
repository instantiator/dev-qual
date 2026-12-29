---
name: plan-work
type: skill
title: Plan work
description: Build a staged, gated implementation plan before coding. Use when asked to plan, in planning mode, or before any task with more than one unit of work.
tags: [skill, planning, process, sub-agents]
---

# Plan work

## When to use

Planning mode, a request to "plan" something, or any task that will take more than one unit of work ([testing-loop](../../guidance/process/testing-loop.md)). A one-line fix needs no plan.

## Questions to ask

1. Which branch will the work happen on? Create one, or use the current one?
2. How should the work be committed: **one commit per stage** once its gate passes, **one commit** for the whole plan, or **no commits** (the user reviews and commits)?
3. Which models or sub-agents are available? Skip this if [model-allocation](../../guidance/process/model-allocation.md) says to.

Ask these alongside the design questions, not as a separate round.

## Steps

1. Run `dev-qual/scripts/check-updates.sh`. If an update is reported, offer `dev-qual/scripts/upgrade.sh` before planning.
2. Explore before proposing. Find the existing code, helpers, scripts, and skills the work can reuse, and name them in the plan with their paths.
3. Planning is collaborative. Present the options and trade-offs for libraries, approaches, data structures, and key business logic, and agree them with the user before writing stages ([before-coding](../../guidance/process/before-coding.md)).
4. Write the plan from [templates/plan.md](templates/plan.md), with `status: active`. Where it goes depends on whether the work has a ticket: see [Where the plan lives](#where-the-plan-lives).
5. Split the work into **stages**. Each stage is one unit of work with one purpose, small enough that its gate either passes or points at what broke. Each stage has:
   - **Tier or sub-agent**: assigned per [model-allocation](../../guidance/process/model-allocation.md) where the environment allows. Keep the decisions with the capable model and hand the mechanics down.
   - **Brief**: what the stage's agent needs to get it right first time. That means the exact files and line references, the helpers to reuse, the concrete change, the constraints that apply (the language docs, line budgets, "don't commit"), and the acceptance commands with their expected output. A retry or a round-trip to the orchestrator costs more than a longer brief, so when unsure, add detail rather than raising the tier.
   - **Tests**: the tests this stage adds or updates for its own changes ([testing standards](../../guidance/standards/testing.md)). Name the cases, not just the file.
   - **Gate**: `dev-qual/scripts/check.sh --fast`, plus this stage's new tests (`dev-qual/scripts/run-tests.sh <suite>` or the specific command), plus longer suites the stage added. The stage is done only when the gate passes.
   - **Commit**: per the agreed strategy.
6. List every stage in the plan's **Progress** block, near the top, with the steps in it as a nested checklist. Make each step something that is plainly finished or not, in a few words: its detail belongs in the brief.
7. Order stages so each builds on committed, gated work. Stages that don't touch the same files can run in parallel sub-agents.
8. **The final stage is always "Documentation and wrap-up"**:
   - `dev-qual/scripts/check.sh --comprehensive`, which runs every suite and a security audit;
   - `dev-qual/scripts/stale-docs.sh --base <branch-point>`, then the `docs-review` skill, to update every doc the work made stale (README, guidance, skills, ADRs);
   - the outstanding-work review ([after-coding](../../guidance/process/after-coding.md) §3–4);
   - set the plan's `status: done`.
9. Get the user's approval of the plan before starting stage 1. If the work has a ticket, post the plan there once it is agreed.

## Where the plan lives

The project's own instructions (AGENTS.md) come first. If they don't say, use the first of these that applies:

1. **On the ticket**, if the project uses a ticket system (such as GitHub or GitLab issues, or Jira) that you can write to. If it's not clear which ticket the work belongs to, ask.
2. **In the repository**, at `docs/plans/<yyyy-mm-dd>-<slug>.md`, listed in `docs/index.md`.

### Plans on a ticket

The ticket holds the plan, in full, and is where people follow its progress. A local file is only a working copy: use it to write the plan, and to refer back to.

- Keep the working copy out of git, where `PLANS_GLOB` in `.dev-qual.env` points, so that the stop hook still sees it. For example, `PLANS_GLOB='.plans/*.md'`, with `.plans/` in `.gitignore`.
- Post the plan as one comment, and put that comment's address in the plan as `ticket:`. From then on, edit that comment. Don't post a new one for each update.
- **Check that the two still match** before starting work, at the start of each stage, after a break, and always just before you change either. On GitHub, this prints nothing if they do:

  ```bash
  gh api repos/<owner>/<repo>/issues/comments/<id> --jq .body | tr -d '\r' | diff -B - <working copy>
  ```

- If they differ, the ticket is right. Show the user what changed, and copy it to the working copy. If it changes what will be built, get the user's agreement before acting on it, as other people may be able to edit the ticket.
- To update, check, change the working copy, then replace the comment with it: `gh api -X PATCH repos/<owner>/<repo>/issues/comments/<id> -F body=@<working copy>`.
- A ticket may be public: leave out secrets, and paths on your own machine.
- If the ticket can't be reached, say so, carry on with the working copy, and update the ticket as soon as you can.

## While implementing the plan

- Tick each step (`- [x]`) in the Progress block as soon as it's finished, and its stage once every step is ticked and its gate passes. If the plan is on a ticket, update the ticket each time, not only at the end. The Stop hook (`dev-qual/scripts/agent-hook.sh stop`) and `dev-qual/scripts/plan-status.sh` report unticked stages and steps of active plans.
- The orchestrating model reviews each sub-agent's output against the brief's acceptance criteria and reads the diff before ticking or committing. A sub-agent's report says what it intended to do, not what it did.
- If the plan turns out to be wrong, update the plan first, its Progress block included, then carry on. The plan is the record.

## Scripts

- `dev-qual/scripts/check-updates.sh`, `dev-qual/scripts/upgrade.sh`: check for and apply updates before starting.
- `dev-qual/scripts/check.sh` (`--fast` for stage gates, `--comprehensive` for the final stage).
- `dev-qual/scripts/run-tests.sh <suite>`: runs one test suite.
- `dev-qual/scripts/plan-status.sh`: lists unticked stages and steps of active plans.
- `dev-qual/scripts/stale-docs.sh`: lists docs that mention what changed.

## Validate

- The plan names its branch and its commit strategy.
- The Progress block lists every stage and its steps, as checkboxes.
- If the work has a ticket, the plan is on it in full, and `ticket:` says where.
- Every stage has a tier (or says why not), a brief a cheaper model could act on without asking questions, tests, and a gate.
- The last stage covers comprehensive checks, documentation, and outstanding work.
