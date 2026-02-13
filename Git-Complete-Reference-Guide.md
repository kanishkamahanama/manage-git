# Git Complete Reference Guide
**Your Comprehensive Git Learning Resource**

*By Kanishka Mahanama - DevOps Bootcamp January 2026*

---

## Table of Contents

1. [Introduction to Git](#introduction-to-git)
2. [Git Installation and Setup](#git-installation-and-setup)
3. [Git Basics](#git-basics)
4. [Working with Repositories](#working-with-repositories)
5. [Branching and Merging](#branching-and-merging)
6. [Remote Repositories](#remote-repositories)
7. [Advanced Git Concepts](#advanced-git-concepts)
8. [Git Workflows](#git-workflows)
9. [Sparse Checkout](#sparse-checkout)
10. [Git Best Practices](#git-best-practices)
11. [Troubleshooting Common Issues](#troubleshooting-common-issues)
12. [Git Command Reference](#git-command-reference)
13. [Real-World Scenarios](#real-world-scenarios)

---

## Introduction to Git

### What is Git?

Git is a distributed version control system that helps you track changes in your code over time. It allows multiple developers to work on the same project simultaneously without conflicts.

### Why Use Git?

- ✅ **Version Control**: Track every change made to your code
- ✅ **Collaboration**: Multiple people can work on the same project
- ✅ **Backup**: Your code is safely stored in multiple locations
- ✅ **Branching**: Experiment without affecting the main codebase
- ✅ **History**: See who changed what and when
- ✅ **Rollback**: Easily revert to previous versions

### Git vs GitHub

| Git | GitHub |
|-----|--------|
| Version control software | Cloud hosting service for Git repositories |
| Installed on your computer | Website (github.com) |
| Works offline | Requires internet connection |
| Command-line tool | Web interface + Git integration |
| Free and open source | Free tier + paid plans |

**Analogy**: Git is like Microsoft Word (the software), GitHub is like OneDrive (the cloud storage).

---

## Git Installation and Setup

### Installing Git

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install git -y
```

**Linux (Amazon Linux/RHEL/CentOS):**
```bash
sudo yum install git -y
# or
sudo dnf install git -y
```

**macOS:**
```bash
# Using Homebrew
brew install git

# Or download from git-scm.com
```

**Windows:**
- Download from [git-scm.com](https://git-scm.com)
- Run the installer
- Use Git Bash for commands

### Verify Installation

```bash
git --version
# Output: git version 2.x.x
```

### Initial Configuration

**Set your identity** (required):
```bash
# Set your name
git config --global user.name "Kanishka Mahanama"

# Set your email
git config --global user.email "your-email@example.com"
```

**Set default branch name**:
```bash
git config --global init.defaultBranch main
```

**Set default editor**:
```bash
# Use nano (easier for beginners)
git config --global core.editor "nano"

# Or use vim
git config --global core.editor "vim"

# Or use VS Code
git config --global core.editor "code --wait"
```

**Enable colored output**:
```bash
git config --global color.ui auto
```

**View your configuration**:
```bash
# View all settings
git config --list

# View specific setting
git config user.name
git config user.email
```

**Configuration levels**:
```bash
# System-wide (all users)
git config --system

# User-wide (your account)
git config --global

# Repository-specific
git config --local
```

---

## Git Basics

### Understanding Git's Three States

Git has three main states that your files can be in:

1. **Modified**: You've changed the file but haven't committed it
2. **Staged**: You've marked a modified file to go into your next commit
3. **Committed**: The data is safely stored in your local database

```
Working Directory  →  Staging Area  →  Git Repository
   (Modified)         (Staged)         (Committed)
```

### The Basic Git Workflow

```bash
# 1. Make changes to files
echo "Hello World" > file.txt

# 2. Stage the changes
git add file.txt

# 3. Commit the changes
git commit -m "Add hello world file"

# 4. Push to remote (if using GitHub)
git push origin main
```

### Creating Your First Repository

**Initialize a new repository**:
```bash
# Create a directory
mkdir my-project
cd my-project

# Initialize Git
git init

# Output: Initialized empty Git repository in /path/to/my-project/.git/
```

**What just happened?**
- Git created a hidden `.git` folder
- This folder contains all Git's tracking information
- Your directory is now a Git repository!

### Checking Repository Status

```bash
git status
```

**Example output**:
```
On branch main
No commits yet
nothing to commit (create/copy files and use "git add" to track)
```

### Adding Files

**Add a single file**:
```bash
git add filename.txt
```

**Add multiple specific files**:
```bash
git add file1.txt file2.txt file3.txt
```

**Add all files in current directory**:
```bash
git add .
```

**Add all files in repository**:
```bash
git add -A
# or
git add --all
```

**Add files by pattern**:
```bash
# Add all Python files
git add *.py

# Add all files in a directory
git add src/

# Add all .txt files in current directory
git add *.txt
```

**Interactive adding**:
```bash
git add -i
# or
git add --interactive
```

### Committing Changes

**Basic commit**:
```bash
git commit -m "Your commit message here"
```

**Commit with detailed message**:
```bash
git commit -m "Short summary" -m "Detailed description of what changed and why"
```

**Open editor for commit message**:
```bash
git commit
# This opens your configured editor
```

**Add and commit in one step** (only for tracked files):
```bash
git add .
git commit -m "Update all files"

# Shortcut:
git commit -am "Update all files"
# Note: -a only works for files Git is already tracking
```

### Good Commit Messages

**Format**:
```
<type>: <short summary>

<detailed description (optional)>

<footer (optional)>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting, missing semicolons, etc
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples**:
```bash
# Good commit messages
git commit -m "feat: Add user authentication system"
git commit -m "fix: Resolve database connection timeout"
git commit -m "docs: Update installation instructions"
git commit -m "refactor: Simplify error handling logic"

# Bad commit messages (avoid these)
git commit -m "update"
git commit -m "fix bug"
git commit -m "changes"
git commit -m "asdf"
```

### Viewing Commit History

**Basic log**:
```bash
git log
```

**Compact one-line view**:
```bash
git log --oneline
```

**Last N commits**:
```bash
git log -5        # Last 5 commits
git log -n 3      # Last 3 commits
```

**With visual graph**:
```bash
git log --oneline --graph --all
```

**With file changes**:
```bash
git log --stat
```

**With actual changes (diff)**:
```bash
git log -p
```

**Filter by author**:
```bash
git log --author="Kanishka"
```

**Filter by date**:
```bash
git log --since="2 weeks ago"
git log --after="2024-01-01"
git log --before="2024-12-31"
```

**Filter by commit message**:
```bash
git log --grep="bug fix"
```

**Pretty format**:
```bash
git log --pretty=format:"%h - %an, %ar : %s"
# %h = short hash
# %an = author name
# %ar = author date, relative
# %s = subject
```

### Viewing Changes

**See unstaged changes**:
```bash
git diff
```

**See staged changes**:
```bash
git diff --staged
# or
git diff --cached
```

**See changes in a specific file**:
```bash
git diff filename.txt
```

**Compare two commits**:
```bash
git diff commit1 commit2
```

**Compare branches**:
```bash
git diff main feature-branch
```

### Undoing Changes

**Unstage a file** (keep changes):
```bash
git restore --staged filename.txt
# or (older Git versions)
git reset HEAD filename.txt
```

**Discard changes in working directory**:
```bash
git restore filename.txt
# or (older Git versions)
git checkout -- filename.txt
```

**Unstage all files**:
```bash
git reset
# or
git reset HEAD
```

**Amend the last commit** (change message or add files):
```bash
# Change last commit message
git commit --amend -m "New commit message"

# Add forgotten files to last commit
git add forgotten-file.txt
git commit --amend --no-edit
```

**Revert a commit** (creates new commit):
```bash
git revert commit-hash
```

**Reset to previous commit** (dangerous!):
```bash
# Soft reset - keeps changes staged
git reset --soft HEAD~1

# Mixed reset - keeps changes unstaged (default)
git reset --mixed HEAD~1
git reset HEAD~1

# Hard reset - deletes all changes (DANGEROUS!)
git reset --hard HEAD~1
```

### .gitignore File

Create a `.gitignore` file to tell Git which files to ignore:

```bash
# Create .gitignore
cat > .gitignore << 'EOF'
# Python
__pycache__/
*.pyc
*.pyo
.venv/
venv/
ENV/

# Node.js
node_modules/
npm-debug.log

# Credentials
.env
*.pem
*.key
credentials.json

# OS files
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.swp

# Logs
*.log
logs/
EOF
```

**Common patterns**:
```bash
# Ignore all .log files
*.log

# Ignore everything in build directory
build/

# Ignore all files in any directory named temp
**/temp/

# Ignore file.txt in root, but not in subdirectories
/file.txt

# Ignore all .txt files except important.txt
*.txt
!important.txt
```

**Check if file is ignored**:
```bash
git check-ignore -v filename.txt
```

---

## Working with Repositories

### Cloning a Repository

**Clone a repository**:
```bash
git clone https://github.com/username/repository.git
```

**Clone to specific directory**:
```bash
git clone https://github.com/username/repository.git my-directory
```

**Clone specific branch**:
```bash
git clone --branch branch-name https://github.com/username/repository.git
# or
git clone -b branch-name https://github.com/username/repository.git
```

**Shallow clone** (faster, less history):
```bash
git clone --depth 1 https://github.com/username/repository.git
```

### Connecting Local Repository to Remote

**Add remote**:
```bash
git remote add origin https://github.com/username/repository.git
```

**View remotes**:
```bash
git remote -v
```

**Change remote URL**:
```bash
git remote set-url origin https://github.com/username/new-repository.git
```

**Remove remote**:
```bash
git remote remove origin
```

**Rename remote**:
```bash
git remote rename origin upstream
```

### Pushing Changes

**Push to remote**:
```bash
git push origin main
```

**Push and set upstream** (first time):
```bash
git push -u origin main
# Now you can just use: git push
```

**Push all branches**:
```bash
git push --all origin
```

**Push tags**:
```bash
git push --tags
```

**Force push** (DANGEROUS - overwrites remote):
```bash
git push --force origin main
# Better: use --force-with-lease
git push --force-with-lease origin main
```

### Pulling Changes

**Pull changes from remote**:
```bash
git pull origin main
```

**Pull with rebase** (cleaner history):
```bash
git pull --rebase origin main
```

**Fetch without merging**:
```bash
git fetch origin
```

**Fetch all remotes**:
```bash
git fetch --all
```

---

## Branching and Merging

### Understanding Branches

Branches allow you to work on different versions of your code simultaneously.

```
main:     A---B---C---D
               \
feature:        E---F
```

### Creating Branches

**Create new branch**:
```bash
git branch feature-branch
```

**Create and switch to branch**:
```bash
git checkout -b feature-branch
# or (newer syntax)
git switch -c feature-branch
```

**List all branches**:
```bash
# Local branches
git branch

# Remote branches
git branch -r

# All branches
git branch -a

# Branches with last commit
git branch -v
```

### Switching Branches

**Switch to existing branch**:
```bash
git checkout branch-name
# or (newer syntax)
git switch branch-name
```

**Switch to previous branch**:
```bash
git checkout -
# or
git switch -
```

### Branch Naming Conventions

```bash
# Feature branches
git checkout -b feature/user-authentication
git checkout -b feature/add-payment-gateway

# Bug fix branches
git checkout -b bugfix/fix-login-error
git checkout -b fix/database-connection

# Hotfix branches (urgent production fixes)
git checkout -b hotfix/security-patch
git checkout -b hotfix/critical-bug

# Release branches
git checkout -b release/v1.2.0

# Experimental branches
git checkout -b experiment/new-architecture
git checkout -b test/performance-optimization

# Personal/development branches
git checkout -b dev/kanishka/new-feature
```

### Merging Branches

**Merge branch into current branch**:
```bash
# Switch to target branch (e.g., main)
git checkout main

# Merge feature branch into main
git merge feature-branch
```

**Fast-forward merge** (linear history):
```
Before:
main:     A---B---C
               \
feature:        D---E

After:
main:     A---B---C---D---E
```

**Three-way merge** (creates merge commit):
```
Before:
main:     A---B---C---F
               \
feature:        D---E

After:
main:     A---B---C---F---G (merge commit)
               \         /
feature:        D---E---
```

**Merge with no fast-forward** (always create merge commit):
```bash
git merge --no-ff feature-branch
```

**Squash merge** (combine all commits into one):
```bash
git merge --squash feature-branch
git commit -m "Add feature X (squashed)"
```

### Resolving Merge Conflicts

When Git can't automatically merge:

1. **Git shows conflict**:
```bash
git merge feature-branch
# CONFLICT (content): Merge conflict in file.txt
# Automatic merge failed; fix conflicts and then commit the result.
```

2. **Open conflicted file**:
```python
<<<<<<< HEAD
print("Version from main branch")
=======
print("Version from feature branch")
>>>>>>> feature-branch
```

3. **Resolve conflict** (edit the file):
```python
# Choose one version or combine them
print("Final version after resolving conflict")
```

4. **Mark as resolved and commit**:
```bash
git add file.txt
git commit -m "Resolve merge conflict in file.txt"
```

**Abort merge**:
```bash
git merge --abort
```

**Tools to help with conflicts**:
```bash
# Use merge tool
git mergetool

# See conflicts
git diff --name-only --diff-filter=U
```

### Rebasing

**Rebase current branch onto another**:
```bash
git checkout feature-branch
git rebase main
```

**What rebase does**:
```
Before:
main:     A---B---C---D
               \
feature:        E---F

After:
main:     A---B---C---D
                     \
feature:              E'---F'
```

**Interactive rebase** (edit commits):
```bash
git rebase -i HEAD~3
```

Options in interactive rebase:
- `pick` = use commit
- `reword` = use commit, but edit message
- `edit` = use commit, but stop for amending
- `squash` = combine with previous commit
- `drop` = remove commit

**Continue rebase after resolving conflicts**:
```bash
git rebase --continue
```

**Abort rebase**:
```bash
git rebase --abort
```

### Deleting Branches

**Delete local branch** (safe):
```bash
git branch -d branch-name
```

**Force delete local branch**:
```bash
git branch -D branch-name
```

**Delete remote branch**:
```bash
git push origin --delete branch-name
```

**Prune deleted remote branches**:
```bash
git remote prune origin
# or
git fetch --prune
```

### Cherry-picking

Apply specific commits from one branch to another:

```bash
# Get commit hash from source branch
git log --oneline

# Switch to target branch
git checkout main

# Cherry-pick the commit
git cherry-pick commit-hash
```

**Cherry-pick multiple commits**:
```bash
git cherry-pick commit1 commit2 commit3
```

**Cherry-pick range of commits**:
```bash
git cherry-pick commit1^..commit5
```

---

## Remote Repositories

### GitHub Authentication

**Personal Access Token (PAT)**:

1. Go to GitHub → Settings → Developer settings → Personal access tokens
2. Generate new token (classic)
3. Select scopes (at minimum: `repo`)
4. Copy the token
5. Use it as password when Git prompts

**Using PAT in URL**:
```bash
git clone https://YOUR_TOKEN@github.com/username/repo.git
```

**Cache credentials**:
```bash
# Cache for 1 hour
git config --global credential.helper 'cache --timeout=3600'

# Store permanently (less secure)
git config --global credential.helper store
```

### SSH Authentication (Recommended)

**Generate SSH key**:
```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

**Add to SSH agent**:
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**Copy public key**:
```bash
cat ~/.ssh/id_ed25519.pub
```

**Add to GitHub**:
1. GitHub → Settings → SSH and GPG keys
2. New SSH key
3. Paste your public key

**Clone with SSH**:
```bash
git clone git@github.com:username/repository.git
```

**Switch from HTTPS to SSH**:
```bash
git remote set-url origin git@github.com:username/repository.git
```

### Working with Forks

**Fork workflow**:
```bash
# 1. Fork repository on GitHub (click Fork button)

# 2. Clone your fork
git clone https://github.com/your-username/forked-repo.git

# 3. Add upstream remote
git remote add upstream https://github.com/original-owner/original-repo.git

# 4. Fetch upstream changes
git fetch upstream

# 5. Merge upstream into your fork
git checkout main
git merge upstream/main

# 6. Push to your fork
git push origin main
```

### Pull Requests

**Creating a Pull Request**:

1. Push your branch to GitHub:
```bash
git push origin feature-branch
```

2. Go to GitHub repository
3. Click "Pull requests" → "New pull request"
4. Select base branch (e.g., `main`) and compare branch (e.g., `feature-branch`)
5. Add title and description
6. Click "Create pull request"

**Updating a Pull Request**:
```bash
# Make more changes
git add .
git commit -m "Address review comments"
git push origin feature-branch
# PR automatically updates
```

---

## Advanced Git Concepts

### Stashing

Save work in progress without committing:

**Stash changes**:
```bash
git stash
# or with message
git stash save "Work in progress on feature X"
```

**List stashes**:
```bash
git stash list
```

**Apply stash** (keeps stash):
```bash
git stash apply
# or specific stash
git stash apply stash@{0}
```

**Pop stash** (applies and removes):
```bash
git stash pop
```

**Stash including untracked files**:
```bash
git stash -u
# or
git stash --include-untracked
```

**Delete stash**:
```bash
git stash drop stash@{0}
```

**Clear all stashes**:
```bash
git stash clear
```

**Create branch from stash**:
```bash
git stash branch new-branch-name
```

### Tags

Mark specific points in history (releases):

**Create lightweight tag**:
```bash
git tag v1.0.0
```

**Create annotated tag** (recommended):
```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

**Tag specific commit**:
```bash
git tag -a v1.0.0 commit-hash -m "Release version 1.0.0"
```

**List tags**:
```bash
git tag
# or with pattern
git tag -l "v1.*"
```

**Show tag info**:
```bash
git show v1.0.0
```

**Push tags**:
```bash
# Push single tag
git push origin v1.0.0

# Push all tags
git push --tags
```

**Delete tag**:
```bash
# Local
git tag -d v1.0.0

# Remote
git push origin --delete v1.0.0
```

**Checkout tag**:
```bash
git checkout v1.0.0
```

### Git Hooks

Automate tasks with Git hooks (scripts that run on Git events):

**Location**: `.git/hooks/`

**Common hooks**:

**pre-commit** (run before commit):
```bash
#!/bin/bash
# .git/hooks/pre-commit

# Run tests
npm test
if [ $? -ne 0 ]; then
    echo "Tests failed. Commit aborted."
    exit 1
fi

# Run linter
pylint *.py
if [ $? -ne 0 ]; then
    echo "Linting failed. Commit aborted."
    exit 1
fi
```

**post-commit** (run after commit):
```bash
#!/bin/bash
# .git/hooks/post-commit

echo "Commit successful! Don't forget to push."
```

**pre-push** (run before push):
```bash
#!/bin/bash
# .git/hooks/pre-push

# Run full test suite
pytest tests/
if [ $? -ne 0 ]; then
    echo "Tests failed. Push aborted."
    exit 1
fi
```

Make hooks executable:
```bash
chmod +x .git/hooks/pre-commit
```

### Git Aliases

Create shortcuts for common commands:

```bash
# Basic aliases
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status

# Useful aliases
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual 'log --oneline --graph --all'
git config --global alias.amend 'commit --amend --no-edit'

# Now you can use:
git co main          # instead of git checkout main
git br              # instead of git branch
git visual          # instead of git log --oneline --graph --all
```

**View aliases**:
```bash
git config --get-regexp alias
```

### Submodules

Include other Git repositories within your repository:

**Add submodule**:
```bash
git submodule add https://github.com/user/repo.git path/to/submodule
```

**Clone repository with submodules**:
```bash
git clone --recursive https://github.com/user/repo.git
```

**Initialize submodules** (if not cloned with --recursive):
```bash
git submodule init
git submodule update
```

**Update submodules**:
```bash
git submodule update --remote
```

**Remove submodule**:
```bash
git submodule deinit path/to/submodule
git rm path/to/submodule
rm -rf .git/modules/path/to/submodule
```

### Bisect

Find which commit introduced a bug:

```bash
# Start bisect
git bisect start

# Mark current commit as bad
git bisect bad

# Mark known good commit
git bisect good commit-hash

# Git will checkout middle commit
# Test the commit, then mark it:
git bisect good  # or git bisect bad

# Repeat until Git finds the problematic commit

# End bisect
git bisect reset
```

### Reflog

Recovery tool - shows all ref updates:

```bash
# View reflog
git reflog

# Recover deleted branch
git reflog
git checkout -b recovered-branch commit-hash

# Recover after hard reset
git reflog
git reset --hard commit-hash
```

---

## Git Workflows

### Feature Branch Workflow

```bash
# 1. Update main
git checkout main
git pull origin main

# 2. Create feature branch
git checkout -b feature/new-feature

# 3. Work on feature
# ... make changes ...
git add .
git commit -m "Implement new feature"

# 4. Push feature branch
git push -u origin feature/new-feature

# 5. Create Pull Request on GitHub

# 6. After PR is approved and merged:
git checkout main
git pull origin main
git branch -d feature/new-feature
```

### Gitflow Workflow

Branches:
- `main` - production-ready code
- `develop` - integration branch
- `feature/*` - new features
- `release/*` - release preparation
- `hotfix/*` - emergency fixes

```bash
# Start new feature
git checkout develop
git checkout -b feature/new-feature

# Work on feature
git add .
git commit -m "Add feature"

# Finish feature
git checkout develop
git merge feature/new-feature
git branch -d feature/new-feature

# Create release
git checkout develop
git checkout -b release/v1.2.0
# ... final testing, version bumps ...
git checkout main
git merge release/v1.2.0
git tag -a v1.2.0 -m "Release 1.2.0"
git checkout develop
git merge release/v1.2.0
git branch -d release/v1.2.0

# Hotfix
git checkout main
git checkout -b hotfix/critical-bug
# ... fix bug ...
git checkout main
git merge hotfix/critical-bug
git tag -a v1.2.1 -m "Hotfix 1.2.1"
git checkout develop
git merge hotfix/critical-bug
git branch -d hotfix/critical-bug
```

### Forking Workflow

```bash
# 1. Fork repository on GitHub

# 2. Clone your fork
git clone https://github.com/your-username/project.git

# 3. Add upstream
git remote add upstream https://github.com/original-owner/project.git

# 4. Create feature branch
git checkout -b feature/new-feature

# 5. Make changes and commit
git add .
git commit -m "Add new feature"

# 6. Push to your fork
git push origin feature/new-feature

# 7. Create Pull Request on GitHub

# 8. Keep fork updated
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

---

## Sparse Checkout

### What is Sparse Checkout?

Sparse checkout allows you to check out only specific files or directories from a repository, instead of the entire repository.

**Use cases**:
- Large monorepos
- Only need specific project from multi-project repo
- Save disk space and bandwidth
- Faster clone times

### Basic Sparse Checkout

**Clone without files**:
```bash
git clone --no-checkout https://github.com/username/repo.git
cd repo
```

**Enable sparse checkout**:
```bash
git sparse-checkout init --cone
```

**Specify what to checkout**:
```bash
# Checkout single directory
git sparse-checkout set week01/PersonalPortfolio

# Checkout multiple directories
git sparse-checkout set week01/PersonalPortfolio week01/2TierApp

# Checkout entire week
git sparse-checkout set week01
```

**Actually checkout the files**:
```bash
git checkout main
```

### Managing Sparse Checkout

**List current sparse checkout**:
```bash
git sparse-checkout list
```

**Add more directories**:
```bash
git sparse-checkout add week02/DockerProject
```

**Disable sparse checkout** (get everything):
```bash
git sparse-checkout disable
```

**Re-enable sparse checkout**:
```bash
git sparse-checkout init --cone
git sparse-checkout set week01/PersonalPortfolio
```

### Sparse Checkout Patterns

**Cone mode** (recommended - simpler):
```bash
git sparse-checkout init --cone
git sparse-checkout set folder1 folder2/subfolder
```

**Non-cone mode** (more flexible):
```bash
git sparse-checkout init
echo "folder1/" >> .git/info/sparse-checkout
echo "folder2/file.txt" >> .git/info/sparse-checkout
git sparse-checkout reapply
```

### Practical Example

**Scenario**: Bootcamp repository with weekly projects

```bash
# Clone without files
git clone --no-checkout https://github.com/username/LivingDevOpsJan26.git
cd LivingDevOpsJan26

# Enable sparse checkout
git sparse-checkout init --cone

# Only checkout week01/PersonalPortfolio
git sparse-checkout set week01/PersonalPortfolio

# Checkout the files
git checkout main

# Later, add week02
git sparse-checkout add week02/DockerProject
git pull

# Or get all of week01
git sparse-checkout set week01
git pull
```

---

## Git Best Practices

### Commit Best Practices

✅ **Do's**:
- Make small, focused commits
- Write clear, descriptive commit messages
- Commit complete, working changes
- Use present tense ("Add feature" not "Added feature")
- Reference issue numbers when applicable

❌ **Don'ts**:
- Don't commit broken code
- Don't commit debugging code (console.log, print statements)
- Don't commit sensitive data (passwords, keys)
- Don't use vague messages ("update", "fix")
- Don't commit large binary files

### Branch Best Practices

✅ **Do's**:
- Use descriptive branch names
- Keep branches short-lived
- Delete merged branches
- Keep branches up-to-date with main
- One feature per branch

❌ **Don'ts**:
- Don't use generic names (test, dev, temp)
- Don't let branches become stale
- Don't work directly on main
- Don't mix multiple features in one branch

### Pull Request Best Practices

✅ **Do's**:
- Provide clear title and description
- Keep PRs small and focused
- Request reviews from relevant people
- Respond to review comments promptly
- Test before creating PR
- Keep PR updated with main branch

❌ **Don'ts**:
- Don't create massive PRs (hard to review)
- Don't ignore review comments
- Don't merge without approval
- Don't merge broken code

### Repository Organization

**Good structure**:
```
repository/
├── .git/
├── .gitignore
├── README.md
├── LICENSE
├── src/
│   ├── main.py
│   └── utils.py
├── tests/
│   └── test_main.py
├── docs/
│   └── guide.md
└── requirements.txt
```

**Essential files**:
- `README.md` - Project overview
- `.gitignore` - Files to ignore
- `LICENSE` - Project license
- `requirements.txt` or `package.json` - Dependencies

### Security Best Practices

**Never commit**:
- Passwords
- API keys
- Private keys (.pem, .key files)
- Database credentials
- .env files
- AWS credentials

**Use .gitignore**:
```bash
# Credentials
.env
.env.*
*.pem
*.key
credentials.json
config.json

# AWS
.aws/

# SSH
id_rsa
id_ed25519
```

**Remove sensitive data from history**:
```bash
# Using git filter-repo (recommended)
git filter-repo --path sensitive-file --invert-paths

# Or BFG Repo-Cleaner
bfg --delete-files sensitive-file
```

---

## Troubleshooting Common Issues

### "Fatal: Not a git repository"

**Problem**: You're not in a Git repository

**Solution**:
```bash
# Initialize a new repository
git init

# Or navigate to an existing repository
cd /path/to/repository
```

### "Permission denied (publickey)"

**Problem**: SSH key not configured or not added to GitHub

**Solution**:
```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your-email@example.com"

# Start SSH agent
eval "$(ssh-agent -s)"

# Add key
ssh-add ~/.ssh/id_ed25519

# Copy public key and add to GitHub
cat ~/.ssh/id_ed25519.pub
```

### "Failed to push some refs"

**Problem**: Remote has changes you don't have locally

**Solution**:
```bash
# Pull changes first
git pull origin main

# Resolve conflicts if any
# Then push
git push origin main
```

### "Merge conflict"

**Problem**: Same lines changed in different branches

**Solution**:
```bash
# 1. See which files have conflicts
git status

# 2. Open conflicted files and resolve
# Look for:
# <<<<<<< HEAD
# your changes
# =======
# their changes
# >>>>>>> branch-name

# 3. Remove conflict markers and keep desired code

# 4. Stage resolved files
git add resolved-file.txt

# 5. Commit
git commit -m "Resolve merge conflict"
```

### "Detached HEAD state"

**Problem**: You're not on any branch

**Solution**:
```bash
# Create a new branch from current state
git checkout -b new-branch-name

# Or return to a branch
git checkout main
```

### "Changes not staged for commit"

**Problem**: You modified files but didn't add them

**Solution**:
```bash
# Stage all changes
git add .

# Or stage specific files
git add filename.txt

# Then commit
git commit -m "Your message"
```

### Accidentally committed to wrong branch

**Solution**:
```bash
# 1. Undo the commit but keep changes
git reset --soft HEAD~1

# 2. Stash the changes
git stash

# 3. Switch to correct branch
git checkout correct-branch

# 4. Apply stashed changes
git stash pop

# 5. Commit
git add .
git commit -m "Your message"
```

### Accidentally committed sensitive data

**Solution**:
```bash
# If you haven't pushed yet
git reset --soft HEAD~1
# Remove sensitive file from staging
git reset HEAD sensitive-file.txt
# Add to .gitignore
echo "sensitive-file.txt" >> .gitignore
git add .gitignore
git commit -m "Add gitignore"

# If you already pushed (more serious)
# 1. Remove from history
git filter-repo --path sensitive-file.txt --invert-paths

# 2. Force push (DANGEROUS)
git push --force origin main

# 3. Rotate compromised credentials immediately!
```

### Large file causing push to fail

**Problem**: File too large for GitHub (>100MB)

**Solution**:
```bash
# Remove large file from last commit
git rm --cached large-file.zip
git commit --amend --no-edit

# Add to .gitignore
echo "large-file.zip" >> .gitignore
git add .gitignore
git commit -m "Add large file to gitignore"

# For tracking large files, use Git LFS
git lfs install
git lfs track "*.zip"
git add .gitattributes
```

### "Your branch and 'origin/main' have diverged"

**Problem**: Local and remote histories are different

**Solution**:
```bash
# Option 1: Rebase (cleaner history)
git pull --rebase origin main

# Option 2: Merge
git pull origin main

# Option 3: Force push (DANGEROUS - only if you're sure)
git push --force-with-lease origin main
```

### Undo last git push

**Solution**:
```bash
# 1. Reset to previous commit
git reset --hard HEAD~1

# 2. Force push (DANGEROUS - coordinate with team)
git push --force origin main

# Better: Revert (creates new commit undoing changes)
git revert HEAD
git push origin main
```

---

## Git Command Reference

### Essential Commands Quick Reference

| Command | Description |
|---------|-------------|
| `git init` | Initialize new repository |
| `git clone <url>` | Clone repository |
| `git status` | Show working tree status |
| `git add <file>` | Stage file |
| `git add .` | Stage all changes |
| `git commit -m "msg"` | Commit staged changes |
| `git push` | Push to remote |
| `git pull` | Pull from remote |
| `git log` | Show commit history |
| `git diff` | Show changes |
| `git branch` | List branches |
| `git checkout <branch>` | Switch branch |
| `git merge <branch>` | Merge branch |

### Configuration Commands

```bash
# Set username
git config --global user.name "Your Name"

# Set email
git config --global user.email "your@email.com"

# Set default editor
git config --global core.editor "nano"

# Set default branch name
git config --global init.defaultBranch main

# View all config
git config --list

# View specific config
git config user.name
```

### Repository Commands

```bash
# Initialize repository
git init

# Clone repository
git clone <url>

# Clone specific branch
git clone -b <branch> <url>

# Clone with sparse checkout
git clone --no-checkout <url>
```

### Staging Commands

```bash
# Stage specific file
git add <file>

# Stage all changes
git add .
git add -A

# Stage by pattern
git add *.py

# Interactive staging
git add -i

# Unstage file
git restore --staged <file>
git reset HEAD <file>

# Unstage all
git reset
```

### Commit Commands

```bash
# Commit staged changes
git commit -m "message"

# Commit with detailed message
git commit -m "title" -m "description"

# Stage and commit tracked files
git commit -am "message"

# Amend last commit
git commit --amend -m "new message"

# Amend without changing message
git commit --amend --no-edit
```

### Branch Commands

```bash
# List branches
git branch
git branch -a    # all branches
git branch -r    # remote branches

# Create branch
git branch <name>

# Create and switch
git checkout -b <name>
git switch -c <name>

# Switch branch
git checkout <name>
git switch <name>

# Rename branch
git branch -m <old> <new>

# Delete branch
git branch -d <name>      # safe
git branch -D <name>      # force

# Delete remote branch
git push origin --delete <name>
```

### Merge Commands

```bash
# Merge branch into current
git merge <branch>

# Merge with no fast-forward
git merge --no-ff <branch>

# Squash merge
git merge --squash <branch>

# Abort merge
git merge --abort
```

### Remote Commands

```bash
# List remotes
git remote -v

# Add remote
git remote add <name> <url>

# Remove remote
git remote remove <name>

# Rename remote
git remote rename <old> <new>

# Change remote URL
git remote set-url <name> <url>

# Fetch from remote
git fetch <remote>

# Pull from remote
git pull <remote> <branch>

# Push to remote
git push <remote> <branch>

# Push and set upstream
git push -u <remote> <branch>
```

### History Commands

```bash
# View commit history
git log

# Compact view
git log --oneline

# Graph view
git log --oneline --graph --all

# Last N commits
git log -n 5

# Filter by author
git log --author="name"

# Filter by date
git log --since="2 weeks ago"
git log --after="2024-01-01"

# Search commit messages
git log --grep="bug fix"

# Show changes
git log -p

# Show file changes
git log --stat
```

### Diff Commands

```bash
# Show unstaged changes
git diff

# Show staged changes
git diff --staged
git diff --cached

# Show changes in file
git diff <file>

# Compare branches
git diff <branch1>..<branch2>

# Compare commits
git diff <commit1> <commit2>
```

### Undo Commands

```bash
# Discard changes in file
git restore <file>
git checkout -- <file>

# Unstage file
git restore --staged <file>
git reset HEAD <file>

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (unstage changes)
git reset HEAD~1

# Undo last commit (delete changes)
git reset --hard HEAD~1

# Revert commit (create new commit)
git revert <commit>

# Amend last commit
git commit --amend
```

### Stash Commands

```bash
# Stash changes
git stash

# Stash with message
git stash save "message"

# List stashes
git stash list

# Apply stash (keep in list)
git stash apply
git stash apply stash@{0}

# Apply and remove stash
git stash pop

# Delete stash
git stash drop stash@{0}

# Clear all stashes
git stash clear

# Stash untracked files
git stash -u
```

### Tag Commands

```bash
# List tags
git tag

# Create lightweight tag
git tag <tagname>

# Create annotated tag
git tag -a <tagname> -m "message"

# Tag specific commit
git tag -a <tagname> <commit> -m "message"

# Show tag
git show <tagname>

# Push tag
git push origin <tagname>

# Push all tags
git push --tags

# Delete local tag
git tag -d <tagname>

# Delete remote tag
git push origin --delete <tagname>

# Checkout tag
git checkout <tagname>
```

### Sparse Checkout Commands

```bash
# Clone without files
git clone --no-checkout <url>

# Enable sparse checkout
git sparse-checkout init --cone

# Set directories to checkout
git sparse-checkout set <dir1> <dir2>

# Add directory
git sparse-checkout add <dir>

# List sparse checkout
git sparse-checkout list

# Disable sparse checkout
git sparse-checkout disable
```

### Advanced Commands

```bash
# Cherry-pick commit
git cherry-pick <commit>

# Rebase
git rebase <branch>

# Interactive rebase
git rebase -i HEAD~3

# Continue rebase
git rebase --continue

# Abort rebase
git rebase --abort

# View reflog
git reflog

# Bisect (find bug)
git bisect start
git bisect bad
git bisect good <commit>
git bisect reset

# Clean untracked files (dry run)
git clean -n

# Clean untracked files
git clean -f

# Clean directories too
git clean -fd
```

---

## Real-World Scenarios

### Scenario 1: Starting a New Project

```bash
# 1. Create project directory
mkdir my-project
cd my-project

# 2. Initialize Git
git init

# 3. Create .gitignore
cat > .gitignore << 'EOF'
.env
*.log
node_modules/
__pycache__/
EOF

# 4. Create README
echo "# My Project" > README.md

# 5. Make initial commit
git add .
git commit -m "Initial commit"

# 6. Create repository on GitHub (do this on GitHub website)

# 7. Add remote and push
git remote add origin https://github.com/username/my-project.git
git branch -M main
git push -u origin main
```

### Scenario 2: Contributing to Existing Project

```bash
# 1. Clone the repository
git clone https://github.com/username/project.git
cd project

# 2. Create feature branch
git checkout -b feature/my-feature

# 3. Make changes
# ... edit files ...

# 4. Stage and commit
git add .
git commit -m "Add my feature"

# 5. Push feature branch
git push -u origin feature/my-feature

# 6. Create Pull Request on GitHub

# 7. After PR is merged, update local main
git checkout main
git pull origin main

# 8. Delete feature branch
git branch -d feature/my-feature
git push origin --delete feature/my-feature
```

### Scenario 3: Fixing a Bug in Production

```bash
# 1. Create hotfix branch from main
git checkout main
git checkout -b hotfix/critical-bug

# 2. Fix the bug
# ... edit files ...

# 3. Commit fix
git add .
git commit -m "fix: Resolve critical bug in authentication"

# 4. Push hotfix
git push -u origin hotfix/critical-bug

# 5. Create PR and get immediate review

# 6. After merge, tag the release
git checkout main
git pull origin main
git tag -a v1.0.1 -m "Hotfix: Critical bug fix"
git push --tags

# 7. Clean up
git branch -d hotfix/critical-bug
```

### Scenario 4: Working with Multiple Projects (Sparse Checkout)

```bash
# You have a repo with multiple projects:
# LivingDevOpsJan26/
#   ├── week01/PersonalPortfolio/
#   ├── week01/2TierApp/
#   └── week02/DockerProject/

# EC2 Instance 1: Only need PersonalPortfolio
ssh ec2-1
git clone --no-checkout https://github.com/user/LivingDevOpsJan26.git
cd LivingDevOpsJan26
git sparse-checkout init --cone
git sparse-checkout set week01/PersonalPortfolio
git checkout main
cd week01/PersonalPortfolio
./run.sh

# EC2 Instance 2: Only need 2TierApp
ssh ec2-2
git clone --no-checkout https://github.com/user/LivingDevOpsJan26.git
cd LivingDevOpsJan26
git sparse-checkout init --cone
git sparse-checkout set week01/2TierApp
git checkout main
cd week01/2TierApp
./setup.sh
```

### Scenario 5: Experimenting with New Feature

```bash
# 1. Create experimental branch
git checkout -b experiment/new-architecture

# 2. Make experimental changes
# ... lots of changes ...
git add .
git commit -m "Experimental new architecture"

# 3. Test it out

# If experiment failed:
git checkout main
git branch -D experiment/new-architecture

# If experiment succeeded:
git checkout main
git merge experiment/new-architecture
git push origin main
git branch -d experiment/new-architecture
```

### Scenario 6: Keeping Fork Updated

```bash
# 1. Fork repository on GitHub

# 2. Clone your fork
git clone https://github.com/your-username/forked-repo.git
cd forked-repo

# 3. Add upstream remote
git remote add upstream https://github.com/original-owner/repo.git

# 4. Create feature branch
git checkout -b feature/my-contribution

# 5. Make changes and commit
git add .
git commit -m "Add my contribution"

# 6. Before creating PR, update from upstream
git fetch upstream
git checkout main
git merge upstream/main
git push origin main

# 7. Rebase your feature branch
git checkout feature/my-contribution
git rebase main

# 8. Push and create PR
git push -u origin feature/my-contribution
```

### Scenario 7: Recovering Deleted Branch

```bash
# Oh no! Accidentally deleted important branch
git branch -D important-feature

# Don't panic! Use reflog
git reflog

# Find the commit where the branch was (look for "checkout: moving from")
# Example output:
# abc1234 HEAD@{0}: checkout: moving from important-feature to main
# def5678 HEAD@{1}: commit: Last commit on important-feature

# Recover the branch
git checkout -b important-feature def5678

# Branch is recovered!
```

### Scenario 8: Collaborative Development

```bash
# Team member 1:
git checkout -b feature/backend-api
# ... work on backend ...
git push -u origin feature/backend-api

# Team member 2:
git checkout -b feature/frontend-ui
# ... work on frontend ...
git push -u origin feature/frontend-ui

# Both create PRs

# After both PRs merged:
# Team member 1:
git checkout main
git pull origin main

# Team member 2:
git checkout main
git pull origin main

# Both have all features now
```

---

## Summary: Your Git Journey

### Beginner Level
- ✅ Install and configure Git
- ✅ Initialize repositories
- ✅ Stage and commit changes
- ✅ Push to GitHub
- ✅ Clone repositories
- ✅ Use .gitignore

### Intermediate Level
- ✅ Create and switch branches
- ✅ Merge branches
- ✅ Resolve conflicts
- ✅ Create Pull Requests
- ✅ Use stash
- ✅ View history and diffs

### Advanced Level
- ✅ Rebase branches
- ✅ Use sparse checkout
- ✅ Cherry-pick commits
- ✅ Work with forks
- ✅ Use Git hooks
- ✅ Advanced recovery (reflog)

---

## Quick Start Cheat Sheet

### Daily Git Commands
```bash
# Start your day
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/my-work

# Work and commit
git add .
git commit -m "Descriptive message"

# Push your work
git push -u origin feature/my-work

# Update from main
git checkout main
git pull origin main
git checkout feature/my-work
git merge main

# End your day
git push origin feature/my-work
```

### Emergency Commands
```bash
# Undo last commit (keep changes)
git reset --soft HEAD~1

# Discard all local changes
git reset --hard HEAD

# Recover deleted branch
git reflog
git checkout -b recovered-branch <commit-hash>

# Remove sensitive file from history
git filter-repo --path sensitive.txt --invert-paths
```

### GitHub Authentication
```bash
# HTTPS with Personal Access Token
git clone https://YOUR_TOKEN@github.com/user/repo.git

# SSH (recommended)
ssh-keygen -t ed25519 -C "your-email@example.com"
# Add key to GitHub
git clone git@github.com:user/repo.git
```

---

## Additional Resources

### Official Documentation
- [Git Official Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Pro Git Book (Free)](https://git-scm.com/book/en/v2)

### Interactive Learning
- [Learn Git Branching](https://learngitbranching.js.org/)
- [GitHub Learning Lab](https://lab.github.com/)

### Useful Tools
- **GitKraken**: Visual Git client
- **GitHub Desktop**: Simple GUI for GitHub
- **SourceTree**: Free Git GUI
- **Git Lens** (VS Code extension): Supercharge Git in VS Code

### Git Hosting Services
- **GitHub**: Most popular, great for open source
- **GitLab**: Self-hosted option available
- **Bitbucket**: Good for private repos
- **Gitea**: Lightweight self-hosted

---

## Final Tips

1. **Commit often**: Small, frequent commits are better than large ones
2. **Pull before you push**: Always update before pushing
3. **Write good commit messages**: Your future self will thank you
4. **Use branches**: Never work directly on main
5. **Review before committing**: Use `git diff` and `git status`
6. **Backup important work**: Push to remote regularly
7. **Learn from mistakes**: Git reflog can save you
8. **Read the output**: Git messages are helpful
9. **Practice**: Set up a test repository to experiment
10. **Ask for help**: Git community is very helpful

---

## Glossary

**Repository (Repo)**: A directory containing your project and its Git history

**Commit**: A snapshot of your project at a specific point in time

**Branch**: An independent line of development

**Main/Master**: The default primary branch

**Remote**: A version of your repository hosted on the internet

**Origin**: The default name for your remote repository

**HEAD**: A reference to the current commit/branch you're on

**Staging Area (Index)**: Where you prepare files before committing

**Working Directory**: Your local file system

**Clone**: Copy a repository from remote to local

**Fork**: Create a personal copy of someone else's repository

**Pull Request (PR)**: Request to merge your changes into another branch

**Merge**: Combine changes from different branches

**Rebase**: Reapply commits on top of another branch

**Conflict**: When Git can't automatically merge changes

**Stash**: Temporarily save uncommitted changes

**Tag**: A named reference to a specific commit (usually for releases)

**Checkout**: Switch branches or restore files

**Fast-forward**: A merge that simply moves the pointer forward

**Detached HEAD**: State when HEAD points to a commit, not a branch

**Upstream**: The original repository you forked from

**Sparse Checkout**: Check out only specific files/directories from a repo

---

**Document created by:** Kanishka Mahanama  
**Purpose:** Personal Git reference for DevOps Bootcamp  
**Last Updated:** February 2026  
**Repository:** github.com/yourusername/manage-git

---

*Remember: Git is a tool to help you, not hinder you. Don't be afraid to experiment, make mistakes, and learn. Every Git expert was once a beginner!*

**Happy coding! 🚀**