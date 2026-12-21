# Git and GitHub – Interview Questions and Answers

1. **What is Git?**  
   Git is a distributed version control system used to track file changes and manage project history.

2. **What is GitHub?**  
   GitHub is an online platform for hosting Git repositories and collaborating.

3. **Git versus GitHub?**  
   Git is the version-control tool; GitHub is a hosting and collaboration platform.

4. **What is a repository?**  
   A project tracked by Git, including its history.

5. **What is a commit?**  
   A saved snapshot of staged changes.

6. **What is a branch?**  
   A separate line of development.

7. **What does `git add` do?**  
   It stages changes for the next commit.

8. **What does `git commit` do?**  
   It records staged changes in the local repository.

9. **What does `git push` do?**  
   It uploads local commits to a remote repository.

10. **What does `git pull` do?**  
    It fetches and integrates remote changes.

11. **Clone versus pull?**  
    Clone creates a local copy of a remote repository; pull updates an existing local repository.

12. **What is a merge conflict?**  
    A situation where Git cannot automatically combine changes.

13. **What is `.gitignore`?**  
    A file containing patterns for untracked files and directories Git should ignore.

14. **What is HEAD?**  
    It usually identifies the currently checked-out commit or branch.

15. **Reset versus revert?**  
    Reset moves a branch reference and may rewrite history; revert creates a new commit that reverses an earlier commit.

16. **Fetch versus pull?**  
    Fetch downloads remote updates without integrating; pull downloads and integrates.

17. **What is a remote?**  
    A named connection to another repository.

18. **How do you view commit history?**  
    `git log --oneline`

19. **How do you check repository status?**  
    `git status`

20. **How do you create a branch?**  
    `git switch -c feature-name`

21. **What is a non-fast-forward rejection?**  
    The remote branch has history that the local branch does not contain. Fetch and integrate the remote changes before pushing.

22. **Why is Git useful in DevOps?**  
    It versions scripts and configuration, supports collaboration and reviews, and helps track and safely reverse changes.
