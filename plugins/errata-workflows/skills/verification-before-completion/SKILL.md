---
name: verification-before-completion
description: Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - and at the start of multi-part work, to write the acceptance checks before implementing. Every success claim needs a command run after the last change, with its output read.
---

# Verification Before Completion

**Rule: no claim of success without evidence produced after the last change.** One "done" that was not costs more trust than ten honest "still failing" reports.

Before you say something works, passes, or is finished: name the command that would prove it, run it in full, read the output and exit code, and state the result with that evidence. If it does not confirm the claim, report the actual state. If you could not run it, say so; "not verified" is a valid status and "should work" is not.

Facts inside a deliverable (a client's price, phone, code) go through fact-guard; this skill covers the status of work.

## Define Done Before the Work

For multi-part or long autonomous work, write the acceptance checks before implementing: one observable outcome per required part of the request, with the command that decides it and the output that means success. Checks written afterwards measure what was built, not what was asked.

A check is evidence only if it can fail:

- **Absence needs a positive control.** "grep finds no X" proves nothing until the same grep finds a known X. A wrong path, a wrong pattern and an empty input all return nothing.
- **Measure numbers, don't copy them.** A figure from the plan, the user, or another agent is not its own proof.
- **Require the exit code and a success-only marker.** A script can print "passed" and then crash, or exit 0 on a skipped suite.

An impossible requirement is never dropped silently. Mark it unmet, with the reason. The work is not complete while a required outcome is unmet, abandoned, or waiting on the user.

## What each claim needs

| Claim | Evidence | Not enough |
|---|---|---|
| Tests pass | Suite output with 0 failures, run after the last edit | An earlier run, one file |
| Build works | Build command, exit 0 | Linter passing |
| Bug fixed | The original symptom, reproduced before and gone now | Code changed |
| Regression test works | Fails with the fix reverted, passes with it restored | Passes once |
| UI change works | Seen in a browser or screenshot | Code compiles |
| Deployed | The live endpoint answers with the new behavior | Pipeline is green |
| Subagent finished | Its diff, and its checks rerun or their output read | Its summary |
| Nothing left, no matches | The same check finds a known positive | Empty output |
| Requirements met | The original request and later amendments, item by item | Tests pass, plan ticked off |

## Final report

Reread the original request, not only the plan. State what is met with its evidence, then name every item that is unmet, skipped, or unverified. A partial check proves the part it covered; say which part that was.
