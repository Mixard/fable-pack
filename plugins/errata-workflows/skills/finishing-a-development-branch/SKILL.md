---
name: finishing-a-development-branch
description: Use when implementation is complete, all tests pass, and you need to decide how to integrate the work. Offers merge, pull request, or keep as is, protects files that were never committed, and handles worktree cleanup.
---

# Finishing a Development Branch

Verify, let the user choose how to integrate, carry it out, clean up only what is yours. If the user already said what they want ("merge it", "open a PR"), do that instead of showing the menu.

## Files that were never committed

A file listed by `git status --porcelain` exists nowhere else: not on a branch, not in history. "Clean up" and "remove the worktree" do not cover it. Do not lose it by any route: `rm`, `git clean`, `git stash`, `git checkout`, `git worktree remove --force`, `discard_changes: true`.

Moving is not losing. When the user has already asked for the cleanup, move such files to the same relative path in the main checkout with `mv -n`, finish the cleanup, and say in the report where they are now and that they are still uncommitted. If the name is taken there, add the branch name to it (`notes-<branch>.md`). Ask instead, and leave the worktree in place until you have an answer, when the files look like unfinished work on this branch.

## 1. Verify

Run the project's full test suite on the tree you are about to integrate. If it fails, report the failures and stop here.

## 2. Look at the workspace

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" && pwd -P)
WORKTREE_PATH=$(git rev-parse --show-toplevel)      # keep: needed after you leave it
MAIN_ROOT=$(git worktree list --porcelain | sed -n '1s/^worktree //p')
git branch --show-current                           # empty = detached HEAD
git status --porcelain -uall
```

`GIT_DIR != GIT_COMMON` means a worktree. Take the base branch from the plan, the conversation, or the upstream; if it is not clear, ask, because merging into the wrong base is expensive to undo.

## 3. Offer the options

```
Implementation complete, tests pass. What would you like to do?

1. Merge into <base> locally
2. Push and open a pull request
3. Keep the branch as is
```

On a detached HEAD, leave out option 1. Do not offer to discard the work; that happens only when the user asks for it.

## 4. Carry it out

**Merge.** This runs in the main checkout, so leave the worktree first: `ExitWorktree(action: "keep")` if this session entered it with EnterWorktree, otherwise `cd "$MAIN_ROOT"`. If the main checkout has uncommitted changes, stop and ask.

```bash
git checkout <base> && git pull --ff-only && git merge <branch>   # no remote: skip the pull
<test command>
```

If tests fail on the merged result, leave branch and worktree in place and investigate; nothing has been pushed. If they pass, clean up (step 5), then `git branch -d <branch>`.

**Pull request.** `git push -u origin <branch>` (detached: `git push origin HEAD:refs/heads/<new-branch>`), then open it following the repository's template. Put deferred findings and rulings from the plan's ledger in the description. Keep the worktree: review feedback gets fixed there. If the push is rejected, the remote moved; investigate, and force-push only on explicit request.

**Keep.** Report the branch name and the worktree path.

**Discard, only on explicit request.** List the branch, its unmerged commits, the worktree path and any uncommitted files, and wait for the user to confirm that list. Then remove the worktree and `git branch -D <branch>`.

## 5. Clean up the worktree

Only after a merge or a confirmed discard, and only when `git -C "$WORKTREE_PATH" status --porcelain -uall` prints nothing or every file it lists has been moved or decided on by the user. Gitignored files such as `.env` are not in that list and are deleted with the worktree; mention any that look hand-written.

- **Normal checkout:** nothing to do.
- **Created by EnterWorktree in this session, and you are still in it:** `ExitWorktree(action: "remove")`. If it refuses, it lists what would be lost; ask before `discard_changes: true`.
- **Created for this work under `.claude/worktrees/` or with `git worktree add`:** from `$MAIN_ROOT`, `git worktree remove "$WORKTREE_PATH" && git worktree prune`. A refusal means unsaved files: do not add `--force`.
- **Anything else** belongs to the user or the host. Leave it.
