# Git Workflow Training: From Zero to Production

> A hands-on, step-by-step guide to master Git for solo developers deploying production applications.

---

## 🎯 Workflow Overview

```
Initialize Repo
     ↓
Create dev branch
     ↓
Create feature branch → Work → Commit → PR to dev
     ↓
Merge to dev (triggers CI/staging deployment)
     ↓
Create release branch → PR to main
     ↓
Merge to main (triggers CI/production deployment)
```

---

## 📚 Part 1: Initialize Git Repository

### Step 1: Create a new repository (or initialize existing project)

```bash
# Navigate to your project folder
cd C:\Users\bilva_labs\Desktop\git_class

# Initialize git (if not already done)
git init

# Check status
git status
# Output: On branch master, No commits yet
```

### Step 2: Make your first commit

**⚠️ Important:** You MUST make at least one commit before creating other branches.

```bash
# Stage all files
git add .

# Make first commit
git commit -m "chore: initial commit"

# Verify
git log --oneline
# Output: abc1234 chore: initial commit
```

### Step 3: Rename master to main (modern convention)

```bash
# Rename the branch
git branch -m master main

# Verify
git branch
# Output: * main
```

---

## 🌿 Part 2: Create Branch Structure

### Step 1: Create dev branch

```bash
# Create dev branch from main
git checkout -b dev

# Verify
git branch
# Output:
#   main
# * dev
```

### Step 2: Push to GitHub

```bash
# First time: create remote repository on GitHub
# Then add remote URL
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Push main branch
git push -u origin main

# Push dev branch
git push -u origin dev

# Verify remotes
git remote -v
# Output:
# origin  https://github.com/YOUR_USERNAME/YOUR_REPO.git (fetch)
# origin  https://github.com/YOUR_USERNAME/YOUR_REPO.git (push)
```

---

## 🔧 Part 3: Feature Development Workflow

### Step 1: Start a new feature

```bash
# Always start from dev
git checkout dev

# Pull latest changes
git pull origin dev

# Create feature branch
git checkout -b feature/user-authentication

# Verify you're on the right branch
git branch
# Output:
#   dev
#   main
# * feature/user-authentication
```

### Step 2: Do your work and commit

```bash
# Create or modify files
# Example: create a new file
echo "// Login component" > login.js

# Check what changed
git status
# Output: Untracked files: login.js

# Stage files
git add login.js

# OR stage all changes
git add .

# Commit with conventional format
git commit -m "feat(auth): add login component skeleton"

# Continue working...
echo "// Validation logic" >> login.js
git add .
git commit -m "feat(auth): add form validation"

# View your commits
git log --oneline
# Output:
# def5678 feat(auth): add form validation
# abc1234 feat(auth): add login component skeleton
```

### Step 3: Push feature branch

```bash
# Push to remote (creates the branch on GitHub)
git push -u origin feature/user-authentication

# For subsequent pushes (after first -u)
git push
```

### Step 4: Create Pull Request (on GitHub)

1. Go to your repo on GitHub
2. You'll see a banner: "feature/user-authentication had recent pushes"
3. Click **"Compare & pull request"**
4. Set: `base: dev` ← `compare: feature/user-authentication`
5. Add title and description
6. Click **"Create pull request"**

**✨ This triggers CI checks (lint, tests, build)**

### Step 5: Merge to dev

Once CI passes:

**Option A: On GitHub (recommended)**
- Click **"Squash and merge"** button
- Delete the feature branch (checkbox)

**Option B: Command line**
```bash
# Switch to dev
git checkout dev

# Pull latest
git pull origin dev

# Merge feature
git merge --no-ff feature/user-authentication

# Push
git push origin dev

# Delete local feature branch
git branch -d feature/user-authentication

# Delete remote feature branch
git push origin --delete feature/user-authentication
```

**🚀 Merging to `dev` triggers:**
- CI pipeline (tests, lint, build)
- Automated deployment to **staging environment**

