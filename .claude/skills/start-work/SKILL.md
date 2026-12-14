---
name: start-work
description: Set up the branch (and, on a developer's computer, an isolated git worktree) for a new issue, so parallel sessions never clobber each other. Use at the start of any session that will write code, and to tear the worktree down after its PR merges.
---

# start-work

<!-- Shared across the karu-latam repos. Copy as is; see .claude/README.md. -->

The rules are in `.claude/rules/team-workflow.md`. This is the procedure.

You need the issue number `<N>` and a type (`feat`, `fix`, `chore` or `docs`). The base branch is
`staging` if CLAUDE.md says the repo has one, otherwise `main`.

## In a cloud session (`CLAUDE_CODE_REMOTE=true`)

The VM is already isolated. Just put the work on the right branch:

```
git fetch origin --prune
git checkout -b <type>-issue-<N> origin/<base>
```

Dependencies were installed by the SessionStart hook. Then work, and open the PR from this branch.

## On a developer's computer

### 0. Guard

Never `git checkout`/`git switch` in the shared checkout: other sessions use it. Check what is live:

```
git worktree list
```

If a worktree already exists for the branch, use it.

### 1. Create the worktree

From the repo root (`<repo>` is the folder name):

```
git fetch origin --prune
git worktree add ../<repo>-worktrees/<type>-issue-<N> -b <type>-issue-<N> origin/<base>
```

- **Branch off `origin/<base>`, never the local ref.** It goes stale fast and causes phantom
  conflicts.
- **`../<repo>-worktrees/`** is the only place for worktrees: not inside the repo, not in a temp
  folder the OS may clean.

### 2. Make it runnable

A worktree has no `node_modules` and no env files.

```
cd ../<repo>-worktrees/<type>-issue-<N>
cp ../../<repo>/.env* .   # gitignored, so they don't come across; skip .env.example
npm ci                    # or the install step in CLAUDE.md
```

Run any generate step CLAUDE.md lists (for example `npx prisma generate`). Tell the developer the
worktree path.

### 3. Tear down after the PR merges

Verify first; don't assume:

```
gh pr list --state open --head <type>-issue-<N>   # nothing open?
git rev-list --count origin/<base>..<type>-issue-<N>   # 0, or the PR was squash-merged
git -C ../<repo>-worktrees/<type>-issue-<N> status --short   # nothing uncommitted?
```

If any says otherwise, stop and report what is unmerged. Otherwise:

```
git worktree remove ../<repo>-worktrees/<type>-issue-<N>
git branch -D <type>-issue-<N>
git worktree prune
```

Removing a worktree deletes its `node_modules` too, which can take a while on Windows; run it in
the background.
