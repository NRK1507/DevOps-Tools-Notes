# Intermediate Git and GitHub

Practice branching, remotes, history investigation, safe recovery, releases, and pull request collaboration.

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

