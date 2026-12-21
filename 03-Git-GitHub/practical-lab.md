# Git and GitHub – Practical Lab

Complete these exercises in your own DevOps learning repository.

## Lab 1 – Inspect your repository

```bash
pwd
git --version
git status
git remote -v
git branch
```

Confirm that you are inside the intended repository before changing files.

## Lab 2 – Create a practice file

```bash
mkdir -p 03-Git-GitHub
nano 03-Git-GitHub/my-git-learning.md
```

Add a few lines explaining Git, GitHub, and the `add → commit → push` workflow. Save the file.

## Lab 3 – Review, stage, and commit

```bash
git status
git diff
git add 03-Git-GitHub/my-git-learning.md
git diff --staged
git commit -m "Add personal Git learning notes"
git log --oneline -5
```

## Lab 4 – Push to GitHub

```bash
git remote -v
git push
```

If this branch has no upstream configured, use the correct remote and branch, for example:

```bash
git push -u origin main
```

## Lab 5 – Practise a feature branch

```bash
git switch -c feature-git-practice
echo "Practising Git branches" >> 03-Git-GitHub/my-git-learning.md
git add 03-Git-GitHub/my-git-learning.md
git commit -m "Practise feature branch workflow"
git push -u origin feature-git-practice
```

When finished, switch back to your main branch and merge only after reviewing the changes:

```bash
git switch main
git merge feature-git-practice
```

## Safety

- Do not run these commands from an unrelated folder.
- Do not create a nested Git repository inside your existing repository.
- Do not commit `.env` files, credentials, tokens, or private keys.
- Do not force-push to a shared branch.
- If Git reports conflicts or rejected pushes, stop and inspect `git status` before proceeding.
