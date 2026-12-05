# Git and GitHub Learning Guide

A practical learning path for Git and GitHub, designed for DevOps and Platform Engineers preparing for interviews and working with real repositories, CI/CD pipelines, and production releases. Start with core concepts, then build toward team workflows, recovery, security, and operational use cases.

## Topics Covered

| # | Topic | Focus |
| --- | --- | --- |
| 01 | Version control and Git concepts | Working tree, staging area, commits, branches, remotes, and Git versus GitHub |
| 02 | Setup and repository basics | Git configuration, initialization, cloning, and repository status |
| 03 | Daily change workflow | Inspecting diffs, staging, writing commits, and reviewing history |
| 04 | Branching and integration | Branch creation, merge, rebase, conflict handling, and safe collaboration |
| 05 | Remotes and synchronization | Fetch, pull, push, upstream branches, and divergence |
| 06 | Investigation | Diff, log, show, blame, grep, and bisect for change analysis |
| 07 | Undo and recovery | Restore, revert, reset, reflog, and clean, with risk guidance |
| 08 | Temporary work and releases | Stash, tags, and release markers |
| 09 | Ignore rules and secrets | `.gitignore`, tracked files, credential response, and secret prevention |
| 10 | GitHub collaboration | Pull requests, reviews, branch protections, issues, Actions, and `gh` CLI |
| 11 | Security | Authentication, least privilege, protected branches, CI permissions, and scanning |
| 12 | Advanced workflows | Cherry-pick, interactive rebase, force-with-lease, submodules, and worktrees |
| 13 | DevOps and CI/CD use cases | Deployment investigation, release workflows, reproducible checkouts, and CI history needs |

## How to Use This Guide

1. Read [git-and-github.md](git-and-github.md) in order, starting with the Git concepts and daily commands.
2. Practice commands in a disposable repository before using them on shared or production branches.
3. For each change, inspect `git status`, `git diff`, and `git diff --staged` before committing.
4. Pay special attention to **Important** notes and recovery/security sections, which cover common DevOps and platform operations risks.
5. Complete [assessment.md](assessment.md) after each major section; expand the answers to check your reasoning.
6. Use local documentation (`git help <command>` or `git <command> -h`) and your team’s repository policy when options or workflows vary.

## Learning Outcomes

After completing the guide, you should be able to manage local changes and branches, collaborate through GitHub pull requests, diagnose repository and deployment history, select safe recovery commands, and apply Git practices that support secure, reviewable, reproducible releases.
