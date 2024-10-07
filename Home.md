# Practical Assignments for Day 1: Introduction to Git

---

### 1. Install Git
**Objective:** Install Git on the participant’s local machine.  
**Steps:**
1. Visit the [Git official website](https://git-scm.com/).
2. Download and install the latest version of Git for your operating system (Windows, macOS, or Linux).
3. Verify the installation by running the following command in your terminal or command prompt:
    ```bash
    git --version
    ```

---

### 2. Configure Git
**Objective:** Set up Git with your username and email, which will be associated with all commits.  
**Steps:**
1. Set your global username:
    ```bash
    git config --global user.name "Your Name"
    ```
2. Set your global email:
    ```bash
    git config --global user.email "your.email@example.com"
    ```
3. Verify the configuration:
    ```bash
    git config --list
    ```
4. You should see the username and email you just set.

---

### 3. Create Your First Repository
**Objective:** Create a new local Git repository.  
**Steps:**
1. Create a new folder for your project:
    ```bash
    mkdir my-first-repo
    cd my-first-repo
    ```
2. Initialize a new Git repository in that folder:
    ```bash
    git init
    ```
3. Verify that a Git repository has been created by checking the folder for a hidden `.git` directory.

---

### 4. Create Your First File and Make a Commit
**Objective:** Add a file to the repository, stage it, and commit the changes.  
**Steps:**
1. Create a new file (e.g., `README.md`):
    ```bash
    echo "# My First Git Repository" > README.md
    ```
2. Check the status of your repository:
    ```bash
    git status
    ```
3. Stage the file for commit:
    ```bash
    git add README.md
    ```
4. Make your first commit:
    ```bash
    git commit -m "Initial commit: added README file"
    ```

---

### 5. Push Your Local Repository to GitHub
**Objective:** Push your local Git repository to GitHub.  
**Steps:**
1. Log into your GitHub account and create a new repository (e.g., `my-first-repo`).
2. Link your local repository to the GitHub repository:
    ```bash
    git remote add origin https://github.com/yourusername/my-first-repo.git
    ```
3. Push your changes to GitHub:
    ```bash
    git push -u origin main
    ```
4. Verify that the repository and commits are visible on GitHub.

---

### 6. Make Multiple Commits
**Objective:** Modify the repository and create additional commits.  
**Steps:**
1. Modify the `README.md` file by adding another line:
    ```bash
    echo "This is my first Git project." >> README.md
    ```
2. Check the status to see the modified file:
    ```bash
    git status
    ```
3. Stage and commit the changes:
    ```bash
    git add README.md
    git commit -m "Updated README with project description"
    ```
4. Create another file (e.g., `index.html`) and make another commit:
    ```bash
    echo "<html><body><h1>Welcome to Git!</h1></body></html>" > index.html
    git add index.html
    git commit -m "Added index.html with basic content"
    ```

---

### 7. Create a Branch
**Objective:** Create a new branch and switch to it.  
**Steps:**
1. Create a new branch (e.g., `feature-branch`):
    ```bash
    git branch feature-branch
    ```
2. Switch to the new branch:
    ```bash
    git checkout feature-branch
    ```

---

### 8. Make Changes in the Branch and Push to GitHub
**Objective:** Make changes on the new branch and push them to GitHub.  
**Steps:**
1. Modify the `index.html` file by adding more content:
    ```bash
    echo "<p>This is a new feature added in the branch.</p>" >> index.html
    ```
2. Stage and commit the changes:
    ```bash
    git add index.html
    git commit -m "Added new feature to index.html"
    ```
3. Push the branch to GitHub:
    ```bash
    git push -u origin feature-branch
    ```

---

### 9. Create a Pull Request (PR)
**Objective:** Create a pull request to merge the feature branch into the `main` branch.  
**Steps:**
1. On GitHub, navigate to your repository.
2. Click the "Compare & pull request" button next to the `feature-branch`.
3. Provide a title and description for your PR.
4. Submit the pull request for review.

---

### 10. Merge the Pull Request
**Objective:** Merge the changes from `feature-branch` into `main`.  
**Steps:**
1. After submitting the pull request, click the "Merge pull request" button.
2. Confirm the merge.
3. Delete the `feature-branch` after the merge (optional).

---

### 11. View the Commit History
**Objective:** View the commit history to see all changes and merges.  
**Steps:**
1. Use the following command to view the commit history:
    ```bash
    git log --oneline
    ```
2. Review the commits and confirm that the merge is listed.

---

### 12. (Optional) Resolve a Merge Conflict
**Objective:** Simulate a merge conflict and resolve it.  
**Steps:**
1. On the `main` branch, make a conflicting change in `index.html`:
    ```bash
    echo "<p>Conflicting change in main branch</p>" >> index.html
    git commit -am "Made conflicting change in main"
    ```
2. Switch back to `feature-branch` and make another conflicting change:
    ```bash
    git checkout feature-branch
    echo "<p>Conflicting change in feature-branch</p>" >> index.html
    git commit -am "Made conflicting change in feature-branch"
    ```
3. Merge `feature-branch` into `main`, triggering a conflict:
    ```bash
    git checkout main
    git merge feature-branch
    ```
4. Resolve the conflict manually in the `index.html` file, then complete the merge:
    ```bash
    git add index.html
    git commit -m "Resolved merge conflict"
    ```