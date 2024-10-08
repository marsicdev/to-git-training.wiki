# Practical Assignments for Day 2: GitHub Workflow

---

### 1. Initialize a Local Repository and Connect it to GitHub
**Objective:** Initialize a new Git repository locally and connect it to a remote GitHub repository.  
**Steps:**
1. Create a new folder for your project:
    ```bash
    mkdir my-second-repo
    cd my-second-repo
    ```
2. Initialize a Git repository inside the folder:
    ```bash
    git init
    ```
3. Create a new repository on GitHub by visiting [GitHub](https://github.com) and clicking "New Repository."
4. Name the repository (e.g., `my-second-repo`) and create it without initializing it with a README, `.gitignore`, or license.
5. Link your local repository to the newly created remote repository on GitHub:
    ```bash
    git remote add origin https://github.com/yourusername/my-second-repo.git
    ```
6. Create a `README.md` file to document your project:
    ```bash
    echo "# My Second GitHub Project" > README.md
    ```
7. Add and commit the `README.md` file:
    ```bash
    git add README.md
    git commit -m "Initial commit: added README file"
    ```
8. Push your local commits to the remote GitHub repository:
    ```bash
    git push -u origin main
    ```
9. Verify that the repository and commit are visible on GitHub.

---

### 2. Create a New Branch for a Feature
**Objective:** Create a new branch to work on a feature.  
**Steps:**
1. Create a new branch for a specific feature (e.g., `feature-login`):
    ```bash
    git branch feature-login
    ```
2. Switch to the new branch:
    ```bash
    git checkout feature-login
    ```
3. Verify that you are on the new branch:
    ```bash
    git branch
    ```

---

### 3. Make Changes and Commit on the New Branch
**Objective:** Make changes in the new branch and commit them.  
**Steps:**
1. Modify or add a new file to the repository (e.g., `login.html`):
    ```bash
    echo "<html><body><h1>Login Page</h1></body></html>" > login.html
    ```
2. Stage the changes:
    ```bash
    git add login.html
    ```
3. Commit the changes:
    ```bash
    git commit -m "Added login page"
    ```

---

### 4. Push the New Branch to GitHub
**Objective:** Push your new branch to GitHub to share your work.  
**Steps:**
1. Push the branch to the remote repository on GitHub:
    ```bash
    git push -u origin feature-login
    ```
2. Verify that the new branch is visible on GitHub.

---

### 5. Create a Pull Request for the New Feature
**Objective:** Open a pull request to merge your changes into the `main` branch.  
**Steps:**
1. On GitHub, navigate to your repository.
2. Find the recently pushed branch (`feature-login`).
3. Click "Compare & pull request."
4. Provide a title and description for your pull request.
5. Submit the pull request.

---

### 6. Review the Pull Request
**Objective:** Review the pull request, add comments, and approve the merge.  
**Steps:**
1. View the pull request on GitHub.
2. Check the changes and add comments if necessary.
3. Use the GitHub review system to approve or request changes on the pull request.
4. Discuss feedback with the team (if working in a group).

---

### 7. Simulate a Hotfix Scenario and Merge Conflict
**Objective:** Simulate a hotfix on the `main` branch that conflicts with an ongoing feature branch and resolve the conflict.  
**Steps:**
1. Switch to the `main` branch and make a critical hotfix change:
    ```bash
    git checkout main
    echo "<!-- Hotfix for urgent bug -->" >> index.html
    git commit -am "Hotfix: Fixed urgent bug in index.html"
    ```
2. Push the hotfix to the remote repository:
    ```bash
    git push origin main
    ```
3. Switch back to the `feature-login` branch and make another change to the same section of `index.html`:
    ```bash
    git checkout feature-login
    echo "<!-- Feature: Login page update -->" >> index.html
    git commit -am "Updated login feature in index.html"
    ```
4. Attempt to merge the `feature-login` branch into `main`, which should cause a conflict:
    ```bash
    git checkout main
    git merge feature-login
    ```
5. Resolve the conflict manually in the `index.html` file by reviewing both changes (hotfix and feature), then complete the merge:
    ```bash
    git add index.html
    git commit -m "Resolved conflict between hotfix and login feature"
    ```

---

### 8. Merge the Pull Request
**Objective:** Merge the changes from the `feature-login` branch into `main` after resolving conflicts.  
**Steps:**
1. After the pull request is approved and conflicts are resolved, click the "Merge pull request" button on GitHub.
2. Confirm the merge.
3. Delete the branch after the merge to keep the repository clean (optional).

---

### 9. Sync the Local Repository with the Latest Changes
**Objective:** Ensure your local repository has the latest changes after the merge.  
**Steps:**
1. Switch to the `main` branch locally:
    ```bash
    git checkout main
    ```
2. Pull the latest changes from the remote repository:
    ```bash
    git pull origin main
    ```
3. Verify that the `index.html` file has been updated with both the hotfix and the feature.

---

### 10. Revert a Commit
**Objective:** Revert a specific commit to undo unwanted changes.  
**Steps:**
1. View the commit history to find the hash of the commit you want to revert:
    ```bash
    git log --oneline
    ```
2. Revert a specific commit by using the commit hash:
    ```bash
    git revert <commit-hash>
    ```
3. Push the changes after the revert:
    ```bash
    git push origin main
    ```
4. Verify that the changes were reverted by viewing the file or commit history.

### 11. Explore Git GUI Tools
**Objective:** Explore and use a Git GUI tool to visualize and interact with your Git repository.  
**Steps:**
1. **Install a Git GUI Tool:**
   - Choose a Git GUI tool of your preference. Some popular options include:
     - [GitKraken](https://www.gitkraken.com/)
     - [Sourcetree](https://www.sourcetreeapp.com/)
     - [GitHub Desktop](https://desktop.github.com/)
2. **Clone Your Repository Using the GUI:**
   - Open the Git GUI tool you installed.
   - Clone your repository by entering the GitHub URL or selecting the repository from your GitHub account.
3. **Perform Basic Git Operations Using the GUI:**
   - **Stage and Commit Changes:**
     - Make changes to any file in your repository using a text editor.
     - Use the Git GUI tool to stage and commit the changes.
   - **Create and Switch Branches:**
     - Create a new branch in the GUI tool and switch between branches.
   - **Push and Pull Changes:**
     - Push your changes to the remote repository.
     - Pull the latest changes from GitHub to your local repository.
4. **Visualize Branches and Commits:**
   - Use the Git GUI’s visualization features to see the branches, commits, and merge history.
   - Explore how the tool displays merge conflicts and commit logs.
5. **Merge a Branch Using the GUI:**
   - Create a new branch and make some changes.
   - Merge the branch into `main` using the Git GUI’s merge feature, and push the merge to GitHub.

---

**Optional GUI Tools for Exploration:**
- **Git Extensions**: A powerful, open-source Git client for Windows.
- **Tower**: A premium Git GUI tool for Mac and Windows.
- **SmartGit**: A cross-platform Git client with a focus on performance and advanced features.

---

**Objective Summary:**
- Understand how to use Git GUI tools to interact with your Git repositories.
- Learn how to visualize Git branches, commits, and merges.
- Practice performing Git operations (commit, push, pull, merge) using a GUI interface.

---

