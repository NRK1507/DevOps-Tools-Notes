# Advanced Git and GitHub

Apply security controls, advanced history operations, and Git workflows to CI/CD and production incidents.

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

