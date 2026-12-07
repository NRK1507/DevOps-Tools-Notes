# Assessment: Daily Git Commands

Try each question before expanding its answer. Practice in a disposable repository and check the status and diff at each step.

<details>
<summary><strong>1. Put the everyday change workflow in a safe order: inspect, stage, commit.</strong></summary>

```bash
git status --short --branch
git diff
git add -p
git diff --staged
git commit -m "Describe the change"
```

Check what is changed before staging, then review the staged patch before creating the commit.
</details>

<details>
<summary><strong>2. What is the difference between <code>git add &lt;file&gt;</code>, <code>git add .</code>, and <code>git add -p</code>?</strong></summary>

`git add <file>` stages a chosen path. `git add .` stages changes under the current directory and may include unrelated work. `git add -p` lets you choose change hunks. Use `git status` and `git diff --staged` to verify the selection.
</details>

<details>
<summary><strong>3. What does <code>git log --oneline --graph --all</code> show?</strong></summary>

It shows a compact commit history graph for all local refs, including local and remote-tracking branches available in the clone. It does not automatically fetch new remote commits; run `git fetch` first to update remote-tracking refs.
</details>

<details>
<summary><strong>4. When should you use <code>git pull --rebase</code> versus <code>git pull --ff-only</code>?</strong></summary>

Use `--rebase` when the team policy is to replay unpublished local commits on top of fetched upstream commits. Use `--ff-only` when the branch should only advance without creating a merge commit and divergence should stop for manual handling. Follow the repository policy and inspect fetched changes when unsure.
</details>

<details>
<summary><strong>5. You need to switch branches but have unfinished tracked changes. How can stash help, and what should you check after applying it?</strong></summary>

```bash
git stash push -m "WIP description"
git switch another-branch
git switch -
git stash pop
git status
```

`stash pop` can conflict. Review `git status` and the resulting diff before continuing. Use `git stash list` and `git stash apply` if you want to keep the saved stash until you confirm the changes are restored correctly.
</details>

<details>
<summary><strong>6. A published commit must be undone. Why use <code>git revert</code> instead of <code>git reset --hard</code>?</strong></summary>

`git revert <commit>` adds a new commit that undoes the change while preserving shared history. `git reset --hard <commit>` moves the current branch and discards tracked staged and working-tree changes; it can lose work and rewrite local history. Do not use it as a routine way to undo a published commit.
</details>

<details>
<summary><strong>7. A large product team merges small changes into <code>main</code> every day and uses feature flags. Which strategy fits, and what keeps it safe?</strong></summary>

Trunk-based development with short-lived branches is a good fit. Keep branches short, merge small reviewed changes often, require automated checks, and use feature flags to control when unfinished or newly deployed functionality is visible. Monitor the rollout and remove flags when they are no longer needed.
</details>

<details>
<summary><strong>8. A three-person team wants review before each website change is deployed. Describe the GitHub Flow steps.</strong></summary>

Create a branch from current `main`, make and test the change, push the branch, open a pull request, get review and passing checks, merge into `main`, deploy, and verify the change. Delete the branch when it is no longer needed.
</details>

<details>
<summary><strong>9. Does team size alone decide which branching strategy to use?</strong></summary>

No. Team size is a useful clue, but also consider how often changes need to integrate, how releases are made, and whether automated tests and monitoring are reliable. Select the simplest workflow that supports the team’s release and safety needs.
</details>
