# Assessment: Git and GitHub for DevOps & Platform Engineers

Try each question before expanding its answer. Questions progress from core Git commands to collaboration, recovery, security, and production scenarios.

<details>
<summary><strong>1. Basic: Explain the working tree, staging area, commit, local repository, and remote.</strong></summary>

The working tree contains checked-out files and edits. The staging area selects the changes for the next snapshot. A commit saves that staged snapshot in local history. The local repository holds commits and refs; a remote is a named URL for another repository. A push publishes local commits to a remote.
</details>

<details>
<summary><strong>2. Basic: Show the current branch and file state, then inspect unstaged and staged changes.</strong></summary>

```bash
git status --short --branch
git diff
git diff --staged
```

Review both diffs before committing so you know exactly what will be recorded.
</details>

<details>
<summary><strong>3. Basic: Create a feature branch, stage only selected changes, and commit them.</strong></summary>

```bash
git switch -c feature/health-check
git add -p
git diff --staged
git commit -m "Add deployment health check"
```

Interactive staging keeps unrelated edits out of the commit.
</details>

<details>
<summary><strong>4. Intermediate: What is the difference between fetch and pull? Which should you use to inspect remote changes first?</strong></summary>

`git fetch` updates remote-tracking refs without changing the checked-out branch or files. `git pull` fetches and then integrates changes by merge or rebase. Fetch first when you want to inspect incoming commits before deciding how to integrate them.

```bash
git fetch origin
git log --oneline --left-right HEAD...origin/main
```
</details>

<details>
<summary><strong>5. Intermediate: Your branch and `origin/main` have diverged. How do you inspect and integrate without blindly creating a merge commit?</strong></summary>

Fetch, inspect both sides and the diff, then follow the repository policy. For a fast-forward-only policy:

```bash
git fetch origin
git log --oneline --left-right HEAD...origin/main
git diff HEAD...origin/main
git pull --ff-only
```

If fast-forward is impossible, coordinate or rebase/merge deliberately; do not discard either side without review.
</details>

<details>
<summary><strong>6. Intermediate: A tracked file has unstaged edits you want to discard, while another file is staged but should remain edited and become unstaged. What commands apply?</strong></summary>

```bash
git restore path/to/discard-edits
git restore --staged path/to/keep-edits
```

The first replaces the working file from the index and loses its unstaged edits. The second removes the file from the index but keeps its working-tree content. Check paths and status before running either.
</details>

<details>
<summary><strong>7. Intermediate: A bad commit was already pushed to a shared branch. How should it be undone?</strong></summary>

Use `git revert <commit>` and push the new inverse commit through the normal review process. Reverting preserves shared history. `git reset` plus force push rewrites history and can disrupt collaborators.
</details>

<details>
<summary><strong>8. Scenario: You accidentally reset a local branch and cannot find a commit. What can help recover it?</strong></summary>

```bash
git reflog
git show <candidate-commit>
git branch recovery <candidate-commit>
```

The reflog records recent local `HEAD` and branch movements. Verify the candidate commit before creating a recovery branch; reflog entries eventually expire.
</details>

<details>
<summary><strong>9. Scenario: A credential was accidentally committed and pushed. What actions are required?</strong></summary>

Revoke or rotate the credential immediately and assess access/logs for misuse. Notify the relevant security/operations owners and follow the incident process. Remove the secret from current files and prevent recurrence with ignore rules and secret scanning. History cleanup may be needed, but rewriting history does not replace credential rotation because clones and caches may retain the old value.
</details>

<details>
<summary><strong>10. Scenario: `git clean` is proposed to fix a dirty CI workspace. How do you preview it, and what risk remains?</strong></summary>

```bash
git clean -nd
```

This dry run lists untracked paths that `git clean -fd` would delete. Review the list and ensure required artifacts are not untracked before deletion. The force form is destructive; CI should use a disposable, isolated workspace where possible.
</details>

<details>
<summary><strong>11. Intermediate: When is rebase appropriate, and what is the risk of rebasing a shared branch?</strong></summary>

Rebase can replay local unpublished commits on an updated base to create a linear history. It changes commit IDs. Rebasing a branch others use can invalidate their history and require coordination; shared history should follow team policy. Use merge when preserving topology is preferred.
</details>

<details>
<summary><strong>12. Scenario: A production deployment introduced a regression. What Git evidence should you collect before choosing rollback or fix-forward?</strong></summary>

```bash
git status --short --branch
git log --oneline --decorate -10
git show <deployed-commit>
git diff <known-good-commit>..<deployed-commit>
```

Confirm the deployed commit SHA against the build artifact and environment, identify the relevant changes, and correlate with deployment and incident timelines. Choose a reviewed revert or fix-forward, then deploy and verify through the normal pipeline.
</details>

<details>
<summary><strong>13. Scenario: CI cannot generate the changelog because the checkout is shallow. What is happening?</strong></summary>

A shallow clone downloads limited commit history, so older tags/ancestors may not exist locally. Configure checkout depth/full history or fetch the required tags and base range. Keep shallow clones when full history is unnecessary because they reduce checkout time and bandwidth.
</details>

<details>
<summary><strong>14. Intermediate: How do you publish a release marker, and why should a published release tag be treated as immutable?</strong></summary>

```bash
git tag -a v2.4.0 -m "Release 2.4.0"
git push origin v2.4.0
```

Tags make a release commit addressable. Moving a published tag can make builds and deployments non-reproducible because consumers may resolve the same version name to different commits.
</details>

<details>
<summary><strong>15. Scenario: A push is rejected because the remote branch advanced. What is a safe next sequence?</strong></summary>

```bash
git fetch origin
git log --oneline --left-right HEAD...origin/<branch>
```

Inspect the remote commits and integrate using the team’s merge/rebase policy, resolve and test conflicts, then push. Do not immediately force-push over teammates’ commits.
</details>

<details>
<summary><strong>16. Advanced: What does `--force-with-lease` protect against, and when is it appropriate?</strong></summary>

It checks that the remote ref is still at the value your local Git expects before replacing it, reducing the chance of overwriting a newly pushed commit. It still rewrites remote history. Use only for an intentional, coordinated rewrite on a branch where policy permits it; avoid force pushing shared/release branches.
</details>

<details>
<summary><strong>17. Scenario: Describe a GitHub PR control set for infrastructure or deployment workflow changes.</strong></summary>

Require review from appropriate CODEOWNERS, passing CI/security checks, and protected default/release branches. Limit who can bypass checks or force-push. Use least-privilege workflow token permissions and protected secrets. Review the exact diff and rollout/rollback plan before merge.
</details>

<details>
<summary><strong>18. Advanced: When would you use cherry-pick, bisect, and reflog?</strong></summary>

- `cherry-pick` applies a focused commit to another branch, often for a release backport.
- `bisect` binary-searches commit history to find the change that introduced a reproducible regression.
- `reflog` finds recent local branch/HEAD positions after resets, rebases, or accidental branch movement.

Each solves a different problem; inspect the resulting commits and test before publishing changes.
</details>
