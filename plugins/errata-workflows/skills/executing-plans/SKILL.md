---
name: executing-plans
description: Use when you have a written implementation plan to execute yourself in the current session, task by task, with one independent review at the end. For a fresh subagent and a review per task, use subagent-driven-development. After substantive tasks, refresh the project-cartography files if the project keeps them.
---

# Executing Plans

The plan already did the thinking. Execute it, prove each task with a test you saw fail and then pass, and leave a record that survives your own forgetting. Between tasks, do not stop to ask whether to continue: the user asked for the plan to be executed.

## Setup

1. **Read the plan and its spec.** Scan once for contradictions between tasks, or with the Global Constraints. Settle them now as rulings (below).
2. **Get off the default branch.** On `main` or `master`, create a branch for the plan before the first edit. "Go ahead" is consent to do the work, not to put it on main. Use a worktree if the user or project asked for one (using-git-worktrees).
3. **Open the ledger,** a git-ignored `.plan-progress.md` whose first line names the plan file. If it exists for this plan, tasks marked complete are done; resume at the first one that is not. A ledger naming another plan is not yours: leave it and use `.plan-progress-<plan>.md`.
4. **Write the acceptance checks** for a multi-part plan before the first task (verification-before-completion, "Define Done Before the Work").

## Per task

1. Work the steps in order and read every output against what the plan expects.
2. When output differs, find out which is wrong. Code wrong: systematic-debugging. Plan wrong: a ruling.
3. A task is complete when its tests were seen failing and then passing, the project's test suite is green, and the work is committed. Failures you did not cause are named in the ledger, not scrolled past.
4. Append `Task N: complete (<base7>..<head7>, <test command> -> <result>)`.

Inside a lane (parallel-plans), the write-set bounds every edit; a task that needs a file outside it stops the lane.

## Rulings, not stalls

Decide ambiguities, conflicts and small plan defects yourself: the spec is the authority, your judgment settles what it leaves open. Record each one: `Ruling: <decision> - <why> - <cost if wrong>`. A wrong ruling costs visible rework; a session parked on a question costs the user's day.

Stop and ask only for:

- an irreversible or destructive operation
- a security-sensitive action
- a side effect outside this workspace that is normally asked about first (merge, push to a shared branch, publish, deploy)
- a plan so broken that every path forward is a guess, or a change the user explicitly reserved for themselves

## Finish

1. Run any closing checks the plan lists after its last task.
2. Get one independent review of the whole branch: `/code-review`, or a fresh reviewer subagent given the plan, the spec and the diff from the merge base. Fix Critical and Important findings in one pass, each with its test; list the rest.
3. Report outcomes against the acceptance checks, then every ruling with its cost if wrong and every deferred finding. That list is the only way decisions made on the user's behalf reach them.
4. Integrate with finishing-a-development-branch.
