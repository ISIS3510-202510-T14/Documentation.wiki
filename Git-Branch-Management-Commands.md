# Git Branch Management Commands
0. **Stash**  
You can stash just your unstaged changes (leaving any staged ones alone) with:

```bash
git stash push --keep-index
```

If you also want to include untracked files in that stash, add `-u`:

```bash
git stash push --keep-index -u
```

That’ll stash everything that isn’t currently in the index (i.e. all your unstaged changes, plus untracked if you used `-u`).


1. **Update Local Remote References**  
   Fetch the latest changes from the remote repository:  
   ```bash
   git fetch origin
   ```

2. **Create a New Branch from *develop* Without Tracking**  
   Create a branch based on *develop* without setting up tracking (useful if you want full manual control):  
   ```bash
   git checkout -b <new-branch-name> --no-track origin/develop
   ```

3. **Create a New Branch from *develop* With Tracking**  
   Automatically set up tracking so that your new branch is linked to the remote *develop* branch:  
   ```bash
   git checkout -b <new-branch-name> --track origin/develop
   ```  
   *Alternatively, for a branch that tracks the remote *main*:*
   ```bash
   git checkout -b <new-branch-name> --track origin/main
   ```

4. **Push the New Branch to Remote**  
   Publish your branch so others can see it:  
   ```bash
   git push origin <new-branch-name>
   ```

5. **Keep Your Branch Up-to-Date**  
   As you work, update your feature branch with changes from *develop* (or your chosen base branch):  
   - **Merge Approach:**
     ```bash
     git checkout <new-branch-name>
     git pull origin develop
     ```
   - **Rebase Approach (Optional):**
     ```bash
     git checkout <new-branch-name>
     git rebase develop
     ```

6. **Switch to the Base Branch After Finishing Your Work**  
   Before merging your changes, switch back to your base branch (e.g., *develop* or *main*):  
   ```bash
   git checkout develop
   ```  
   or  
   ```bash
   git checkout main
   ```

7. **Merge Your Feature Branch**  
   Merge your completed feature branch into the base branch:  
   ```bash
   git merge <new-branch-name>
   ```  
   *Note: Many teams prefer using Pull Requests (PRs) on GitHub to manage merges and code reviews.*

8. **Push the Updated Base Branch**  
   Update the remote repository with the merged changes:  
   ```bash
   git push origin develop
   ```  
   *(Replace *develop* with *main* if merging into main.)*

9. **Delete the Remote Feature Branch**  
   Once the merge is confirmed, delete the remote feature branch to clean up:  
   ```bash
   git push origin --delete <new-branch-name>
   ```

10. **Delete the Local Feature Branch**  
    Clean up your local repository by removing the feature branch:  
    ```bash
    git branch -d <new-branch-name>
    ```

11. **Additional Useful Commands**  
    - **List All Branches:**  
      ```bash
      git branch -a
      ```  
    - **View Only Remote Branches:**  
      ```bash
      git branch -r
      ```  
    - **Switch to a Different Branch:**  
      ```bash
      git checkout <branch-name>
      ```

---