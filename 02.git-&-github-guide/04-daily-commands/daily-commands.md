# Daily Git Commands

Use a compact checklist for common daily repository work, with pointers to deeper explanations in the other levels.

## Daily Git command quick reference

These are common commands for day-to-day development. Review the state and diff before staging, committing, or discarding changes. The sections below explain each workflow in more detail.

| Command | Everyday use |
| --- | --- |
| `git clone <url>` | Copy a remote repository to your machine; see [Create or obtain a repository](../01-basics/basics.md#3-create-or-obtain-a-repository). |
| `git status` | See the current branch and which changes are staged, unstaged, or untracked. |
| `git diff` | Review unstaged changes; use `git diff --staged` to review what will go into the next commit. |
| `git add <file>` | Stage a specific file. `git add .` stages changes under the current directory, so check `git status` and review the staged diff before committing. Use `git add -p` to select individual hunks. |
| `git commit -m "message"` | Save staged changes as one logical commit. |
| `git log --oneline --graph --all` | View compact commit history across local and remote-tracking branches. |
| `git branch` | List local branches. Use `git switch -c <name>` to create and switch to a feature branch. |
| `git merge <branch>` | Merge the named branch into the currently checked-out branch. Confirm the current branch with `git status` first. |
| `git pull --rebase` | Fetch and replay local commits on the updated upstream branch. Use when this matches team policy; teams that require fast-forward-only updates should use `git pull --ff-only`. See [Remotes, fetch, pull, and push](../02-intermediate/intermediate.md#6-remotes-fetch-pull-and-push). |
| `git stash` / `git stash pop` | Temporarily save tracked working changes and reapply the latest stash later. `pop` can cause conflicts; use `git stash list` and `git stash apply` when you want to keep the stash until verified. |
| `git revert <commit>` | Safely undo a published commit by adding a new inverse commit; preferred for shared history. |
| `git reset --hard <commit>` | Move the current branch and discard tracked working-tree and staged changes. **Dangerous:** verify the branch and back up valuable work first. See [Undo and recovery](../02-intermediate/intermediate.md#8-undo-and-recovery). |

For a typical feature change, start with `git status`, inspect `git diff`, stage only the intended changes, review `git diff --staged`, then commit and push the feature branch for review.

## Branching strategies for different team sizes

A branching strategy is an agreement about where people do their work and how changes reach the main branch. Pick a workflow the team can follow consistently. In both examples below, protect `main` with review and CI checks, and avoid committing directly to it.

| Strategy | Best fit | Basic idea |
| --- | --- | --- |
| Trunk-based development with short-lived branches | Large application, many engineers, reliable automated tests, frequent releases | Everyone integrates small changes into `main` often. Feature branches last hours or a few days; feature flags can hide unfinished work. |
| GitHub Flow | Small application, small team, straightforward release process | Each change gets a branch and pull request. Review and test it, merge to `main`, then deploy. |

### Large application and large team: trunk-based development

**Example: A large online store is adding a new checkout option.** Several engineers are working on checkout, payments, and the mobile app at the same time. They use small branches and merge them into `main` frequently so their work does not drift far apart. A feature flag keeps the new checkout option turned off for customers until it is ready.

1. An engineer starts from the latest `main` and creates a short-lived branch:

   ```bash
   git switch main
   git pull --ff-only
   git switch -c feature/new-checkout-option
   ```

2. They make a small change, run tests, then commit and push the branch:

   ```bash
   git status
   git add -p
   git diff --staged
   git commit -m "Add checkout option behind feature flag"
   git push -u origin feature/new-checkout-option
   ```

3. They open a pull request. Automated tests run and a teammate reviews it. Once checks pass, the PR is merged into `main`.
4. The change can be deployed while the feature flag stays off. The team enables it for a small group first, checks production health, and expands access if everything works.
5. The branch is deleted after the PR is merged. If the feature needs more work, engineers create another small branch from the latest `main`.

This approach works well when the team can merge small changes often and has dependable tests and monitoring. Feature flags should have an owner and a removal plan so old switches do not accumulate.

### Small application and small team: GitHub Flow

**Example: A three-person team runs a booking website and needs to add a cancellation button.** One person makes the change on a branch, asks a teammate to review it in a pull request, then merges it. The team deploys the updated `main` after the checks pass.

1. Start from the current `main` and create a branch for the change:

   ```bash
   git switch main
   git pull --ff-only
   git switch -c feature/cancel-booking
   ```

2. Make and test the change. Commit and publish the branch:

   ```bash
   git status
   git add -p
   git diff --staged
   git commit -m "Add booking cancellation button"
   git push -u origin feature/cancel-booking
   ```

3. Open a pull request into `main`. Explain what changed and how it was tested. A teammate reviews it and the CI checks run.
4. Fix any review comments, push the updates, and merge the PR after approval and passing checks.
5. Deploy the new `main` through the normal release process, verify the booking flow, then delete the branch.

If a problem appears after release, the team can use a follow-up fix or `git revert` the change in a new PR. This keeps the shared history clear and reviewable.

### Quick choice

- Choose **trunk-based development** when many people need to integrate frequently and the team has strong automated testing, monitoring, and feature-flag practices.
- Choose **GitHub Flow** when the team wants a simple branch → pull request → merge → deploy process and does not need long-lived release branches.
- Team size is only a guide. A small team can use trunk-based development, and a large team can use GitHub Flow; choose based on integration frequency, release needs, and automation maturity.

## 4. Daily change and commit workflow

**Important:** Review the diff before staging and committing, particularly in deployment manifests, infrastructure code, and release branches.

| Task | Command | What it does / example |
| --- | --- | --- |
| Check state | `git status` | Show branch, staged, unstaged, and untracked files |
| Inspect edits | `git diff` | Compare working tree with index |
| Inspect staged edits | `git diff --staged` | Review exactly what the next commit includes |
| Stage a path | `git add path/to/file` | Add a file to the index |
| Stage interactively | `git add -p` | Select individual change hunks |
| Commit staged changes | `git commit -m "Fix readiness probe"` | Save the staged snapshot |
| Stage tracked edits and commit | `git commit -am "Update timeout"` | Shortcut for tracked files only; does not add untracked files |
| View concise history | `git log --oneline --decorate --graph -15` | See recent commits and branches |
| Inspect a commit | `git show <commit>` | Review commit metadata and patch |
| Rename/move a tracked file | `git mv old new` | Record a move in the index |
| Remove a tracked file | `git rm path` | Stage deletion and remove local file |

Typical sequence:

```bash
git status
git diff
git add -p
git diff --staged
git commit -m "Add deployment health check"
```

Use a concise imperative commit message that explains the change. Avoid bundling unrelated changes; smaller commits are easier to review, revert, and bisect.

## 16. Quick command checklist

```bash
git status --short --branch       # current state
git diff                          # unstaged changes
git diff --staged                 # staged changes
git fetch --all --prune           # update remote refs
git log --oneline --graph -15     # recent history
git show <commit>                 # inspect change
git branch -vv                    # branches and upstreams
git remote -v                     # remote locations
```

Before destructive or history-rewriting commands, confirm the branch, inspect status, and ensure valuable work is committed or backed up. Practice in a disposable repository.


