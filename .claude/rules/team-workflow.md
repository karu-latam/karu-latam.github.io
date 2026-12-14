# Team workflow

<!-- Shared across the karu-latam repos. Copy as is; project specifics go in the root CLAUDE.md. See .claude/README.md. -->

Several developers, and several Claude sessions, work on this repo. Their branches, worktrees and
PRs are not yours to move. These rules are load-bearing: follow them exactly, on a developer's
computer, in Claude Code on the web and in the phone app.

## Issue → branch → PR

1. **Every change starts from a GitHub issue.** If none was named, find a matching open issue or
   ask before opening one. Don't start work without an issue number.
   - In a cloud session `gh issue …` and `gh pr …` fail (GraphQL is blocked). Use REST:
     `gh api repos/{owner}/{repo}/issues …`, `gh api repos/{owner}/{repo}/pulls …`.
2. **One issue → one branch → one PR.** Keep the diff scoped to the issue.
3. **Branch names are flat and issue-tied:** `<type>-issue-<N>`, with `<type>` one of `feat`,
   `fix`, `chore`, `docs`. Not path-style (`feat/foo`). A cloud session starts on a branch with a
   generated name: create the issue branch from the base branch first and work there.
4. **Base branch:** `staging` if the repo has one (CLAUDE.md says so), otherwise `main`. Always
   branch from `origin/<base>` after `git fetch`, never from a stale local ref.
5. **Never commit or push to `main` or `staging` directly**, and never push to a branch you didn't
   create in this session unless its owner asked.
6. **Open a PR into the base branch.** Title, body and comments in English. The body says what
   changed and why, how it was verified (and what wasn't), which docs changed, and any step needed
   before or after merging (migrations, env vars, settings). It links the issue (`Closes #<N>`).
7. **Don't merge.** A person reviews and merges. Merge only when a developer explicitly asks, for
   that PR, and after the checks pass.

## Worktrees (on a developer's computer)

The shared checkout stays on the base branch. Never `git checkout`/`git switch` another branch in
it: other sessions are using it. Do the work in a worktree, with `/start-work`:

- location `../<repo>-worktrees/<branch>`, next to the repo;
- one worktree per branch; reuse an existing one rather than making a second;
- remove it once its PR is merged or closed, after checking nothing is left unmerged.

Cloud sessions run in their own VM and don't need worktrees.

## Credentials and data

- **No production credentials in cloud sessions.** The cloud environment for karu repos carries
  none. Test against a local database (the cloud image has PostgreSQL 16; start it with
  `service postgresql start`) or not at all, and verify UI and integration changes on the branch's
  **Vercel preview deployment**.
- Never run migrations, seeds, scripts or deploys against production or staging from a session
  unless a developer asks for that exact command.
- **Secrets.** Never commit `.env*` files, keys or tokens, and never print env values. Personal
  settings (`.claude/settings.local.json`) stay out of git.
- Never force-push a shared branch, rewrite pushed history or skip hooks.

## Docs are part of every change

- A change that alters behaviour updates the docs that describe it, in the same PR. Run
  `/sync-docs` before opening the PR.
- List the docs you changed in the PR body, or say "no doc change" and why.
- Never rewrite history docs (archives, ADRs, post-mortems); add a new one instead.

## Working norms

- **Language.** Issues, PRs, code and docs are in English. Commit and UI-copy language is in
  CLAUDE.md.
- **Discuss before large plans or new docs.** Propose in chat or on the issue first.
- **Verify, don't assume.** Run the checks in CLAUDE.md. Report plainly what was verified and what
  wasn't.
- **Scratch files** go outside the repo.
