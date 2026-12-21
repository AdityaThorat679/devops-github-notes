# Git Command Cheat Sheet

| Command | Purpose |
|---|---|
| `git --version` | Show installed Git version |
| `git config --list` | Show Git configuration |
| `git init` | Initialize a repository |
| `git clone URL` | Clone a remote repository |
| `git status` | Show working-tree status |
| `git add FILE` | Stage one file |
| `git add .` | Stage changes under current directory |
| `git commit -m "message"` | Commit staged changes |
| `git log` | Show commit history |
| `git log --oneline` | Compact commit history |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git remote -v` | Show remote URLs |
| `git remote add origin URL` | Add a remote |
| `git remote set-url origin URL` | Change a remote URL |
| `git push` | Upload commits |
| `git pull` | Fetch and integrate remote changes |
| `git fetch` | Download remote updates |
| `git branch` | List local branches |
| `git switch BRANCH` | Switch branches |
| `git switch -c BRANCH` | Create and switch to a branch |
| `git merge BRANCH` | Merge a branch into current branch |
| `git branch -d BRANCH` | Delete a safely merged local branch |
| `git revert COMMIT` | Reverse a commit with a new commit |
| `git stash` | Temporarily save working changes |

## Daily workflow

```bash
git status
git add .
git commit -m "Meaningful description"
git push
```

## First-time setup

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## Safety reminders

- Check `git status` before committing.
- Review changes with `git diff`.
- Never commit credentials or private keys.
- Avoid `git push --force` on shared branches.
- Understand `git reset --hard` before using it.
