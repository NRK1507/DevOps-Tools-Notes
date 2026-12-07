# Git Basics

Start with Git concepts, setup, repository creation, cloning, and the working tree.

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

