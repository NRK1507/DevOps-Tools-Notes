# Assessment: Advanced Git and GitHub

Try each question before expanding its answer. Questions check understanding of the commands and workflows in this section.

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