---

## 🎬 Part 4: Release to Production

### Step 1: Create release branch

```bash
# Start from updated dev
git checkout dev
git pull origin dev

# Create release branch
git checkout -b release/v1.0.0

# Bump version numbers (if applicable)
# Example: update package.json, version.txt, etc.
echo "1.0.0" > version.txt
git add version.txt
git commit -m "chore(release): bump version to 1.0.0"

# Push release branch
git push -u origin release/v1.0.0
```

### Step 2: Create Pull Request to main

1. On GitHub: `base: main` ← `compare: release/v1.0.0`
2. Title: "Release v1.0.0"
3. Description: List all features/fixes in this release
4. Create PR

**✨ This triggers:**
- Full CI suite (integration tests, E2E tests)
- Security scans
- Build verification

### Step 3: Merge to main and tag

**On GitHub:**
1. Click **"Merge pull request"** (use merge commit, not squash)
2. Delete release branch

**On command line (after merge):**
```bash
# Switch to main
git checkout main

# Pull the merge
git pull origin main

# Create annotated tag
git tag -a v1.0.0 -m "Release 1.0.0 - First production release"

# Push tag
git push origin v1.0.0

# View tags
git tag -l
# Output: v1.0.0
```

**🚀 Pushing to `main` or pushing a tag triggers:**
- Production CI pipeline
- Automated deployment to **production environment**
- Release notes generation
- Notifications (Slack, email)

### Step 4: Back-merge to dev

```bash
# Keep dev in sync with main
git checkout dev
git pull origin dev
git merge main
git push origin dev
```

---

## 🚨 Part 5: Hotfix Workflow (Emergency Production Fix)

### When to use
- Critical bug in production
- Security vulnerability
- Data corruption issue

### Steps

```bash
# 1. Start from main (current production code)
git checkout main
git pull origin main

# 2. Create hotfix branch
git checkout -b hotfix/critical-login-bug

# 3. Fix the issue
# ... edit files ...
git add .
git commit -m "fix(auth): resolve login token expiry issue"

# 4. Push
git push -u origin hotfix/critical-login-bug

# 5. Create PR to main (SKIP normal review for emergencies)
# On GitHub: base: main ← compare: hotfix/critical-login-bug

# 6. Merge to main
# This immediately triggers production deployment

# 7. Tag the hotfix
git checkout main
git pull origin main
git tag -a v1.0.1 -m "Hotfix 1.0.1 - Login bug"
git push origin v1.0.1

# 8. Back-merge to dev
git checkout dev
git pull origin dev
git merge main
git push origin dev

# 9. Delete hotfix branch
git branch -d hotfix/critical-login-bug
git push origin --delete hotfix/critical-login-bug
```

---

## 🎨 Part 6: Advanced Git Commands

### View history

```bash
# Simple log
git log --oneline

# Graphical log
git log --oneline --graph --decorate --all

# Last 5 commits
git log --oneline -5

# Commits by author
git log --author="Your Name"

# Commits in date range
git log --since="2025-01-01" --until="2025-01-31"
```

### Undo changes

```bash
# Discard unstaged changes in a file
git checkout -- filename.js

# Unstage a file (keep changes)
git reset HEAD filename.js

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes) ⚠️ DANGEROUS
git reset --hard HEAD~1

# Revert a commit (creates new commit)
git revert abc1234
```

### Stash work in progress

```bash
# Save current work temporarily
git stash

# OR with a message
git stash save "WIP: login form"

# List stashes
git stash list
# Output:
# stash@{0}: WIP: login form
# stash@{1}: WIP: header component

# Apply most recent stash
git stash pop

# Apply specific stash
git stash apply stash@{1}

# Delete a stash
git stash drop stash@{0}

# Clear all stashes
git stash clear
```

### Compare changes

