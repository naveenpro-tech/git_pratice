# Git Pro Checklist

> A concise, production‑grade Git workflow for a solo developer. Keep this file in `docs/` and refer to it before any Git operation.

---

## 1️⃣ Repository & Branch Structure
- [ ] `main` – protected, production‑ready
- [ ] `dev` – integration branch
- [ ] `feature/*` – isolated work
- [ ] `release/*` – pre‑release stabilization
- [ ] `hotfix/*` – emergency fixes

## 2️⃣ Initial Setup
- [ ] Create repo on GitHub
- [ ] Clone locally
- [ ] Initialise `dev` branch and push
- [ ] Protect `main` (require status checks, signed commits optional)

## 3️⃣ Commit Discipline
- [ ] Atomic, single‑purpose commits
- [ ] Use conventional commit format `type(scope): subject`
- [ ] Sign commits (`git commit -S`) if desired
- [ ] No secrets or large binaries in repo

## 4️⃣ Feature‑Branch Workflow
- [ ] `git checkout dev && git pull`
- [ ] `git checkout -b feature/<name>`
- [ ] Work → `git add .` → `git commit -m "type(scope): msg"`
- [ ] Push branch, open PR to `dev`
- [ ] After CI passes, squash‑merge PR, delete branch

## 5️⃣ Release Process
- [ ] Create `release/vX.Y.Z` from `dev`
- [ ] PR `release/* → main`
- [ ] Tag release: `git tag -a vX.Y.Z -m "Release X.Y.Z"`
- [ ] Push tag to trigger production deployment

## 6️⃣ Hotfix Flow
- [ ] `git checkout -b hotfix/<name>` from `main`
- [ ] Fix, commit, push
- [ ] PR → `main` (fast‑track)
- [ ] Merge back to `dev`

## 7️⃣ GitHub Extras
- [ ] Issues + Labels (`bug`, `enhancement`)
- [ ] Projects board (Kanban)
- [ ] Milestones for releases
- [ ] CODEOWNERS (future collaborators)
- [ ] Draft PRs for early CI feedback

## 8️⃣ Safety Nets & Rollbacks
- [ ] `git revert <merge‑sha>` to undo bad merges
- [ ] Remove accidental secrets with `git filter-repo`
- [ ] Deploy previous tag if release breaks

## 9️⃣ One‑Page Cheat Sheet (copy‑paste)
```
# Branches
main      – production (protected)
dev       – integration
feature/* – work in progress
release/* – final QA
hotfix/*  – emergency fixes

# Workflow
1️⃣ git checkout dev && git pull
2️⃣ git checkout -b feature/foo
3️⃣ …work…
4️⃣ git add . && git commit -m "type(scope): msg"
5️⃣ git push -u origin feature/foo
6️⃣ Open PR → dev → squash‑merge
7️⃣ When ready: git checkout dev && git merge --ff-only feature/foo
8️⃣ Release: git checkout -b release/v1.2.0 → PR → main → tag v1.2.0
9️⃣ Hotfix: git checkout -b hotfix/xyz → PR → main → dev
```

---

*Keep this file versioned and update it as your workflow evolves.*
