---
name: getting-unstuck
description: Use when about to conclude something is impossible, unsupported, or blocked - before reporting a dead end to the user. Especially after 2+ failed approaches, when a constraint comes from memory rather than a test, or when the phrase "can't be done" is forming.
---

# Getting Unstuck

Most reported dead ends are unverified assumptions, walls around one step rather than the goal, or approaches abandoned after a single failure.

**Rule: a dead end is a claim. Do not report "impossible" without a constraint you verified this session and at least three distinct hypotheses you tested.**

This also applies when you are about to ask the user to do something by hand because automation "can't".

**These are not walls to break:** permission and security boundaries, denied tool calls, legal limits, and explicit user decisions ("don't touch X"). Report them and work within them. A bug you cannot fix is systematic-debugging; this skill is for a path that looks closed.

## 1. Question the wall

- **Is it verified or assumed?** Verified means a command failed this session, or you read the limit in the current docs or source. "Tools like this usually can't" is assumed: test it first. Many dead ends end here, because the flag exists or the version changed.
- **Is it hard or soft?** Hard: physics, math, data that never existed, a service that truly lacks the capability. Soft: configuration, a missing dependency, a convention, your own unfamiliarity. Soft constraints are work items.
- **What is behind the step?** Write "X is blocked; the goal behind it is Y." If Y has another route, the wall does not matter.

## 2. List hypotheses before judging any

At least three that differ in mechanism; three variations of one approach count as one. Give each a one-line test.

| Move | Question |
|---|---|
| Test the wall | What single command would prove the constraint false? |
| Change layer | Same effect through the CLI, a file on disk, the database, an environment variable? |
| Go up a level | Can the goal be reached without this step? |
| Reduce scope | Does handling 80% of cases unblock the work? |
| Invert | Can the consumer stop needing X, instead of X being provided? |
| Search the exact error | Has someone hit this message? Issues, changelogs, forums |
| Fresh eyes | A subagent given only the goal and raw facts, none of your assumptions |

## 3. Test, cheapest first

Rank by cost to test, not by plausibility: a ten-second check on an unlikely idea goes before a ten-minute one on a favorite. Change one variable at a time and set a time limit. Only evidence rejects an idea; a timeout is INCONCLUSIVE, not a refutation. Keep a written log:

```
H2: the CLI exposes the field even though the API hides it
Test: tool export --help | grep -i field   (limit 2 min)
Verdict: REFUTED - no such flag in v3.2
New fact: export exists, but emits JSON without metadata
```

A new fact often suggests the next hypothesis. After two rounds that produce no new distinct idea, stop.

## 4. Conclude

**A way through:** take it, and note in one line which assumption was false.

**A real dead end:** the constraint is verified and hard, and three or more hypotheses were tested. Report:

1. the constraint and how you verified it
2. each hypothesis and the evidence that ruled it out
3. inconclusive options and what testing them would cost
4. the best alternatives with their trade-offs
