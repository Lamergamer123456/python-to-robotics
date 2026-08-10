# Module 0 — Development Environment

## Git and GitHub

### My Understanding

Git is software that tracks changes to files in a project. It lets me create checkpoints called commits so I can maintain a history of how my project changes.

GitHub is an online service that hosts Git repositories. Git works locally on my computer, while GitHub allows me to store, share, and collaborate on repositories online.

A Git repository is a project/directory whose files and version history are being tracked by Git.

### Core Git Workflow

Ctrl + S → Save changes to the file on my computer

git add . → Stage changes for the next commit

git commit -m "message" → Create a checkpoint from the staged changes and give it a description

git push → Send local commits to the remote repository on GitHub

### Important Concepts

**Commit:** A saved checkpoint of the tracked changes in a repository at a particular point in its history.

**Remote:** Another location where a Git repository exists, such as GitHub.

**Origin:** The conventional nickname for the primary remote repository.

**Push:** Send local commits to a remote repository.

**Fetch:** Retrieve information/changes from a remote repository.

**Branch:** A line of development within a repository.

### Commands Learned

git --version
git init (this is how we make our directory a repo)
git status
git add .
git commit -m "message"
git remote add origin <repository-url>
git remote -v
git branch -M main
git push -u origin main
