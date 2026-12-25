---
name: kb-hygiene
description: Use when an agent must open files just to learn what they contain - a notes, research, or docs folder expensive to navigate. Generates a regenerable index, hand-writes preview headers only where the title hides the content, splits a data pipeline into input/output, refreshes drifted headers. Triggers - organize this knowledge base, annotate these docs. Not for source trees.
---

# Knowledge Base Hygiene

An agent in a document folder pays for every file it opens only to find it is the wrong one. The fix is a cheap preview: a name plus one line. Most well-kept folders already have it in the filename and the H1, and prose on top of that is a second copy of the truth that goes stale.

**Rule: generate the preview from what exists. Hand-write one only where the title hides the content, and only after reading the file.**

## The test, per file

Does the title say what is inside, or only what the file is called?

| Title reveals the content: index only | Title only names the file: write a header |
|---|---|
| `research/03-multiorders.md` -> `# 03. Multiorders` | `club-session-july-01.txt` -> `# Club session, July 1` |
| A single-topic note named after its topic | A transcript, call recording, or interview |
| `ADR-001-platform-selection.md` | A dated log, dump, or scraped batch |
| A reference page, spec, or changelog | A long document on unrelated topics, or one whose conclusion contradicts its title |

## 0. What kind of folder is this

- **10 or more documents, little code:** all steps.
- **Fewer than 10 files, or mostly binaries or generated output:** step 1 only; describe the folder rather than each file.
- **Mostly source code:** stop. Imports and signatures are the preview; use project-cartography.
- **Skills or plugins with a `description` field:** stop. That field is the preview.

## 1. Generate the index

```bash
cd <folder>
{ printf '# Index\n\n'
  find . -name '*.md' ! -name INDEX.md ! -path './.git/*' | LC_ALL=C sort | while IFS= read -r f; do
    t=$(grep -m1 '^# ' "$f" | sed 's/^# //')
    printf -- '- `%s` - %s\n' "$f" "${t:-(no title)}"
  done
} > INDEX.md
```

Regenerate it, never edit it by hand. Lines with `(no title)` or an uninformative one are the finding: fix those titles and regenerate, which is cheaper than annotating around them.

## 2. Headers for files that fail the test

Directly after the H1:

```markdown
# Title that says what this file is

<!-- kb-hygiene: 2026-08-05 -->

**About:** Two to four sentences: what is inside, why open it, the main conclusion. Not "project notes" but "unit economics for three funnels; conclusion: CPA $45 against LTV $65".

**Keywords:** tools - entities - metrics someone would search for
```

Fix an uninformative H1 at the same time. The date marks staleness; keep it.

**Have an undo before writing to many files.** Check `git -C <folder> rev-parse --is-inside-work-tree`, and that the tree is clean. If the folder is not under version control, copy it first: `cp -a <folder> <folder>.bak`.

## 3. input/ and output/, only for a pipeline

Use this split when something arrives from outside, is processed, and a final artifact comes out. `input/` is overwritten by its source and never edited; `output/` holds finished artifacts. It does not suit code repositories or folders organized by topic.

After moving files, repair what pointed at them: links, constants in loader scripts, cron entries. Run a loader on one item to confirm it still works.

## 4. Verify

From inside the folder:

```bash
# the index lists every document, and nothing else
diff <(find . -name '*.md' ! -name INDEX.md ! -path './.git/*' | LC_ALL=C sort) \
     <(sed -n 's/^- `\(.*\.md\)` - .*/\1/p' INDEX.md) && echo "index complete"

# relative links that do not resolve
find . -name '*.md' ! -path './.git/*' -print0 | while IFS= read -r -d '' f; do
  grep -oE '\]\([^)# ]+' "$f" | sed 's/^](//' | grep -v ':' | while IFS= read -r p; do
    [ -e "$(dirname "$f")/$p" ] || echo "BROKEN: $f -> $p"
  done
done
```

## Keeping it true

A header that describes a rewritten file is worse than none, because an agent trusts it.

- In an annotated folder, compare the header with the content before relying on it.
- A file changed after its `kb-hygiene` date is suspect. Update the header in the same commit as the content, or delete it.

A bulk pass costs one read and one write per file now to save reads later. For a one-off dump nobody will query again, make the index and stop. This skill adds headers and moves files; duplicates and junk are reported to the user, not deleted.
