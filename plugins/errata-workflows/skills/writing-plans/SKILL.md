---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step implementation task, before touching code. Produces a task-by-task plan that an engineer with no context for the codebase can execute. On a fresh or large project, scaffold project-cartography first; execute via subagent-driven-development or executing-plans.
---

# Writing Plans

Write for a skilled engineer who has seen neither this codebase nor this spec. They write good code once they know the exact interface and the exact test. What they cannot know is what you decided: which files, which names and signatures, which values from the spec, which tests prove each task. A plan is the set of those decisions and nothing else.

Two opposite failures: a line that decides nothing ("handle edge cases", "add validation"), and a function body the signature and test already determine. A plan longer than the code it describes has written the code instead.

Save to a dated file, e.g. `docs/plans/YYYY-MM-DD-<feature>.md`; the user's preferred location wins.

## Before the tasks

**Scope.** Independent subsystems get separate plans, each producing working software on its own. If they share contracts, plan them as lanes instead (parallel-plans).

**Choosing between two defensible directions.** Pick one, do not blend. Decide in this order: (1) correctness and fit to the request, (2) grounding in real files, APIs and data, (3) the simpler first implementation that does not block the intended future, (4) better validation and rollback, (5) lower cost to execute. Record the rejected direction and the deciding criterion in one line so the executor does not reopen it.

**File map.** List the files to create or modify and what each is responsible for; this locks in the decomposition. Split by responsibility, not technical layer. Follow the codebase's existing patterns.

## Plan header

```markdown
# <Feature> Implementation Plan

> Execute task by task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** <one sentence>
**Architecture:** <2-3 sentences>
**Spec:** <path - the authority when the plan is unclear>
**Parallel:** <only with parallel-plans: N lanes, foundation first>

## Global Constraints
<project-wide requirements, one line each, exact values copied from the spec:
version floors, dependency limits, naming and copy rules. Every task includes these.>

## Review Focus
<up to five inputs or failure modes the spec implies but does not mention, most
likely to bite a real user first: the condition, and what a reasonable person
expects to happen. Each line has a test in the task that owns the code.>
```

## Tasks

A task is the smallest unit with its own test cycle that a reviewer could reject while approving its neighbor. Fold setup, config and docs into the task whose deliverable needs them.

````markdown
### Task N: <component>

**Files:** Create `exact/path.py` / Modify `exact/existing.py` / Test `tests/exact/path.py`

**Interfaces:**
- Consumes: <exact signatures from earlier tasks>
- Produces: <exact names, parameter and return types later tasks rely on>

- [ ] **Write the failing test**
```python
def test_rejects_expired_token():
    assert verify(token_expired_at(-1)) == Result.EXPIRED
```
- [ ] **Run it, see it fail:** `pytest tests/exact/path.py -k expired` - expect FAIL, `verify` not defined
- [ ] **Implement** `verify(token: str) -> Result` in `exact/path.py`. Compare against UTC
- [ ] **Run it, see it pass:** same command - expect 1 passed
- [ ] **Commit** in the repository's own message style
````

What each step carries:

- **Test step:** the test name and assertions as code, with the spec's exact values.
- **Code step:** exact signature, file, and pinned values, plus one line on the approach if a real choice remains. A body only for an algorithm the signature and test do not determine, or for exact copy the spec fixes.
- **Verification step:** the command and the output that means success.
- **Reference to another task:** its Interfaces block, not a copy of its code. The implementer may see only their own task, so every name it needs must be in that block.

Refer to files by path, not line number: earlier tasks move the lines. Client facts you do not have (prices, contacts, codes) stay visible placeholders, per fact-guard.

## Self-review

Read the spec again, then check the plan against it and fix inline:

1. **Coverage:** every requirement points to a task. A requirement with none gets one.
2. **Steps:** each lets the implementer write exactly one reasonable thing. Nothing vague, nothing transcribed.
3. **Names:** a function called `clearLayers()` in Task 3 is not `clearFullLayers()` in Task 7.
4. **Review Focus:** each line has its test. Empty means you looked and found none.
5. **Proportion:** if code blocks are most of the document, replace bodies with signatures.

## Handoff

Link the plan and ask the user to confirm it, recommending one way to run it with the reason:

- **Subagent-driven** (subagent-driven-development): fresh implementer and reviewer per task. Most thorough, costs the most. For long plans or costly mistakes.
- **Inline** (executing-plans): you implement every task here, one independent review at the end. Cheapest. For short plans or tightly coupled tasks.
- **Parallel lanes** (parallel-plans): several sessions at once. Only with two or more disjoint chunks.

If the user already chose a method, do not ask again.
