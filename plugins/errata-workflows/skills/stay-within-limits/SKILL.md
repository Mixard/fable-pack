---
name: stay-within-limits
description: Use when long-running or parallel agent work must respect 5-hour and weekly usage limits - checking usage between waves of subagents, pausing near the cap with self-sufficient wake prompts, and resuming only when the window is clear. Pairs with any /loop-style autonomous run, including solution-hunter Stage 1.
---

# Stay Within Limits

Long runs fail in two ways: they hit the usage cap with work half done, or they wait by the clock and resume into a window that never cleared. The usage window is something to read, not to estimate.

**Rule: do not start a new wave at or above 95% of the 5-hour or weekly limit.** A user's own threshold replaces this one.

## The loop

1. Measure usage before substantial work.
2. Run a bounded wave: at most 3 parallel subagents unless the user set another number.
3. Let it finish. Cancelling running subagents loses work that is already paid for.
4. Measure again. One parallel wave can use several percent, so if the last wave cost more than the room that is left, pause now rather than at 95%.
5. At the threshold, stop launching, save state, schedule a resume.
6. On waking, measure before continuing.

## Measuring

Use the host's own usage tool or `/usage` data when you can read it. Otherwise a community tool covers the 5-hour block:

```sh
npx -y ccusage@latest blocks --active --json
```

Its flags and output change; if the call fails, check `--help` before deciding usage cannot be measured. It estimates from local logs, so usage from other machines or claude.ai is missing. If it reports cost rather than a percentage, convert using the account's known limit. If nothing can measure usage, tell the user, and agree on a fixed budget of waves instead.

## Pausing

Pausing finalizes nothing: state stays on disk and the run continues later. With a wake tool, schedule the next check for `min(3600, seconds until the window clears)` and chain wakeups for longer waits.

The context may be compacted before the wakeup, so the wake prompt must work on its own:

- the remaining plan, where its state is on disk, and the next verification step
- the threshold, the wave size, and the rule to measure first and reschedule if still over
- the exact command that measures usage, and the previous block's start time for comparison
- the briefs for the next wave, if one is due

Tell the user which window is over, the measured number, when the next check is, and what remains.

Do not poll for things the host reports by itself, such as subagent completion. Use recurring schedules only for recurring work.

**Inside solution-hunter Stage 1:** it already owns pausing and wakeups. Add the usage check to its start-of-round read and treat the threshold as one more auto-pause trigger.
