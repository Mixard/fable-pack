---
name: subagent-driven-development
description: Use when executing an implementation plan with mostly independent tasks in the current session and subagent dispatch is available. A fresh subagent implements each task, a reviewer gates each task, and a whole-branch review closes the work. For short or tightly coupled plans, executing-plans is cheaper.
---

# Subagent-Driven Development

A fresh implementer per task, a task review after each (spec compliance and code quality), a broad review of the whole branch at the end. Subagents never see this session: you construct exactly the context they need, which keeps them focused and keeps your own context free for coordination.

It costs a new context per task and per review. If the plan is short, or tasks depend tightly on each other, use executing-plans. With no plan, write one first.

Do not pause between tasks to check in. Narrate at most a line between tool calls; the ledger carries the record.

## Setup

1. Read the plan and its spec. On `main` or `master`, create a branch before the first dispatch: implementers commit where you are.
2. Check the ledger (below) and resume from it if it belongs to this plan.
3. Scan the plan for tasks that contradict each other or the Global Constraints, and for anything it mandates that a reviewer would call a defect. Settle these as rulings before Task 1.
4. Write the acceptance checks (verification-before-completion, "Define Done Before the Work").

**Rulings.** Decide ambiguities and plan defects yourself, with the spec as authority, and record `Ruling: <decision> - <why> - <cost if wrong>`. Stop for the user only for an irreversible or destructive operation, a security-sensitive action, a side effect outside this workspace that is normally asked about first (merge, shared push, publish, deploy), or a plan so broken that every path is a guess.

**Ledger.** Conversation memory does not survive compaction, and controllers that lost their place have re-run whole finished task sequences. Keep a git-ignored `.plan-progress.md` whose first line names the plan file. After compaction trust it and `git log` over your recollection. It holds one line per completed task, every fix round, every ruling, and every deferred finding.

## Models

Name the model in every dispatch; an omitted one inherits yours, usually the most expensive.

| Role | Tier |
|---|---|
| Mechanical task, 1-2 files, fully specified | cheapest |
| Multi-file work, debugging, implementing from prose | middle; the cheapest tier takes 2-3x the turns here and costs more overall |
| Task reviewer | middle as a floor, higher for subtle changes such as concurrency |
| Stuck fix loop | one tier above the implementer that got stuck |
| Final whole-branch review | most capable |

## Per task

**1. Dispatch.** Record `BASE=$(git rev-parse HEAD)`. Write the task's full text plus the plan's goal and Global Constraints to a brief file. The prompt holds only: where this task fits, the brief path ("your requirements; use its exact values verbatim"), interfaces and rulings from earlier tasks that the brief cannot know, the report-file path, and the contract:

> Ask before guessing; stopping to escalate is always acceptable. Implement exactly the task, with tests. Do not dispatch subagents. Run the task's tests and the project suite, commit, review your own diff. Write the full report to the report file: what changed, test commands with output including the failing-then-passing run, concerns. Return only status (DONE, DONE_WITH_CONCERNS, NEEDS_CONTEXT, BLOCKED), commits, a one-line test summary, and concerns.

Do not paste session history or earlier task summaries, and do not send the subagent to the whole plan.

**2. Handle the status.** NEEDS_CONTEXT: supply it and continue the same agent. DONE_WITH_CONCERNS: resolve anything about correctness or scope before review. BLOCKED: change something before retrying - more context, a stronger model, a smaller task, or a ruling on the plan.

**3. Review.** Write the commit list, `git diff --stat` and `git diff -U10` for `BASE..HEAD` to one file. Use the recorded BASE: `HEAD~1` silently drops all but the last commit. Give the reviewer the brief, the report, that file, and the constraints that bind this task, with these instructions:

> Task-scoped, read-only review. Treat the report as claims and check them against the diff; a stated rationale does not lower a finding's severity. Look outside the diff only for a concrete named risk. Do not rerun tests the report already shows unless the code raises a specific doubt. Give two verdicts. Spec: anything missing, extra, or misunderstood, and what cannot be verified from the diff. Quality: correctness, error handling, edge cases, duplication, tests that exercise real behavior. Rate findings Critical, Important (the task cannot be trusted until fixed) or Minor, each with file:line, why it matters, and the fix. If the plan itself mandates a defect, report it.

Never tell a reviewer what not to flag or how to rate something. If you expect a false positive, let it be raised and rule on it. Resolve "cannot verify" items yourself; you hold the cross-task context.

**4. Fix loop, five rounds at most.** Critical and Important findings enter it; Minor ones go to the ledger for the final review.

- Rounds 1-3: send the findings to the original implementer (SendMessage), whose context is intact.
- Rounds 4-5: a fresh implementer on a stronger model, told what was tried.
- Each round: fix, rerun the covering tests, append to the report, then re-review only the findings and the fix diff.
- After round 5, stop dispatching: the problem is structural. Rule on each open finding. If later tasks build on it, decide the smallest change that unblocks them and carry that into their briefs. Otherwise park it in the ledger with the reason.

**5. Record** `Task N: complete (<base7>..<head7>, review clean | K parked)`.

Tasks that share files run one at a time. Parallel implementers are safe only with disjoint write-sets, via `isolation: "worktree"` or parallel-plans.

## Finish

1. Run the plan's closing checks, which were in no task's brief.
2. Review the whole branch from its merge base with `/code-review` or a reviewer on the most capable model, pointed at the ledger's parked and Minor lines.
3. Send all findings to one fix subagent, not one each, then do one scoped re-review. Anything still open is reported, not looped.
4. Report against the acceptance checks, then list every ruling with its cost if wrong and every deferred finding.
5. Integrate with finishing-a-development-branch.
