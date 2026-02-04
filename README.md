# CSE 5324 Assignment 1 - Git Basics

**Student Name:** Thaddeus Guidry  
**Student ID:** 1002296393  
**Date:** 2/7/2026

## Project Description
This repository demonstrates fundamental Git operations including branching, merging, and conflict resolution.

## Repository Structure
- `/src` - Source code files
- `/docs` - Documentation
- `/tests` - Test files

## Git Commands Used in This Assignment

### Repository Setup
- `git clone [url]` - Clone repository from GitHub
- `git config --global user.name` - Set Git username
- `git config --global user.email` - Set Git email

### Basic Operations
- `git status` - Check repository status
- `git add [file]` - Stage files for commit
- `git commit -m "[message]"` - Commit changes with message
- `git push origin [branch]` - Push commits to remote repository
- `git pull origin [branch]` - Pull changes from remote

### Branching
- `git branch` - List branches
- `git checkout -b [branch-name]` - Create and switch to a new branch
- `git checkout [branch-name]` - Switch branches
- `git merge [branch-name]` - Merge a branch into current branch

### Conflict Resolution
- Manually edited conflicted files
- Used `git add` to mark conflicts as resolved
- Committed merge with descriptive message

### Other Commands
- `git log --oneline --graph` - View commit history
- `git diff` - View changes before committing


<<<<<<< HEAD
## Project Features
- Mathematical calculator module with basic operations
- Secure user authentication and login system
- Application logging functionality
>>>>>>> feature/readme-update-b
