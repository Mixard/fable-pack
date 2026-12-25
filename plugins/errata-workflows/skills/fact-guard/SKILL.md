---
name: fact-guard
description: Use when a deliverable carries client facts - names, people, phones, emails, handles, domains, prices, codes, IDs, licenses, legal dates and thresholds, quotes - in drafts, emails, landing pages, reports, ad copy, configs. Also when the owner says "откуда ты это взял", "это неправильно", "такого нет", "не выдумывай". Placeholder over guess, facts file over memory, ledger check before delivery.
---

# Fact Guard

A plausible invented fact is worse than a visible gap. The owner fills a gap in one reply; an invented phone number, vendor code or executive's name ships, gets quoted, and costs a bid or a client's trust.

**Rule: every fact about the client is either traced to a source you can name, or shown as a placeholder. Nothing is delivered before the ledger check.**

This covers facts about the client and their world. External facts such as versions and API shapes belong to docs-first; claims about work status belong to verification-before-completion.

## 1. Placeholder, never a guess

Without a nameable source, write a visible placeholder in the deliverable's language that says what is needed and from whom:

```
[SUBSCRIPTION PRICE - ask the owner]
[ТЕЛЕФОН - уточнить у владельца]
```

Collect all of them in one list at the end of the deliverable or report, "Needed from you" («Что нужно от вас»). A placeholder buried in the text is a gap nobody fills.

There is no "something reasonable for now", and no example price in a client-facing draft. If a wrong value could ship unnoticed, as in a config or a template, make the placeholder one that fails loudly.

## 2. The facts file beats memory

1. Look for the project's source of truth: whatever CLAUDE.md names, else `*facts*.yaml`, `*-facts.md`, `*static*.md`, `brand-facts*`.
2. If it exists, copy facts from it or from a document it points to. A fact that is missing there becomes a placeholder; suggest adding the field when the owner answers.
3. If it does not exist, propose `docs/facts.yaml` when the owner answers the first question, with that answer as its first entry: flat keys and a `source:` for each value. Do not create it empty.

An earlier session, a half-remembered screenshot, or a similar project is not a source. Two projects have two sets of facts.

If sources disagree, do not choose silently: show both and ask.

## 3. The ledger of fabrications

`docs/known-fabrications.md`, or an existing `*known-fabrications*` file; never create a second one. One row for each fact that was ever invented or wrong here:

```markdown
| # | Fabricated / wrong value | Where it came from | Correct value | Source |
|---|---|---|---|---|
| 1 | Jane Example | guessed from an email signature | John Sample | company site, 2026-06-11 |
```

Add the row in the same turn the error is caught, whoever caught it. The correction protects this draft; the row protects the next agent, which never saw the correction. A fact the owner challenges is a ledger event, not only an edit.

## 4. The delivery check

Before handing over anything that carries client facts:

1. **BLOCKLIST.** Put each literal value of the *Fabricated / wrong value* column in a temporary file, one per line, no blank lines (a blank line matches everything), and run `grep -n -F -f blocklist.txt <deliverable>`. A hit outside an explicit "do not use" note is a FAIL.
2. **TRACE.** Go through every name, number, code, contact, date and quote. In the facts file, or a document it names: ok. Placeholder: ok, and on the list. Neither: NEEDS-SOURCE; find the source or replace it with a placeholder.
3. **VERDICT.** One line with counts: PASS, NEEDS-SOURCE or FAIL. When unsure, block.

Do this inline for up to about two pages. For longer deliverables or a batch, give a `haiku` or `sonnet` subagent the paths of the deliverable, the ledger and the facts file plus these three steps; it returns the verdict and the NEEDS-SOURCE list.

"The owner will review it anyway" is not a check: owners read for tone and miss a transposed digit. Internal memos count too, because they get pasted into external emails.
