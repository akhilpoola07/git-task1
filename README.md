# Git Task 1 - Version Control and Merge Conflict Resolution

## Project Overview

This repository demonstrates the complete Git workflow required for Task 1 of the internship assignment. The task focuses on setting up a Git repository, creating and working with branches, intentionally producing a merge conflict, resolving that conflict manually, and documenting the full process with clear commit history and screenshots.

## Task Objective

The main objective of this task is to understand and demonstrate practical version control using Git and GitHub.

The workflow includes:

- Creating a local project folder
- Initializing a Git repository
- Creating an `index.html` file
- Making commits on the main branch
- Creating and switching to feature branches
- Making changes in separate branches
- Merging branches into `main`
- Creating a merge conflict by editing the same line in different branches
- Resolving the conflict manually
- Pushing the final project to GitHub
- Documenting the process with screenshots

## Repository Details

Repository name: `git-task1`

GitHub repository: [https://github.com/akhilpoola07/git-task1](https://github.com/akhilpoola07/git-task1)

Main file: `index.html`

Documentation file: `README.md`

## Technologies Used

- Git
- GitHub
- Visual Studio Code
- Terminal
- HTML

## Final Project Structure

```text
git-task1/
|-- README.md
|-- index.html
`-- screenshots/
    |-- 01-project-folder-created.png
    |-- 02-github-repository-created.png
    |-- 03-main-branch-pushed.png
    |-- 04-feature-branch-created.png
    |-- 05-feature-branch-commit.png
    |-- 06-branch-merge-history.png
    |-- 07-merge-conflict-terminal.png
    |-- 08-conflict-in-vscode.png
    |-- 09-conflict-resolved-vscode.png
    |-- 10-resolved-merge-log.png
    `-- 11-final-github-repository.png
```

## Step-by-Step Workflow

### 1. Project Folder Created

A new project folder named `git-task1` was created inside the `CODTECH` directory.

```bash
cd Desktop
cd CODTECH
mkdir git-task1
cd git-task1
```

![Project folder created](screenshots/01-project-folder-created.png)

### 2. Git Repository Initialized

Git was initialized inside the project folder to start tracking the project files.

```bash
git init
git status
```

After initialization, Git showed that the repository had no commits yet.

### 3. Initial HTML File Created

An `index.html` file was created and added to the repository. The first version contained a basic heading from the main branch.

```html
<h1>Hello from Main Branch</h1>
```

### 4. Initial Commit Created

The first project file was staged and committed.

```bash
git add .
git commit -m "Initial commit"
git log --oneline
```

This created the first commit in the repository history.

### 5. GitHub Repository Created

A new GitHub repository named `git-task1` was created under the GitHub account `akhilpoola07`.

![GitHub repository created](screenshots/02-github-repository-created.png)

### 6. Local Repository Connected to GitHub

The local repository was connected to GitHub using the remote URL.

```bash
git remote add origin https://github.com/akhilpoola07/git-task1.git
git branch -M main
git push -u origin main
```

The branch was renamed to `main`, and the first version of the project was pushed to GitHub.

![Main branch pushed](screenshots/03-main-branch-pushed.png)

### 7. Feature Branch Created

A new branch named `feature-branch` was created to demonstrate branch-based development.

```bash
git checkout -b feature-branch
git branch
```

![Feature branch created](screenshots/04-feature-branch-created.png)

### 8. Feature Branch Updated

The `index.html` file was modified inside the feature branch, then committed.

```bash
git add .
git commit -m "Updated in feature branch"
git log --oneline
```

![Feature branch commit](screenshots/05-feature-branch-commit.png)

### 9. Branches Merged

The project also demonstrates branch merging. The Git log graph shows separate branch commits and merge commits, making the repository history clear.

```bash
git log --oneline --graph
```

![Branch merge history](screenshots/06-branch-merge-history.png)

### 10. Merge Conflict Created

To create a real merge conflict, the same line in `index.html` was modified differently in two branches:

- The `main` branch changed the heading to a main-branch version.
- The `conflict-branch` changed the same heading line to a conflict-branch version.

When `conflict-branch` was merged into `main`, Git detected a content conflict in `index.html`.

```bash
git merge conflict-branch
```

Git displayed the following conflict message:

```text
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

![Merge conflict in terminal](screenshots/07-merge-conflict-terminal.png)

### 11. Conflict Viewed in VS Code

Visual Studio Code displayed the conflict markers in `index.html`.

The conflict showed two different versions of the same line:

```html
<<<<<<< HEAD
<h1>Main Branch Different Change</h1>
=======
<h1>conflict branch change</h1>
>>>>>>> conflict-branch
```

![Conflict in VS Code](screenshots/08-conflict-in-vscode.png)

### 12. Merge Conflict Resolved

The conflict was resolved manually by combining both branch changes into one final line.

Final resolved code:

```html
<h1>Main +conflict branch resolved</h1>
```

![Conflict resolved in VS Code](screenshots/09-conflict-resolved-vscode.png)

### 13. Resolution Committed

After resolving the conflict, the file was staged and committed.

```bash
git add .
git commit -m "Resolved merge conflict"
git log --oneline --graph
```

The Git log shows the final merge conflict resolution commit at the top of the history.

![Resolved merge log](screenshots/10-resolved-merge-log.png)

### 14. Final Repository on GitHub

The final project was pushed to GitHub. The repository contains the completed `index.html` file and documentation.

![Final GitHub repository](screenshots/11-final-github-repository.png)

## Important Git Commands Used

```bash
git init
git status
git add .
git commit -m "Initial commit"
git log --oneline
git remote add origin https://github.com/akhilpoola07/git-task1.git
git branch -M main
git push -u origin main
git checkout -b feature-branch
git branch
git checkout main
git merge feature-branch
git checkout -b conflict-branch
git merge conflict-branch
git log --oneline --graph
```

## Conflict Resolution Summary

The merge conflict occurred in `index.html` because both `main` and `conflict-branch` modified the same heading line. Git could not automatically decide which version to keep, so it inserted conflict markers into the file.

The conflict was resolved manually by editing the file, removing the conflict markers, and keeping a combined final heading:

```html
<h1>Main +conflict branch resolved</h1>
```

After resolving the conflict, the file was staged and committed with the message:

```bash
git commit -m "Resolved merge conflict"
```

## Final Output

The final `index.html` file contains the resolved heading:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Git Task 1</title>
</head>
<body>
  <h1>Main +conflict branch resolved</h1>
</body>
</html>
```

## Learning Outcomes

Through this task, I learned how to:

- Initialize and manage a Git repository
- Track file changes using commits
- Create and switch between Git branches
- Merge branches into the main branch
- Understand how merge conflicts happen
- Resolve merge conflicts manually
- Maintain a readable commit history
- Push a local Git project to GitHub
- Document a project professionally using Markdown

## Conclusion

This task successfully demonstrates a complete Git and GitHub workflow. The repository includes branch creation, commit history, merge operations, a manually resolved merge conflict, and screenshot-based documentation of the full process.
