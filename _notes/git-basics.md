---
title: Git Basics
date: 2023-02-25
topic: Programming
summary: A practical reference for managing changes, working with branches and navigating Git history.
---


## Getting started

Git is a distributed version control system that helps us track changes, collaborate with others and maintain a history of our work.

Whether I am developing software, writing Python scripts or managing research workflows, version control helps me keep track of how a project evolves.

### Initialise a repository

Navigate to your project directory and initialise a new Git repository.

```bash
git init
```

### Check the repository status

View modified, staged and untracked files.

```bash
git status
```

### Stage and commit changes

Staging determines which changes will be included in your next commit.

```bash
git add .
git commit -m "Initial commit"
```

> **Good practice**
>
> Review your changes before committing. Avoid including passwords, API keys, confidential research data or unnecessary simulation outputs.

### Modify the latest commit

```bash
git commit --amend
```

This replaces the latest commit with a new one, allowing you to update its message or include additional staged changes. Use it carefully when working with shared branches.



## Working with branches

Branches allow you to develop new features or test alternative approaches without immediately changing your main branch.

In research, this can be particularly useful when experimenting with different modelling approaches or data processing methods.

### List branches

```bash
git branch
```

### Create a branch

```bash
git branch feature
```

### Switch to a branch

```bash
git switch feature
```

### Create and switch in one step

```bash
git switch -c new-feature
```

You may also encounter the older `git checkout` syntax.

```bash
git checkout -b experiment
```

> **Research example**
>
> Suppose you want to test a new calibration method for a SWMM model. You could create a separate branch called `calibration-test` while keeping your original workflow intact.



## Merging & rebasing

Git provides two common approaches for integrating changes from different branches.

### Merge

Merge incorporates changes from another branch into your current branch.

```bash
git switch main
git merge feature
```

This integrates the work from `feature` into `main`.

### Rebase

Rebase reapplies your branch's commits on top of another branch.

```bash
git switch feature
git rebase main
```

> **Use with care**
>
> Rebasing can rewrite commit history. Avoid rebasing commits that other people are already using unless you have coordinated with them.

### Interactive rebase

```bash
git rebase -i HEAD~4
```

Opens an interactive editor that allows you to reorder, combine or edit the last four commits on a linear branch.



## Navigating history

### View commit history

```bash
git log --oneline
```

For a more visual representation of branches and commits, use:

```bash
git log --oneline --graph --all
```

### Understanding HEAD

`HEAD` normally refers to the currently checked-out branch. In a detached HEAD state, it refers directly to a commit.

- `HEAD^` refers to the first parent of the current commit.
- `HEAD~2` follows the first parent twice.
- `HEAD^2` refers to the second parent of a merge commit.

### Inspect a previous commit

```bash
git show HEAD~2
```

### Review changes

```bash
git diff
```

To inspect staged changes before committing:

```bash
git diff --staged
```



## Undoing changes

Different Git commands help you undo changes depending on whether they have been staged, committed or shared with others.

### Unstage a file

```bash
git restore --staged filename.py
```

This removes the file from the staging area while keeping your working changes.

### Undo the latest local commit

```bash
git reset --soft HEAD~1
```

This moves the current branch back one commit while keeping the changes staged.

### Revert a commit

```bash
git revert HEAD
```

Creates a new commit that reverses the changes introduced by the latest commit.

> **Reset or revert?**
>
> For changes already shared with others, `git revert` is generally preferable because it preserves the existing commit history.



## Remote repositories

Remote repositories allow you to synchronise your local work with services such as GitHub, GitLab or Bitbucket.

### Clone a repository

```bash
git clone https://github.com/username/repository.git
```

### View remote connections

```bash
git remote -v
```

### Fetch changes

```bash
git fetch origin
```

Downloads changes from the remote repository without automatically integrating them into your current branch.

### Pull changes

```bash
git pull --ff-only
```

Fetches remote changes and updates your current branch if a fast-forward update is possible.

### Push changes

```bash
git push origin main
```

### Set an upstream branch

```bash
git push -u origin feature
```

This pushes your feature branch and establishes its upstream tracking relationship.

### Track an existing remote branch

```bash
git switch --track origin/feature
```

### Push to a different branch name

```bash
git push origin local-branch:remote-branch
```



## Advanced commands

### Cherry-pick

Apply the changes introduced by a specific commit to your current branch.

```bash
git cherry-pick abc1234
```

Replace `abc1234` with the commit hash you want to apply.

### Create a tag

```bash
git tag v1.0
```

Tags are useful for marking important milestones, such as the version of a model used in a published research paper.

### Describe a commit

```bash
git describe --tags
```

Describes the current commit relative to a reachable tag.

### Temporarily save changes

```bash
git stash push -m "Work in progress"
```

To restore the most recently stashed changes:

```bash
git stash pop
```

### Find previous branch positions

```bash
git reflog
```

The reflog can help you locate commits after switching branches, resetting or rebasing.



## Quick reference

| Command      | Purpose                     |
|--------------|-----------------------------|
| `git init`   | Initialise a repository     |
| `git status` | Check working changes       |
| `git add`    | Stage changes               |
| `git commit` | Record staged changes       |
| `git branch` | List or manage branches     |
| `git switch` | Switch branches             |
| `git merge`  | Merge branch histories      |
| `git rebase` | Reapply commits             |
| `git fetch`  | Download remote changes     |
| `git pull`   | Fetch and integrate changes |
| `git push`   | Upload commits              |
| `git revert` | Reverse a commit            |
| `git log`    | View commit history         |
| `git diff`   | Compare changes             |
| `git stash`  | Temporarily save changes    |

