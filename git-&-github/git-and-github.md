# Git and GitHub for DevOps & Platform Engineers

A practical path from version control fundamentals to production repository workflows. Commands progress from everyday local Git use to branching, recovery, collaboration, release management, and GitHub security. **Important** marks skills used frequently in CI/CD, code review, and incident response.

## 1. Version control and Git concepts

Version control records changes so teams can collaborate, review, restore, and release software safely. Git is a distributed version control system: each clone contains the repository history and can create commits locally. GitHub is a hosted collaboration platform for Git repositories, pull requests, issues, automation, and access controls; Git and GitHub are related but not the same thing.

| Concept | Meaning |
| --- | --- |
| Working tree | Files currently checked out and being edited |
| Staging area / index | Exact changes selected for the next commit |
| Commit | A saved snapshot with author, message, and parent history |
| Local repository | Commits and refs stored in the local `.git` directory |
| Remote | A named URL for another repository, often `origin` |
| Branch | A movable name pointing to a commit |
| `HEAD` | The current commit/branch checkout |
| Pull request (PR) | GitHub review and integration proposal for changes |

The normal path is **working tree → stage → commit → push → PR/review → merge**. Commits are local until pushed. Staging lets a commit contain only a reviewed subset of current edits.

## 2. Install, configure, and inspect

**Important:** Correct identity and branch defaults help produce traceable commits and predictable automation.

| Task | Command | Example / use |
| --- | --- | --- |
| Check version | `git --version` | `git --version` |
| Set global identity | `git config --global user.name "Name"` | Set the author name for new commits |
| Set global email | `git config --global user.email "name@example.com"` | Use the email associated with your GitHub account |
| Set initial branch | `git config --global init.defaultBranch main` | New repos start on `main` |
| Inspect config | `git config --list --show-origin` | Find which file supplied a setting |
| Set repo-only value | `git config user.email "work@example.com"` | Override identity in the current repository |
| Inspect help | `git help rebase` or `git <command> -h` | Check version-specific options |

`--global` applies to the current user; repository-local configuration overrides it. Avoid putting tokens in Git config, command histories, or remote URLs.

## 3. Create or obtain a repository

```bash
git init
git status --short --branch
git clone https://github.com/ORG/REPO.git
git clone --depth 1 https://github.com/ORG/REPO.git
```

`git init` creates a repository in the current directory. `git clone` downloads a working copy and configures its source as `origin`. A shallow clone (`--depth 1`) is useful for CI jobs that need only recent history; it can limit operations that require older commits or full ancestry.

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

## 5. Branches and integration

Branches isolate work. Use short-lived feature or fix branches and integrate frequently to reduce drift.

| Task | Command | Notes |
| --- | --- | --- |
| List branches | `git branch -vv` | Show local branches and upstream status |
| Create branch | `git switch -c feature/health-check` | Create and switch to a branch |
| Switch branch | `git switch main` | Prefer `switch` for branch changes |
| Delete merged local branch | `git branch -d feature/health-check` | Refuses when Git believes it is unmerged |
| Force-delete local branch | `git branch -D <branch>` | Destructive; use only after confirming work is disposable |
| Merge branch | `git merge feature/health-check` | Integrate branch into the current branch |
| Abort merge | `git merge --abort` | Return to pre-merge state when possible |
| Rebase onto latest base | `git rebase origin/main` | Replay current branch commits on updated `main` |
| Continue/abort rebase | `git rebase --continue` / `git rebase --abort` | Resolve conflicts then continue, or cancel |

### Merge and rebase

- **Merge** preserves branch topology and creates a merge commit when needed. It is a common choice for shared branches and PR merge strategies.
- **Rebase** replays commits and creates new commit IDs, producing a linear history. Rebase local, unpublished work freely; avoid rewriting shared history unless the team explicitly coordinates it.
- Resolve conflicts by editing files, then inspect `git status` and `git diff` before continuing. Do not mark a conflict resolved until the resulting file is correct.

## 6. Remotes, fetch, pull, and push

**Important:** Fetch and inspect before integrating changes to shared deployment or release branches.

