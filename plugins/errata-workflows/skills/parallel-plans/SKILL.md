---
name: parallel-plans
description: Use when one implementation plan should run in several Claude Code sessions or worktree subagents at once without conflicts. Splits the plan into lanes with exclusive write-sets, a frozen contract layer, atomic git claims and a merge order. Triggers - 'в нескольких сессиях', 'параллельно в сессиях', 'run this plan in parallel'. Extends writing-plans.
---

# Parallel Plans

Adds lanes to a plan from writing-plans so that several sessions can execute it at once. Each lane still runs through executing-plans or subagent-driven-development; this skill keeps lanes from colliding and defines how they merge.

## Is it worth it

Run the plan in one session instead if any of these hold:

- fewer than two lanes with disjoint files remain once the shared foundation is factored out
- the foundation is more than about a third of the work
- more than about 30% of tasks touch shared files
- the whole job is small enough that coordination costs more than it saves

Two to four lanes is typical.

## Rules

1. A lane writes only inside its write-set.
2. No lane starts before the foundation is on main.
3. A lane merges only after a rebase and a green verify.
4. One lane per session, one session per lane.
5. After fan-out, a breaking contract change is the user's decision.

The first three can be checked in git: files outside the globs in the lane's diff, a merge-base older than the foundation commit, a refused `--ff-only`.

## Concepts

**Lane:** a chunk of work with an exclusive write-set (globs; everything else is read-only to it), a branch `lane/<slug>/<id>`, a worktree `.claude/worktrees/<slug>-<id>`, dependencies, a verify command, and its own mutable resources (ports, databases, temp dirs).

**Lane 0, foundation:** runs alone on main first. Contracts (types, API schemas, migrations), shared config, dependency manifests and lockfile, the directories lanes will own, and stubs so every lane builds from its first minute.

**Lane Ω, integration:** runs alone last. Merges lanes in dependency order, runs the full suite, updates the project map, retires worktrees.

## Plan format

Add to the plan file, after Global Constraints:

```markdown
**Parallel:** 2 lanes; foundation first; merge order 0 -> A -> B -> Ω

## Lanes
| Lane | Owns (write-set) | Depends on | Verify | Resources |
|---|---|---|---|---|
| 0 foundation | src/contracts/**, package.json, pnpm-lock.yaml | - | pnpm test | - |
| A api | src/api/**, tests/api/** | 0 | pnpm test -- api | port 3101, db app_lane_a |
| B bot | src/bot/**, tests/bot/** | 0 | pnpm test -- bot | port 3102, db app_lane_b |
| Ω integration | everything | A, B | pnpm test && pnpm e2e | - |

### Contracts (frozen at fan-out)
<exact signatures, types and endpoints, copied from Lane 0's Produces blocks>
```

Group tasks under `### Lane A`, `### Lane B`, so a session reads only its own. Lanes code against the Contracts block, not against Lane 0's implementation. End the plan with a filled-in lane prompt for each lane.

## Protocol for a lane

1. **Check preconditions.** The foundation commit and every lane in `depends_on` are merged into main (`git branch --merged main`). If not, wait or take another lane.
2. **Claim** atomically:
   ```bash
   git worktree add .claude/worktrees/<slug>-<lane> -b lane/<slug>/<lane> main
   ```
   "Already exists" means the lane is taken; report it, do not work around it. Then call `EnterWorktree(path: ".claude/worktrees/<slug>-<lane>")`, which blocks edits to the main checkout. Run verify once before changing anything.
3. **Work** through this lane's tasks only. The ledger is `.plan-progress.md` inside the worktree.
4. **Stay inside the write-set.** A task that needs another file stops there, even for one line; that line is how two lanes collide. Put an additive contract need (a new field) in the report for Ω. Take a breaking one to the user: it lands on main as a new foundation commit, and every lane rebases.
5. **Sync** with `git rebase main` at each task boundary and just before hand-off. Left to the end, conflicts all arrive at once.
6. **Hand off.** Rebase, green verify, review your own diff, write the lane report inside the worktree (the main checkout is write-blocked), and stop. Do not start another lane or merge.

Status is readable from git: a lane branch that exists is claimed; one merged into main is done.

## Integration (Ω)

From the main checkout, never from a lane's worktree. In `depends_on` order, for each lane: rebase it inside its worktree, then

```bash
git merge --ff-only lane/<slug>/<lane>
<the lane's verify command>      # a break is pinned to the lane that caused it
```

A refused fast-forward means the lane went stale: rebase and retry, do not force. When all are in, run the full suite and end-to-end tests, because lanes that pass alone can still conflict at the seams. Reconcile the additive requests from lane reports, update the project map, then for each lane:

```bash
git worktree remove .claude/worktrees/<slug>-<lane>   # refuses if files were never committed: ask, don't force
git branch -d lane/<slug>/<lane>
```

Close with finishing-a-development-branch.

## Lane prompt

Must work when pasted into a fresh session with nothing else:

```markdown
You are running one lane of a parallel plan.

Repo: <path>. Plan: <path>. Lane: <id>.
Write-set: <globs>. Anything outside it is read-only: if you need it, stop and report.
Resources: <port, database>.

1. Confirm the foundation commit <sha> and lanes <ids> are merged into main.
2. git worktree add .claude/worktrees/<slug>-<lane> -b lane/<slug>/<lane> main
   If it already exists, the lane is taken: stop. Then EnterWorktree(path: ".claude/worktrees/<slug>-<lane>").
3. Read "### Lane <id>" and the Contracts block in the plan. Execute only those tasks.
4. git rebase main at each task boundary. Never merge or push to main.
5. Done when <criteria> and `<verify>` passes after a final rebase.
6. Write lane-report.md at the worktree root: commits, verify output, requests for files or
   contract changes outside the write-set, blockers. Then stop.
```

Lanes can be human-run sessions (the main case), subagents with `isolation: "worktree"`, or agent teams; the format is the same.
