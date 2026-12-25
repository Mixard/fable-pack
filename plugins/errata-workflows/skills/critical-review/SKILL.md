---
name: critical-review
description: Use when asked to re-examine existing materials, plans, or results with fresh eyes and find what was missed - stale assumptions, blind spots, contradictions with own data. Russian triggers - "подумай", "посмотри под другим углом", "что мы упускаем", "критическое мышление", "что не так". Not for dead ends - if something is claimed impossible or blocked, use getting-unstuck instead.
---

# Critical Review

Projects fail quietly before they fail loudly. The warning signs are usually already in the materials: an assumption nobody rechecked, a decision whose conditions changed, a number that contradicts the plan, an option dismissed in one line. A generic "looks good, consider adding X" finds none of them.

**Rule: every finding arrives with the fact that proves it** - a number, a test run, a quote from the materials. Without evidence it is an opinion.

For a code diff use `/code-review`; for a concrete failure, systematic-debugging; for a claimed dead end, getting-unstuck. If the user only wants a quick second look, run the lenses in your head and report what you verified; the full process is for a project, a plan, or a decision about to be built on.

## 1. List the load-bearing claims

Read the materials and extract the assumptions, decisions, conclusions and targets that other things depend on. For each: is it verified or assumed, when was it last checked and what changed since, and what breaks if it is false. Assumed, stale, and heavily depended upon goes first.

## 2. Look through every lens

Collect candidates without judging them yet; early judgment removes the uncomfortable ones first. If a lens yields nothing, say so rather than skipping it.

| Lens | Question |
|---|---|
| Assumption audit | Which claims were never tested, and what one command or query would test them today? |
| Pre-mortem | It is some weeks later and this failed. What is the most plausible reason? |
| Hostile skeptic | What would a competitor or a harsh reviewer attack first? |
| Data contradiction | What in our own numbers or logs contradicts our conclusions? |
| Dismissed alternatives | What was rejected in one line, and does the reason still hold? |
| Zoom out | Does this work still serve the goal, or are we optimizing a step? |
| Fresh eyes | A subagent given only the goal and raw facts: where does its reading differ from ours? |

Write each candidate with the test that would settle it: "targeting assumes movers are reachable through interest X; test: pull the audience estimate for this exact ad set."

## 3. Verify

Cheapest test first, with no discount for findings you would rather not have, including those about your own earlier work. Give each a verdict of CONFIRMED, REFUTED, or INCONCLUSIVE with the cost of finding out, and keep a short log of test, verdict and new fact. A confirmed finding often changes the status of other claims, so go around once more with what you learned; stop when a round adds nothing.

## 4. Report

Confirmed findings, ordered by impact. For each: what was missed, the evidence, and what decision or action it changes. Then the inconclusive ones with their cost, and in one line what you checked that held up.

Zero confirmed findings after a full pass is a valid result; show the log. Do not fill the gap with advice that would fit any project.

Follow-ups: blocked opportunities to getting-unstuck, defects to systematic-debugging, plan changes to writing-plans.
