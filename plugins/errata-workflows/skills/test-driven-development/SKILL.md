---
name: test-driven-development
description: Use when implementing a feature, bugfix, or behavior change that automated tests can cover, before writing the implementation. Also use when tempted to write code first and test after, or to skip the test "just this once".
---

# Test-Driven Development

Write the test, watch it fail, write the least code that makes it pass. The failing run is the point: a test you never saw fail may be testing nothing.

**Rule: no production code without a test that failed first.** Exceptions are throwaway spikes, generated code, and configuration. If the project has no test setup, say so and agree on the smallest one, or on a repeatable script, instead of silently skipping.

## The cycle

1. **Red.** One minimal test for one behavior, named after that behavior, exercising real code. Assert the result the caller sees, not a mock's call count.
2. **Watch it fail.** Run it. It must fail on the assertion because the behavior is missing, not error on a typo or an import. If it passes, it covers something that already exists; fix the test.
3. **Green.** The simplest code that passes. No options, no generality, no cleanup of neighboring code.
4. **Watch it pass, with everything else.** Run the project's suite, not only your file, even if the task named one file. Output must be clean of new warnings. If other tests fail, fix what you broke; a failure you did not cause goes into your report by name. A red test you saw and did not mention makes the report false.
5. **Refactor** while green, without adding behavior. Then the next test.

A bug fix starts the same way: the first test reproduces the bug (systematic-debugging finds the cause). To prove a regression test after the fact, revert the fix, see the test fail, restore the fix.

## When the code came first

If you wrote implementation before its test in this session, set it aside, write the test, watch it fail, and implement from the test. Adapting the finished code produces a test that describes what you built instead of what was needed.

This applies only to your own work from this session. Code the user wrote, or that was there before you, is never deleted for lacking a test: add characterization tests around the behavior you are about to change, then proceed.

## Tests that prove nothing

| Pattern | Do instead |
|---|---|
| Asserting that a mock rendered or was called | Test the real component, or the outcome the call should cause |
| A method on a production class used only by tests | Move it to test utilities |
| Mocking something whose side effect the test depends on | Mock lower down, at the slow or external boundary |
| A mock response with only the fields you know about | Mirror the real response's full shape |
| Expected value computed by the code under test | Write the literal expected value |

A mock you cannot justify in one sentence should be the real thing.

## Before calling it done

- Each new behavior has a test you saw fail for the expected reason
- The full suite passes and its output is clean
- Edge cases and error paths the requirement implies are covered
- Pre-existing failures are named
