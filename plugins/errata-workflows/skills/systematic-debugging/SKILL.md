---
name: systematic-debugging
description: Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes. Especially under time pressure, when a "quick fix" seems obvious, or when previous fix attempts have failed.
---

# Systematic Debugging

**Rule: no fix before you can say what causes the bug and show the evidence.** A patch on the symptom hides the cause and usually creates the next bug. Scale the effort: a typo in a stack trace takes one step, an intermittent failure across services takes all of them.

If production is down, restore service first (roll back, disable the feature) and say that this is mitigation. Capture logs and state before you change anything, then find the cause.

## 1. Find the cause

- **Read the whole error**, including warnings before it and the full stack trace. It often names the answer.
- **Reproduce it.** Exact steps, how often it happens. If you cannot, collect more data instead of guessing.
- **Check what changed:** diff, recent commits, dependencies, config, environment.
- **In a multi-component system, find the failing boundary first.** Log what enters and leaves each component in one run, see where good data turns bad, then investigate that component only.
- **Trace backward from the symptom.** Where did the bad value come from, and what passed it in? Keep going until you reach the source. If you cannot follow it by reading, log the value, the working directory and a stack trace just before the failing operation.

## 2. Compare with something that works

Find similar working code in the same codebase, or read the reference implementation completely. List every difference, including the ones that "can't matter".

## 3. Test one hypothesis

State it: "X causes this because Y, so if I do Z, I should see W." Run the smallest experiment that could prove it wrong, changing one variable. If it fails, take the new information and form another. Do not stack a second change on the first; revert experiments that did not help.

## 4. Fix

1. Write a failing test that reproduces the bug, or a one-off script if there is no framework (test-driven-development).
2. Make one change that addresses the cause. No unrelated cleanup.
3. Confirm the test passes, the suite is still green, and the original symptom is gone.
4. Look for the same mistake elsewhere, and report or fix it within the agreed scope.

**After three failed fixes, stop fixing.** Each fix exposing a new problem somewhere else means the design is wrong, not the last patch. Summarize what the attempts proved, run getting-unstuck on the impasse, and bring the user alternatives with evidence before a fourth attempt.

## Techniques

**Bisect.** When it used to work, `git bisect run <script>` beats reading. The same idea works for inputs, config and dependencies: halve until one remains.

**Flaky tests.** Wait for the condition, not for time:

```typescript
// guessing: await new Promise(r => setTimeout(r, 50));
await waitFor(() => getResult() !== undefined, 'result available');
```

A fixed delay is right only when timing itself is under test; note why that value.

**Defense in depth.** Once the source is fixed, consider validating at the layers the bad value passed through (entry point, business rule, a guard before destructive operations), so another path cannot reintroduce it. Add only the layers that have a real second path.

## Signs you are guessing

- "It's probably X, let me change that" with no evidence for X
- Several changes in one test run
- Proposing a list of fixes before tracing the data
- The user asks "is that not happening?" or says "stop guessing"

Return to step 1.

## If no cause is found

Say what you checked and ruled out, handle the failure safely (retry, timeout, clear error), and add the logging that would catch it next time. Most "no root cause" endings are unfinished investigations, so say which one yours is. If the conclusion is drifting toward "this can't be done", that is getting-unstuck.
