---
name: using-git-worktrees
description: Use when work needs its own checkout - the user or project asks for a worktree, several sessions run in one repository, or the current checkout has work that must not be disturbed. Covers native tools (--worktree, EnterWorktree), a git fallback, and checks on the base commit and test baseline.
---

# Using Git Worktrees

A worktree is a second checkout of the same repository. It is worth its setup cost when something else is using the current one. For ordinary feature work a branch is enough: `git switch -c <name>`.

EnterWorktree is meant for when the user or the project's instructions ask for a worktree. If neither did and you think one is needed, say why in a line and ask.

## 1. Check where you are

```bash
[ "$(cd "$(git rev-parse --git-dir)" && pwd -P)" = "$(cd "$(git rev-parse --git-common-dir)" && pwd -P)" ] && echo "main checkout" || echo "already in a worktree"
git rev-parse --show-superproject-working-tree   # non-empty: a submodule, not a worktree
git rev-parse HEAD                               # START_HEAD, for step 3
```

Already in a worktree: do not create another, go to step 4.

## 2. Create it

**Native, preferred.** `EnterWorktree(name: "<name>")` in a session, or `claude --worktree <name>` when starting one. Both create `.claude/worktrees/<name>/` on branch `worktree-<name>`, and edits to the main checkout are blocked while you are inside.

**Fallback,** when no native tool is available:

```bash
git check-ignore -q .claude/worktrees/ || echo ".claude/worktrees/" >> .git/info/exclude
git worktree add .claude/worktrees/<name> -b <branch>
cd .claude/worktrees/<name>
```

If the sandbox refuses, tell the user and work on a branch in the current checkout.

## 3. Check the base commit

Native worktrees start from the remote's default branch unless the setting `worktree.baseRef` is `"head"`, so local commits you have not pushed, such as a plan you just wrote, are missing. In the new worktree:

```bash
git merge-base --is-ancestor <START_HEAD> HEAD && echo "has your local commits"
```

If it does not have them and they matter: `git merge --ff-only <START_HEAD>`. If that refuses, the histories diverged; ask which one to build on.

## 4. Set up and take a baseline

Gitignored files are not copied. A `.worktreeinclude` file in the repository root (gitignore syntax) makes native worktrees copy ones like `.env`; with the fallback, copy them yourself. Install dependencies the way the project does it: lockfile, README, or CI config.

Run the test suite before changing anything. If it already fails, record which tests fail and tell the user; without that record every later failure is ambiguous.

Two worktrees still share ports, databases and caches. Give each its own if both will run.

## Leaving

Integration and removal belong to finishing-a-development-branch. ExitWorktree removes only a worktree that EnterWorktree created in the same session; one entered with `path` or created with git is removed with `git worktree remove` from outside it.
