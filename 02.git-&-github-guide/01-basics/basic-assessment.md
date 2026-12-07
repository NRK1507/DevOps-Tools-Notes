# Assessment: Git Basics

Try each question before expanding its answer. Questions check understanding of the commands and workflows in this section.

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

