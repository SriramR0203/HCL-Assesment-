# HCL Technical Assessment

**Author:** R. Sriram  
**Assignment:** Assignment 2 – Git Scenario-Based Assessment  
**Environment Standard:** Git 2.28+, Bash-style CLI, `main` default branch, `origin` remote

## Assignment Overview

This repository contains the completed solutions for **Assignment 2 – Git Scenario-Based Assessment**. It addresses 20 practical, scenario-driven version control problems across two core modules: Git Fundamentals and Branching & Merging. Each solution provides the exact Git commands in execution order, command-by-command explanations, expected repository states, and concise written explanations where required.

## Topics Covered

| Part | Module | Topics | Questions |
| :--- | :--- | :--- | :--- |
| Part 1 | Git Fundamentals | Repository initialization, identity configuration, selective staging, cloning, remote setup, push/fetch/merge synchronization, `.gitignore` rules and exceptions, untracking committed secrets, SSH key authentication, commit amending | [Q01](Assignment-2-Git/Part-1-Git-Fundamentals/Q01.md) – [Q10](Assignment-2-Git/Part-1-Git-Fundamentals/Q10.md) |
| Part 2 | Branching and Merging | Branch creation and switching, branch renaming and safe cleanup, fast-forward vs. explicit merge commits, merge conflict resolution, merge aborting, linear rebasing, rebase conflict resolution and aborting, shared-branch workflow decisions, end-to-end release workflow | [Q11](Assignment-2-Git/Part-2-Branching-Merging/Q11.md) – [Q20](Assignment-2-Git/Part-2-Branching-Merging/Q20.md) |

## Table of Contents

### Part 1 – Git Fundamentals

| Question | Title | Difficulty | Solution |
| :--- | :--- | :--- | :--- |
| Q01 | Starting Version Control for a Billing Project | Easy | [Q01.md](Assignment-2-Git/Part-1-Git-Fundamentals/Q01.md) |
| Q02 | Configuring Identity and Making the First Commit | Easy | [Q02.md](Assignment-2-Git/Part-1-Git-Fundamentals/Q02.md) |
| Q03 | Committing Only the Finished Work | Easy | [Q03.md](Assignment-2-Git/Part-1-Git-Fundamentals/Q03.md) |
| Q04 | Joining a Team by Cloning the Repository | Easy | [Q04.md](Assignment-2-Git/Part-1-Git-Fundamentals/Q04.md) |
| Q05 | Publishing a Local Project to GitHub | Medium | [Q05.md](Assignment-2-Git/Part-1-Git-Fundamentals/Q05.md) |
| Q06 | Push Rejected: Syncing with Teammates | Medium | [Q06.md](Assignment-2-Git/Part-1-Git-Fundamentals/Q06.md) |
| Q07 | Keeping Passwords and Build Files Out of Git | Medium | [Q07.md](Assignment-2-Git/Part-1-Git-Fundamentals/Q07.md) |
| Q08 | A Password Was Already Committed | Medium | [Q08.md](Assignment-2-Git/Part-1-Git-Fundamentals/Q08.md) |
| Q09 | Moving from HTTPS to SSH | Hard | [Q09.md](Assignment-2-Git/Part-1-Git-Fundamentals/Q09.md) |
| Q10 | Fixing the Last Commit Before Pushing | Hard | [Q10.md](Assignment-2-Git/Part-1-Git-Fundamentals/Q10.md) |

### Part 2 – Branching and Merging

| Question | Title | Difficulty | Solution |
| :--- | :--- | :--- | :--- |
| Q11 | Building a Feature Without Touching main | Easy | [Q11.md](Assignment-2-Git/Part-2-Branching-Merging/Q11.md) |
| Q12 | Renaming and Cleaning Up Branches | Easy | [Q12.md](Assignment-2-Git/Part-2-Branching-Merging/Q12.md) |
| Q13 | Merging a Finished Feature in a Straight Line | Medium | [Q13.md](Assignment-2-Git/Part-2-Branching-Merging/Q13.md) |
| Q14 | Merging Parallel Work with a Merge Commit | Medium | [Q14.md](Assignment-2-Git/Part-2-Branching-Merging/Q14.md) |
| Q15 | Resolving a Merge Conflict in the Website Title | Medium | [Q15.md](Assignment-2-Git/Part-2-Branching-Merging/Q15.md) |
| Q16 | Cancelling a Risky Merge | Medium | [Q16.md](Assignment-2-Git/Part-2-Branching-Merging/Q16.md) |
| Q17 | Rebasing a Feature onto the Latest main | Hard | [Q17.md](Assignment-2-Git/Part-2-Branching-Merging/Q17.md) |
| Q18 | Conflict in the Middle of a Rebase | Hard | [Q18.md](Assignment-2-Git/Part-2-Branching-Merging/Q18.md) |
| Q19 | Merge or Rebase on a Shared Branch? | Hard | [Q19.md](Assignment-2-Git/Part-2-Branching-Merging/Q19.md) |
| Q20 | Release Week: Feature Branch to Production | Hard | [Q20.md](Assignment-2-Git/Part-2-Branching-Merging/Q20.md) |

## Git Commands and Concepts Learned

- **Repository Setup and Configuration:** `git init -b main`, `git config --global user.name`, `git config --global user.email`, `git clone <url> <dir>`
- **Staging, Committing, and History Inspection:** `git status`, `git add <files>`, `git commit -m`, `git commit --amend -m`, `git log --oneline`, `git log --oneline --graph`, `git log main..origin/main --oneline`
- **Ignore Rules and Index Management:** `.gitignore` patterns and negation (`!audit.log`), `git rm --cached` for untracking sensitive files without deleting local copies, and credential rotation best practices
- **Remotes and SSH Authentication:** `git remote add`, `git remote -v`, `git remote set-url`, `git push -u`, `git fetch`, `ssh-keygen -t ed25519`, `ssh-agent`, `ssh-add`, `ssh -T git@github.com`
- **Branching, Merging, and Rebasing:** `git switch -c`, `git branch --show-current`, `git branch -m`, `git branch -d`, `git push origin --delete`, `git merge --ff-only`, `git merge --no-ff`, `git merge --abort`, `git diff --name-only --diff-filter=U`, `git rebase`, `git rebase --continue`, `git rebase --abort`
- **Team Collaboration Safeguards:** Reviewing remote commits before merging, avoiding history rewrites on shared branches, resolving conflicts cleanly, and completing full feature-branch release lifecycles

## Assignment Completion Summary

- **Total Questions Completed:** 20 / 20 (Part 1: Q01–Q10, Part 2: Q11–Q20)
- **Validation Status:** All scenario command sequences verified against Git 2.28+ semantics and tested in isolated temporary local repositories with local bare remotes where applicable.
- **Repository Structure:** Organized cleanly under `Assignment-2-Git/Part-1-Git-Fundamentals/` and `Assignment-2-Git/Part-2-Branching-Merging/` with all relative links verified from `README.md`.