| Task | Command | What it does |
| --- | --- | --- |
| List remotes | `git remote -v` | Show remote names and URLs |
| Add remote | `git remote add origin <url>` | Register another repository |
| Change remote URL | `git remote set-url origin <url>` | Update HTTPS/SSH location |
| Download remote refs | `git fetch origin` | Update remote-tracking refs without changing current files |
| Fetch all remotes | `git fetch --all --prune` | Update refs and remove stale remote-tracking refs |
| Inspect divergence | `git log --oneline --left-right HEAD...origin/main` | Show commits on each side |
| Integrate remote branch | `git pull --ff-only` | Fetch and fast-forward only; fails if histories diverged |
| Push current branch | `git push -u origin feature/health-check` | Publish branch and set its upstream |
| Push later commits | `git push` | Update configured upstream |
| Delete remote branch | `git push origin --delete feature/health-check` | Remove a remote branch; verify it is no longer needed |

`git pull` is generally fetch followed by integration (merge or rebase according to options/config). `git fetch` is safer for inspection because it does not alter the checked-out branch. Prefer an explicit team policy such as `git pull --ff-only` when unexpected merge commits should be avoided. A push can be rejected when remote history has advanced; fetch, inspect, integrate, then push again.

## 7. Diff, history, and investigation

These commands help answer “what changed, when, and where did it come from?” during reviews and production incidents.

```bash
git diff main...HEAD                  # changes introduced by this branch
git log --oneline -- path/to/file    # commits affecting a path
git blame -L 20,50 path/to/file      # last change to each line
git show <commit>                    # inspect one commit
git log --since="2 weeks ago" --author="Name" --oneline
git grep -n "IMAGE_TAG"              # search tracked files
git bisect start                     # binary-search history for a regression
git bisect bad                       # mark current revision as bad
git bisect good <known-good-commit>  # mark known-good revision; test prompted revisions
git bisect reset                     # finish and return to original checkout
```

`git blame` identifies the last commit that changed lines; it does not establish fault or intent. `git bisect` is most useful when a repeatable test can classify a revision as good or bad.

## 8. Undo and recovery

First run `git status` and inspect the target commit/path. Recovery commands have different effects on the working tree, index, and history.

| Need | Command | Effect / caution |
| --- | --- | --- |
| Unstage a file | `git restore --staged path` | Keep working-tree edits; remove them from index |
| Discard unstaged file edits | `git restore path` | Replaces working file from index; local edits are lost |
| Restore file from commit | `git restore --source=<commit> -- path` | Put historical file content in working tree |
| Safely undo a published commit | `git revert <commit>` | Add a new inverse commit; preferred for shared history |
| Move branch pointer, keep edits unstaged | `git reset --mixed <commit>` | Rewrites local branch history and changes index |
| Move pointer and keep edits staged | `git reset --soft <commit>` | Rewrites local branch history; leaves index/worktree |
| Discard tracked edits and move pointer | `git reset --hard <commit>` | Destructive to tracked local changes; verify first |
| Recover recent branch position | `git reflog` | Find recent local `HEAD`/branch movements |
| Remove untracked files preview | `git clean -nd` | Dry run; inspect the listed paths |
| Remove untracked files | `git clean -fd` | Deletes untracked files; destructive |

For a commit already shared with others, use `git revert` rather than rewriting published history. `reset --hard` and `clean -fd` can permanently discard local work. Back up or commit valuable changes first.

## 9. Stash and temporary work

```bash
git stash push -m "WIP: alert rule"
git stash list
git stash show -p stash@{0}
git stash apply stash@{0}  # apply but retain the stash
git stash pop              # apply and remove if successful
```

Stash saves tracked working-tree/index changes temporarily; include untracked files with `git stash push -u`. A stash is local and is not a substitute for a commit or backup.

## 10. Tags and releases

Tags mark important commits such as releases. Annotated tags include metadata and are suitable for release markers.

```bash
git tag -a v2.4.0 -m "Release 2.4.0"
git show v2.4.0
git push origin v2.4.0
git push origin --tags
```

Follow repository policy for tag naming and signing. Published release tags should be treated as immutable; changing a tag after consumers have used it can make builds non-reproducible.

## 11. Ignore rules and secret prevention

Put generated artifacts, local configuration, and credentials in `.gitignore` before staging. Patterns are relative to the ignore file; `!pattern` can re-include paths. Global excludes are useful for editor files but should not replace repository rules for shared build outputs.

```gitignore
.env
.env.*
!.env.example
*.log
dist/
terraform.tfstate*
```

`git status --ignored` helps inspect ignored paths. If a file is already tracked, adding it to `.gitignore` does not untrack it; use `git rm --cached <path>` and commit the change. This removes it from future snapshots but not from old history. If a credential was committed or pushed, revoke/rotate it immediately and follow the organization’s history-cleanup process; deleting the file alone does not remove the secret from history.

