# Git & GitHub Workshop Assignment

## Student Details

Name: Kenisha Thakur

---

# Day 1: Git Foundations & Local Version Control

## Git Version

Command:

```bash
git --version
```

Output:

git version 2.54.0.windows.1

---

## Git Configuration

Commands Used:

```bash
git config --global user.name "Kenisha Thakur"
git config --global user.email "your-email@example.com"
```

---

## Difference Between Git and GitHub

Git:
- Version control system
- Works locally
- Tracks file changes

GitHub:
- Cloud platform
- Hosts Git repositories
- Enables collaboration

---

## Git Log

Command:

```bash
git log --oneline
```

Output:

8dfd5ed (HEAD -> main) Update README
b6773f0 Initial commit
07e4a69 (origin/main) Add practice files
8ce4114 (master) Initial commit

---

## Branch Rename Command

```bash
git branch -m old-branch-name new-branch-name
```

---

## Merge Conflict

A merge conflict occurs when the same file is modified differently in two branches and Git cannot merge automatically.

---

# Day 2: Advanced Git & GitHub Workflow

## Git Diff

Git diff shows changes between the working directory and the last commit.

---

## Git Stash

Commands:

```bash
git stash
git stash list
```

---

## Git Tags

Command:

```bash
git tag v1.0
```

---

## Git Reflog

Git reflog tracks all HEAD movements and helps recover lost commits.

---

## Fetch vs Pull

### git fetch
Downloads changes without merging.

### git pull
Downloads and merges changes automatically.

---

## Open Source Contribution Flow

1. Fork repository
2. Clone repository
3. Create branch
4. Make changes
5. Commit changes
6. Push branch
7. Create Pull Request
