# Assessment: Intermediate Git and GitHub

Try each question before expanding its answer. Questions check understanding of the commands and workflows in this section.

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
<summary><strong>11. Intermediate: When is rebase appropriate, and what is the risk of rebasing a shared branch?</strong></summary>

Rebase can replay local unpublished commits on an updated base to create a linear history. It changes commit IDs. Rebasing a branch others use can invalidate their history and require coordination; shared history should follow team policy. Use merge when preserving topology is preferred.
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

