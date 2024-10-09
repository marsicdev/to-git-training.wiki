# Git Practice Exercise: Step-by-Step Guide

## Objective:
This exercise will guide you through the process of working with Git on a project, following tasks in a GitHub Project. You'll learn how to manage branches, make commits, push changes, and create pull requests (PRs) while linking your work to tasks in GitHub Projects.

---

## Step 1: Clone the Repository

### Objective: 
Start by cloning the project repository to your local machine.

### Instructions:
1. Open GitHub and navigate to the project repository.
2. Copy the repository URL.
3. Run the following command in your terminal or Git Bash to clone the repository:

```bash
git clone <repository-url>
```

   Example:

```bash
git clone https://github.com/your-username/MovieFestival.git
```

### Hint:
 - Make sure to clone the repository into a dedicated folder for easy navigation.

---

## Step 2: Create a New Branch

### Objective:
Create a new branch for the task you will work on.

### Instructions:
1. Check out the `main` branch and ensure you have the latest changes:

```bash
git checkout main
git pull origin main
```

2. Create a new branch for your task:

```bash
git checkout -b <branch-name>
```

   Example:

```
git checkout -b feature/genre-class
```

### Hint:
- **Branch Naming Convention**: Use `feature/<task-name>` to name your branches. This makes it clear what each branch is focused on. 
  Example: `feature/implement-movie-class`

---

## Step 3: Link Task to GitHub Projects

### Objective:
Link your work to the corresponding task on the GitHub Project board.

### Instructions:
1. Navigate to the GitHub Project board for the repository.
2. Locate the task that corresponds to your branch (e.g., "Implement `Genre` Class").
3. Drag the task into the "In Progress" column to show that you're working on it.

### Hint:
- Regularly update the task status on GitHub Projects to reflect your progress.

---

## Step 4: Implement the Task

### Objective:
Implement the feature or task assigned to you.

### Instructions:
1. Open the project in your IDE (e.g., Visual Studio).
2. Work on the assigned task (e.g., implement the `Genre` class).
3. Follow the project structure and coding guidelines as described in the project tasks.

### Hint:
- **Focus**: Don't worry about implementing other tasks at this point—focus on the current task assigned to your branch.

---

## Step 5: Commit Your Changes

### Objective:
Stage and commit your changes with a meaningful message.

### Instructions:
1. Add the modified files:

```bash
git add .
```

2. Commit the changes with a descriptive message:

```bash
git commit -m "Implemented Genre class and GetData method"
```

### Hint:
- **Commit Message Format**: Use the following format for clarity:
  - `feat`: For adding a new feature (`feat: implemented Genre class`)
  - `fix`: For fixing a bug (`fix: corrected movie length calculation`)
  - `docs`: For changes related to documentation (`docs: added class comments`)
  
- Keep messages clear and concise, describing **what** you did and **why**.

---

## Step 6: Push the Branch to GitHub

### Objective:
Push your branch to the remote repository.

### Instructions:
1. Push the branch to GitHub:

   `git push origin <branch-name>`

   Example:

   `git push origin feature/genre-class`

### Hint:
- Always double-check which branch you are on before pushing to avoid confusion.

---

## Step 7: Create a Pull Request (PR)

### Objective:
Open a pull request to merge your changes into the `main` branch.

### Instructions:
1. Go to your repository on GitHub.
2. You should see a prompt to create a new pull request (PR) for your branch.
3. Follow the instructions and create the PR, providing a clear description of what has been done.

   Example PR title:
   - "Feature: Implemented Genre Class"
   
   Example PR description:
   - "This PR adds the `Genre` class and implements the `GetData` method to return the first and last letters of the genre name."

### Hint:
- **PR Description**: Make sure your description clearly states what the PR does. This helps reviewers understand your changes and the context of the task.

---

## Step 8: Link PR to GitHub Project Task

### Objective:
Link your pull request to the corresponding GitHub Project task.

### Instructions:
1. Open the GitHub Project board.
2. Find your task and open it.
3. Link the open pull request to the task and move the task to "Review" or "Done" once the PR is approved.

### Hint:
- Keep track of all related PRs and tasks to maintain project organization.

---

## Step 9: Peer Review

### Objective:
Review a colleague’s pull request as part of the collaboration exercise.

### Instructions:
1. Go to the "Pull Requests" section in the repository.
2. Select a pull request assigned to you for review.
3. Leave constructive comments or approve the changes if everything looks good.

### Hint:
- Be helpful and provide meaningful feedback. Use the GitHub review tools to suggest improvements or approve the PR.

---

## Next Steps and Guidance:

- **Branch Naming**: Always use the `feature/<task-name>` convention.
- **Commit Messages**: Write clear, concise commit messages. Include `feat`, `fix`, `docs`, or other prefixes to classify changes.
- **Collaboration**: Practice peer reviews by leaving helpful and constructive comments on others' PRs.
- **GitHub Projects**: Keep your tasks up to date by moving them through the appropriate columns (e.g., "In Progress", "Review", "Done").

---

This guide provides an overview to help you start working with Git on this project. By following these steps, you'll get hands-on practice with Git commands, branch management, and using GitHub Projects to track your progress.
