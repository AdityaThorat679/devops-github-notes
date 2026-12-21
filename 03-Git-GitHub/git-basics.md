# Git and GitHub – Complete Notes

## 1. What is Git?

Git is a distributed version control system (DVCS). It tracks changes to files, keeps a history of commits, supports branches, and helps teams collaborate safely.

**Production Support example:** If a server-monitoring script stops working after an update, Git history can help identify what changed and restore an earlier version.

## 2. What is GitHub?

GitHub is an online platform for hosting Git repositories and collaborating on projects. Git is the version-control tool; GitHub is one service that hosts Git repositories.

## 3. Important terminology

| Term | Meaning |
|---|---|
| Repository | Project tracked by Git, including its history |
| Commit | A saved snapshot of staged changes |
| Branch | Separate line of development |
| Clone | Create a local copy of a remote repository |
| Push | Upload local commits to a remote |
| Pull | Fetch and integrate remote changes |
| Fetch | Download remote updates without integrating them |
| Merge | Combine changes from branches |
| Staging area | Place where changes are prepared for a commit |
| HEAD | Usually identifies the currently checked-out commit/branch |
| Remote | A named connection to another repository |
| Working directory | The files currently checked out on your computer |

## 4. Git workflow

1. Edit files in the working directory.
2. Stage selected changes with `git add`.
3. Save them locally with `git commit`.
4. Upload commits with `git push`.

Remember: `git add` → `git commit` → `git push`.

## 5. Install Git on Ubuntu/WSL

```bash
sudo apt update
sudo apt install git -y
git --version
```

## 6. Configure your identity

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --list
```

Use an email associated with your GitHub account if you want commits attributed to that account. Never put passwords, tokens, or private keys in Git configuration or repository files.

## 7. Create a local repository

```bash
mkdir DevOps-Git-Practice
cd DevOps-Git-Practice
git init
echo "# Git practice" > README.md
git status
git add README.md
git commit -m "Initial commit"
git log --oneline
```

## 8. Connect to GitHub

Check whether a remote already exists:

```bash
git remote -v
```

If there is no remote, add one:

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

If `origin` exists but points to the wrong URL:

```bash
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

Check or rename the branch:

```bash
git branch
git branch -M main
```

Push:

```bash
git push -u origin main
```

If the GitHub repository already contains commits, inspect and integrate those changes before pushing. Do not force-push just to bypass a rejection.

## 9. Daily workflow

```bash
git status
git add .
git commit -m "Update server monitoring notes"
git push
```

Use a clear commit message that explains the change.

## 10. Branches

```bash
git branch
git switch -c feature-monitoring
git switch main
git merge feature-monitoring
git branch -d feature-monitoring
```

A common pattern is to keep `main` stable and develop a feature on a separate branch before merging it.

## 11. Pull versus fetch

- `git fetch`: downloads remote updates but does not integrate them into your current branch.
- `git pull`: fetches and integrates remote changes. The integration may use merge or rebase depending on configuration.

```bash
git fetch origin
git pull origin main
```

## 12. Merge conflicts

A conflict occurs when Git cannot automatically combine changes, often because two branches changed the same part of a file.

1. Run `git status` to identify conflicted files.
2. Open each file and review the conflict markers.
3. Edit the file to keep the correct content.
4. Remove conflict markers.
5. Stage the resolved file with `git add`.
6. Complete the merge or rebase as Git instructs.

## 13. Reset versus revert

- `git revert COMMIT_ID` creates a new commit that reverses an earlier commit. This is generally safer for shared history.
- `git reset` moves the current branch reference and can rewrite history.

Examples:

```bash
git revert COMMIT_ID
git reset --soft HEAD~1
git reset --mixed HEAD~1
```

**Caution:** `git reset --hard` can discard uncommitted work. Do not run it unless you understand exactly what will be lost.

## 14. .gitignore

A `.gitignore` file lists patterns for untracked files and directories Git should ignore.

Example:

```text
*.log
*.tmp
.env
password.txt
```

`.gitignore` does not automatically stop tracking a file that is already tracked. Never commit secrets. If a secret is exposed, revoke or rotate it immediately; deleting the file alone does not remove the exposure from history.

## 15. Useful additional commands

```bash
git diff                 # Unstaged differences
git diff --staged        # Staged differences
git stash                # Temporarily save working changes
git stash list           # List stashes
git log --oneline        # Compact commit history
git remote -v            # Show remote URLs
git branch -a            # Show local and remote-tracking branches
```

## 16. Common errors

| Error | What to check |
|---|---|
| `not a git repository` | Confirm you are in the correct folder |
| `remote origin already exists` | Use `git remote -v`; update with `git remote set-url` if needed |
| `nothing to commit` | Check whether files have changed and whether changes are staged |
| `src refspec main does not match any` | Check the branch name and whether a commit exists |
| `non-fast-forward` | Fetch and integrate remote commits before pushing |
| Authentication failed | Check GitHub authentication and credential manager/token setup |

GitHub does not accept an ordinary account password for standard HTTPS Git operations. Use a supported authentication method such as Git Credential Manager or a personal access token.

## 17. DevOps use cases

- Version-control shell scripts and infrastructure configuration.
- Review changes before deploying.
- Maintain separate development and stable branches.
- Roll back a faulty change safely.
- Collaborate through pull requests and code reviews.
- Keep a history of operational automation changes.