## 12. GitHub collaboration and pull requests

Typical workflow:

1. Update `main`, create a short-lived branch, and make a focused change.
2. Commit and push the branch.
3. Open a PR against the intended base branch; explain risk, validation, and rollout/rollback.
4. Review the diff, CI results, security checks, and required approvals.
5. Address feedback, keep branch current according to team policy, then merge using the repository’s configured strategy.
6. Confirm deployment/release status and close linked work items.

Important GitHub concepts include Issues (work tracking), PRs (review and merge), Actions (automation), branch protection/rulesets (merge controls), CODEOWNERS (review routing), and Releases (published version notes/assets). Repository UI and `gh` CLI can both manage these workflows.

### GitHub CLI (`gh`) quick reference

Install separately and authenticate using your organization’s approved method. `gh auth status` checks the active account; never paste tokens into commands or logs.

| Task | Command |
| --- | --- |
| Create PR | `gh pr create --base main --title "Add health check" --body "Summary and validation"` |
| Inspect PR | `gh pr view --web` or `gh pr view <number>` |
| Check PR status | `gh pr checks <number>` |
| List workflow runs | `gh run list` |
| Inspect failed run | `gh run view <run-id> --log-failed` |
| Create issue | `gh issue create --title "..." --body "..."` |

Confirm the selected repository and account before running commands that create, merge, or close remote objects.

## 13. Authentication and repository security

- Use organization-approved SSH keys, credential managers, or short-lived identity federation; use least-privilege access.
- Protect default/release branches with required reviews, status checks, and restrictions on force-push/deletion where appropriate.
- Require CI checks and review ownership for production infrastructure, deployment workflows, and security-sensitive files.
- Store CI credentials in protected GitHub Actions secrets or an external secret manager. Scope permissions narrowly and rotate credentials.
- Prefer pinned, reviewed actions and least-privilege `GITHUB_TOKEN` permissions in workflows.
- Enable secret scanning, push protection, dependency/security checks, and audit controls according to organizational policy.
- Never commit private keys, access tokens, kubeconfigs, cloud credentials, production `.env` files, or state containing secrets.

## 14. Advanced workflows used in operations

### Cherry-pick a focused fix

```bash
git switch release/2.4
git cherry-pick <commit>
```

Applies a commit to the current branch as a new commit. Useful for backports; verify dependencies and test the resulting patch. Use `git cherry-pick --abort` if conflict resolution should be abandoned.

### Interactive rebase and squash

```bash
git rebase -i HEAD~4
```

Edit the todo list to reorder, fix up, or squash commits. This rewrites commit IDs. Use for unpublished work or follow the team’s explicit shared-branch policy; do not casually force-push shared branches.

### Safer force push after a coordinated rewrite

```bash
git push --force-with-lease
```

Only use when rewriting a branch is intended and coordinated. `--force-with-lease` checks the remote ref has not advanced unexpectedly; it still rewrites remote history. Avoid plain `--force` on shared branches.

### Submodules and worktrees (reference)

`git submodule update --init --recursive` initializes pinned submodules when a project uses them. `git worktree add ../repo-hotfix hotfix/urgent` checks out another branch in a separate directory without another clone; remove it with `git worktree remove <path>` after checking for uncommitted work.

## 15. Common production and CI/CD workflows

### Start work from current main

```bash
git fetch origin
git switch main
git pull --ff-only
git switch -c fix/rollback-timeout
```

### Inspect a failed deployment change

```bash
git status --short --branch
git log --oneline --decorate -10
git show <deployed-commit>
git diff <known-good-commit>..<deployed-commit> -- deploy/
```

Correlate the deployed commit SHA with the CI artifact and environment. Prefer a reviewed revert or forward fix through the normal deployment pipeline over editing production state without a recorded change.

### CI checkout considerations

- Pin the intended ref/commit and record the resulting commit SHA in build metadata.
- Use shallow checkout when compatible with versioning, changelog, and `git describe` requirements; fetch more history when those need it.
- Avoid embedding credentials in clone URLs or verbose logs; use the CI platform’s scoped credentials.
- Keep generated build outputs and environment-specific secrets out of source history.
- Make pipeline behavior deterministic: explicit base/ref, clean checkout, and reproducible dependency/version inputs.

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