```bash
# See changes not yet staged
git diff

# See changes staged for commit
git diff --staged

# Compare two branches
git diff main..dev

# Compare two commits
git diff abc1234 def5678
```

### Rebase (advanced)

```bash
# Update feature branch with latest dev changes
git checkout feature/my-feature
git rebase dev

# Interactive rebase (squash, reorder commits)
git rebase -i HEAD~3

# Abort a rebase
git rebase --abort
```

---

## 📋 Part 7: Daily Commands Cheat Sheet

### Morning routine
```bash
git checkout dev
git pull origin dev
git checkout -b feature/new-feature
```

### During work
```bash
git status                    # see what changed
git add .                     # stage all
git commit -m "type: message" # commit
git push                      # backup to GitHub
```

### End of feature
```bash
git push -u origin feature/new-feature  # first push
# Open PR on GitHub: feature → dev
# After merge:
git checkout dev
git pull origin dev
git branch -d feature/new-feature
```

### Release day
```bash
git checkout dev
git pull origin dev
git checkout -b release/v1.2.0
# ... version bump ...
git push -u origin release/v1.2.0
# Open PR: release → main
# After merge:
git checkout main
git pull origin main
git tag -a v1.2.0 -m "Release 1.2.0"
git push origin v1.2.0
```

---

## 🎓 Part 8: Commit Message Conventions

### Format
```
<type>(<scope>): <subject>

<optional body>

<optional footer>
```

### Types
- `feat` – new feature
- `fix` – bug fix
- `docs` – documentation only
- `style` – formatting, missing semicolons
- `refactor` – code change that neither fixes nor adds
- `test` – adding tests
- `chore` – build process, tooling

### Examples
```bash
git commit -m "feat(auth): add JWT token refresh"
git commit -m "fix(ui): resolve button alignment on mobile"
git commit -m "docs(readme): update installation steps"
git commit -m "chore(deps): upgrade React to v18"
git commit -m "test(api): add integration tests for user endpoint"
```

---

## ✅ Part 9: Pre-Flight Checklist

Before you start working:
- [ ] `git status` – clean working directory?
- [ ] `git pull origin dev` – latest code?
- [ ] `git checkout -b feature/xyz` – on new feature branch?

Before you commit:
- [ ] `git status` – only intended files staged?
- [ ] No secrets (.env files, API keys)?
- [ ] Tests passing locally?
- [ ] Code linted?

Before you merge to dev:
- [ ] PR created?
- [ ] CI checks passing?
- [ ] Code reviewed (or self-reviewed)?

Before you merge to main:
- [ ] All features tested on staging?
- [ ] Version bumped?
- [ ] Release notes prepared?
- [ ] Database migrations tested?

---

## 🚀 Part 10: CI/CD Trigger Points

| Action | Branch/Tag | CI Jobs Triggered | Deployment |
|--------|------------|-------------------|------------|
| Push to `feature/*` | `feature/xyz` | Lint, Unit Tests | ❌ None |
| Merge PR to `dev` | `dev` | Lint, Unit Tests, Build | ✅ Staging |
| Merge PR to `main` | `main` | Full Suite, Integration, E2E | ✅ Production |
| Push tag `v*` | `v1.2.3` | Full Suite, Build, Docker Push | ✅ Production |
| Push to `hotfix/*` | `hotfix/xyz` | Lint, Unit Tests | ❌ None |

---

## 🎯 Summary: Your Git Mastery Path

1. ✅ **Initialize** – `git init`, first commit, create branches
2. ✅ **Feature** – branch → work → commit → push → PR → merge to dev
3. ✅ **Release** – release branch → PR to main → tag
4. ✅ **Hotfix** – hotfix branch → main → tag → back-merge to dev
5. ✅ **Monitor** – CI/CD handles deployments automatically

**You are now a Git Pro!** 🎓

Keep this guide handy and refer to it whenever you need a refresher on the workflow.

---

*Last updated: 2025-11-25*
