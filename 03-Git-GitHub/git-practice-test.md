# Git and GitHub – Practice Test

**Instructions:** 50 questions, 2 marks each, 100 marks total. Choose one answer per question. The answer key is in `git-practice-test-answer-key.md`; try the test before opening it.

## Section 1 – Fundamentals

1. What is Git?  
   A. Operating System · B. Distributed Version Control System · C. Programming Language · D. Cloud Platform

2. What is GitHub?  
   A. Database · B. Cloud-based Git repository hosting platform · C. Linux command · D. Programming language

3. What is the main purpose of Git?  
   A. Track changes in files · B. Create databases · C. Monitor CPU · D. Install software

4. What is a Git repository?  
   A. A project tracked by Git · B. A network port · C. A Linux user · D. A cloud server

5. What is the difference between Git and GitHub?  
   A. They are identical · B. Git tracks versions; GitHub hosts repositories · C. GitHub is an OS · D. Git is only for cloud

6. What is a commit?  
   A. A deleted file · B. A saved snapshot of staged changes · C. A new branch · D. A remote URL

7. What is a branch?  
   A. A separate line of development · B. A Linux directory · C. A password · D. A GitHub account

8. What does HEAD usually point to?  
   A. The current checked-out commit or branch · B. The remote URL · C. The Git password · D. The staging folder

9. What is a remote repository?  
   A. A repository hosted elsewhere, such as GitHub · B. A local text file · C. A Linux process · D. A Git command

10. What is the staging area?  
    A. A place to prepare changes before a commit · B. A GitHub website · C. A branch name · D. A backup server

## Section 2 – Commands and workflow

11. Which command initializes a Git repository?  
    A. `git start` · B. `git init` · C. `git create` · D. `git open`

12. Which command checks current file status?  
    A. `git status` · B. `git check` · C. `git show-status` · D. `git verify`

13. Which command stages all changes under the current directory?  
    A. `git commit .` · B. `git push .` · C. `git add .` · D. `git init .`

14. Which command saves staged changes locally?  
    A. `git push` · B. `git commit -m` · C. `git pull` · D. `git fetch`

15. Which command uploads local commits to GitHub?  
    A. `git add` · B. `git clone` · C. `git push` · D. `git status`

16. Which command downloads and integrates remote changes?  
    A. `git pull` · B. `git init` · C. `git branch` · D. `git log`

17. Which command downloads remote changes without integrating them?  
    A. `git merge` · B. `git fetch` · C. `git commit` · D. `git reset`

18. Which command displays commit history?  
    A. `git history` · B. `git log` · C. `git status` · D. `git branch`

19. Which command displays remote repository URLs?  
    A. `git remote -v` · B. `git url` · C. `git show-remote` · D. `git branch -r`

20. What is the correct basic workflow?  
    A. commit → add → push · B. push → add → commit · C. add → commit → push · D. pull → init → add

## Section 3 – Setup and connection

21. Which command installs Git on Ubuntu?  
    A. `sudo apt install git -y` · B. `sudo git setup` · C. `install github` · D. `git install ubuntu`

22. Which command configures your global Git username?  
    A. `git user set` · B. `git config --global user.name` · C. `git username` · D. `git init --name`

23. Which command configures your global Git email?  
    A. `git config --global user.email` · B. `git email set` · C. `git account add` · D. `git remote email`

24. Which command copies an existing remote repository?  
    A. `git init` · B. `git clone URL` · C. `git add URL` · D. `git copy`

25. Which command adds a remote named origin?  
    A. `git remote add origin URL` · B. `git add origin` · C. `git init origin` · D. `git push origin`

26. If origin exists but its URL is wrong, what should you use?  
    A. `git remote delete origin` · B. `git remote set-url origin URL` · C. `git init origin` · D. `git branch origin`

27. Which command pushes main and sets its upstream?  
    A. `git push -u origin main` · B. `git pull -u main` · C. `git add -u origin` · D. `git init main`

28. What should you check before adding an existing remote?  
    A. `git remote -v` · B. `free -h` · C. `pwd` only · D. `date`

29. Does GitHub accept your normal account password for standard HTTPS Git authentication?  
    A. Yes, always · B. No, use supported authentication such as a token or credential manager · C. Only on Ubuntu · D. Only for main branch

30. What should you do if the remote repository already contains commits?  
    A. Force push immediately · B. Inspect and integrate remote changes carefully · C. Delete the remote · D. Run `git init` again

## Section 4 – Branches and history

31. Which command lists local branches?  
    A. `git branch` · B. `git list` · C. `git status -b` · D. `git log -b`

32. Which command creates and switches to a new branch?  
    A. `git branch -d feature` · B. `git switch -c feature` · C. `git merge feature` · D. `git push feature`

33. Which command switches to main?  
    A. `git switch main` · B. `git main` · C. `git checkout-main` · D. `git push main`

34. What does `git merge` do?  
    A. Deletes a branch · B. Combines changes from another branch · C. Uploads files · D. Creates a repository

35. What is a merge conflict?  
    A. Git cannot automatically combine changes · B. A failed installation · C. A missing GitHub account · D. A network outage only

36. Which command deletes a safely merged local branch?  
    A. `git branch -d feature` · B. `git delete feature` · C. `git remove branch` · D. `git push -d`

37. What is the purpose of `git diff`?  
    A. Compare changes · B. Create commits · C. Upload files · D. Create branches

38. What does `git stash` do?  
    A. Temporarily saves uncommitted changes · B. Deletes all commits · C. Pushes code · D. Creates a remote

39. Which command shows staged changes?  
    A. `git diff --staged` · B. `git log --staged` · C. `git status --remote` · D. `git branch --staged`

40. Which is generally safer for undoing a commit already shared with others?  
    A. `git revert` · B. `git reset --hard` · C. `rm -rf .git` · D. `git init`

## Section 5 – Troubleshooting and DevOps

41. What is the purpose of `.gitignore`?  
    A. Ignore matching untracked files and directories · B. Store Git passwords · C. Create commits · D. Configure branches

42. Which command creates a new commit that reverses an earlier commit?  
    A. `git revert` · B. `git reset --hard` · C. `git delete` · D. `git clean`

43. What can `git reset --hard` do?  
    A. Discard uncommitted changes and move the branch reference · B. Upload changes · C. Create a branch · D. Restore GitHub authentication

44. What does a non-fast-forward push rejection usually mean?  
    A. The remote has commits your local branch does not include · B. Git is not installed · C. The repository is empty · D. Your username is too long

45. What should you generally do after a non-fast-forward rejection?  
    A. Inspect and integrate remote changes, then push · B. Force push immediately · C. Delete the branch · D. Reinstall Ubuntu

46. Which command checks the installed Git version?  
    A. `git --version` · B. `git version-check` · C. `git status --version` · D. `git info`

47. What does `git pull` usually do?  
    A. Fetch and integrate remote changes · B. Only show history · C. Delete local files · D. Create a tag

48. What does `git clone` do?  
    A. Create a local copy of a remote repository · B. Commit files · C. Merge branches · D. Ignore files

49. What should you do if a secret was pushed to GitHub?  
    A. Only delete the file · B. Rotate/revoke the secret and address its exposure in repository history · C. Rename the branch · D. Run `git status`

50. Why is Git useful in DevOps?  
    A. Track scripts and configuration changes, collaborate, and roll back safely · B. Replace Linux · C. Replace monitoring tools · D. Increase internet speed

## Scoring

- 90–100: Excellent
- 75–88: Very good
- 60–74: Revise weak topics
- Below 60: Review the notes and retry
