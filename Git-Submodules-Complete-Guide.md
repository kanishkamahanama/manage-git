# Git Submodules Guide - Managing Multiple Projects

**Complete Guide to Using Git Submodules for Your Bootcamp Projects**

---

## Table of Contents
1. [What are Git Submodules?](#what-are-git-submodules)
2. [Benefits and Drawbacks](#benefits-and-drawbacks)
3. [Complete Setup Guide](#complete-setup-guide)
4. [Working with Submodules](#working-with-submodules)
5. [Common Operations](#common-operations)
6. [Real-World Scenarios](#real-world-scenarios)
7. [Troubleshooting](#troubleshooting)

---

## What are Git Submodules?

Git submodules allow you to keep one Git repository as a subdirectory of another Git repository. Each submodule is a completely independent repository with its own branches, commits, and history.

**Your Structure Will Look Like:**
```
LivingDevOpsJan26/                    (Main/Parent repository)
├── .gitmodules                       (Submodule configuration)
├── README.md
├── week01-PersonalPortfolio/         (Submodule - own repo)
│   ├── .git                          (Separate Git repository)
│   ├── app.py
│   └── run.sh
├── week01-2TierApp/                  (Submodule - own repo)
│   ├── .git                          (Separate Git repository)
│   ├── app.py
│   └── setup.sh
└── week02-DockerProject/             (Submodule - own repo)
    ├── .git                          (Separate Git repository)
    └── Dockerfile
```

**Key Concept**: Each project is its own repository, with its own branches, commits, and history. The parent repository just tracks which specific commit of each submodule to use.

---

## Benefits and Drawbacks

### ✅ Benefits
- Each project has its own Git history
- Can create branches per project without affecting others
- Each project can be cloned independently
- Clear separation of concerns
- Can work on one project without touching others
- Different team members can have different permissions per project

### ❌ Drawbacks
- More complex than a simple monorepo
- Need to manage multiple repositories
- Requires extra commands to update submodules
- Steeper learning curve
- Can be confusing for beginners

---

## Complete Setup Guide

### Step 1: Create Individual Project Repositories

First, create separate repositories for each project on GitHub:

**On GitHub.com:**
1. Create `PersonalPortfolio` repository
2. Create `2TierApp` repository  
3. Create `DockerProject` repository

### Step 2: Prepare Your Existing Projects Locally

If you already have projects in `LivingDevOpsJan26`, we need to extract them:

```bash
# Navigate to your current repo
cd LivingDevOpsJan26

# Let's extract each project to its own directory temporarily
cd ~
mkdir bootcamp-temp

# Copy PersonalPortfolio
cp -r LivingDevOpsJan26/week01/PersonalPortfolio bootcamp-temp/PersonalPortfolio

# Copy 2TierApp
cp -r LivingDevOpsJan26/week01/2TierApp bootcamp-temp/2TierApp

# If you have week02 project
# cp -r LivingDevOpsJan26/week02/DockerProject bootcamp-temp/DockerProject
```

### Step 3: Initialize Each Project as Separate Repository

**For PersonalPortfolio:**
```bash
cd ~/bootcamp-temp/PersonalPortfolio

# Initialize git (fresh start)
git init

# Create .gitignore
cat > .gitignore << 'EOF'
# Python
__pycache__/
*.pyc
.venv/
venv/
*.egg-info/

# Environment
.env
*.pem
*.key

# Logs
*.log

# OS
.DS_Store
Thumbs.db
EOF

# Add all files
git add .

# Initial commit
git commit -m "Initial commit: Personal Portfolio application"

# Add remote (replace 'yourusername' with your GitHub username)
git remote add origin https://github.com/yourusername/PersonalPortfolio.git

# Push
git branch -M main
git push -u origin main
```

**For 2TierApp:**
```bash
cd ~/bootcamp-temp/2TierApp

# Initialize git
git init

# Create .gitignore
cat > .gitignore << 'EOF'
# Python
__pycache__/
*.pyc
.venv/
venv/
*.egg-info/

# Database
*.db

# Environment
.env
*.pem
*.key

# Logs
*.log

# OS
.DS_Store
Thumbs.db
EOF

# Add all files
git add .

# Initial commit
git commit -m "Initial commit: 2-Tier Application"

# Add remote
git remote add origin https://github.com/yourusername/2TierApp.git

# Push
git branch -M main
git push -u origin main
```

**For DockerProject (if you have it):**
```bash
cd ~/bootcamp-temp/DockerProject

git init

cat > .gitignore << 'EOF'
# Docker
*.log

# Environment
.env

# OS
.DS_Store
Thumbs.db
EOF

git add .
git commit -m "Initial commit: Docker Project"
git remote add origin https://github.com/yourusername/DockerProject.git
git branch -M main
git push -u origin main
```

### Step 4: Create/Recreate Parent Repository

Now let's set up the main repository with submodules:

```bash
# Option A: If you want to keep your existing LivingDevOpsJan26
cd ~/LivingDevOpsJan26

# Remove the old project directories (they're now separate repos)
rm -rf week01/ week02/

# Option B: Or start fresh
cd ~
mkdir LivingDevOpsJan26-Submodules
cd LivingDevOpsJan26-Submodules
git init
```

**Create main README:**
```bash
cat > README.md << 'EOF'
# Living DevOps Bootcamp - January 2026

This repository contains all my DevOps bootcamp projects organized as Git submodules.

## 📁 Repository Structure

Each project is a separate Git repository included as a submodule:

- [PersonalPortfolio](https://github.com/yourusername/PersonalPortfolio) - Flask portfolio app
- [2TierApp](https://github.com/yourusername/2TierApp) - 2-tier application  
- [DockerProject](https://github.com/yourusername/DockerProject) - Docker project

## 🚀 Quick Start

### Clone with all submodules
```bash
git clone --recursive https://github.com/yourusername/LivingDevOpsJan26.git
```

### Or clone and initialize submodules separately
```bash
git clone https://github.com/yourusername/LivingDevOpsJan26.git
cd LivingDevOpsJan26
git submodule update --init --recursive
```

### Clone individual projects
```bash
# Just the portfolio
git clone https://github.com/yourusername/PersonalPortfolio.git

# Just the 2-tier app
git clone https://github.com/yourusername/2TierApp.git
```

## 📚 Projects

### Week 01 - PersonalPortfolio
Personal portfolio website with Flask, Nginx, and Gunicorn.
[View Repository](https://github.com/yourusername/PersonalPortfolio)

### Week 01 - 2TierApp
2-tier application with Flask frontend and MySQL backend.
[View Repository](https://github.com/yourusername/2TierApp)

### Week 02 - DockerProject
Docker containerization project.
[View Repository](https://github.com/yourusername/DockerProject)

## 👤 Author
Kanishka Mahanama - DevOps Bootcamp January 2026
- Twitter: [@__kanishka__](https://x.com/__kanishka__)
EOF

git add README.md
git commit -m "Initial commit: Main bootcamp repository structure"
```

### Step 5: Add Submodules to Parent Repository

Now add each project as a submodule:

```bash
# Make sure you're in the parent repository
cd ~/LivingDevOpsJan26-Submodules  # or ~/LivingDevOpsJan26

# Add PersonalPortfolio as submodule
git submodule add https://github.com/yourusername/PersonalPortfolio.git week01-PersonalPortfolio

# Add 2TierApp as submodule
git submodule add https://github.com/yourusername/2TierApp.git week01-2TierApp

# Add DockerProject as submodule (if you have it)
git submodule add https://github.com/yourusername/DockerProject.git week02-DockerProject

# Check what was created
ls -la
# You'll see:
# - .gitmodules (configuration file)
# - week01-PersonalPortfolio/ (submodule)
# - week01-2TierApp/ (submodule)
# - week02-DockerProject/ (submodule)

# View .gitmodules content
cat .gitmodules
```

**Output of .gitmodules:**
```ini
[submodule "week01-PersonalPortfolio"]
	path = week01-PersonalPortfolio
	url = https://github.com/yourusername/PersonalPortfolio.git
[submodule "week01-2TierApp"]
	path = week01-2TierApp
	url = https://github.com/yourusername/2TierApp.git
[submodule "week02-DockerProject"]
	path = week02-DockerProject
	url = https://github.com/yourusername/DockerProject.git
```

### Step 6: Commit and Push Parent Repository

```bash
# Stage the submodules
git add .

# Commit
git commit -m "Add bootcamp projects as submodules"

# Create parent repository on GitHub (if not exists)
# Then add remote
git remote add origin https://github.com/yourusername/LivingDevOpsJan26.git

# Push
git branch -M main
git push -u origin main
```

### Step 7: Verify Everything

**Check on GitHub:**
1. Go to `https://github.com/yourusername/LivingDevOpsJan26`
2. You should see folders with `@` symbol (indicates submodules)
3. Clicking them takes you to the individual repositories

**Check locally:**
```bash
# See submodule status
git submodule status

# Output shows commit hash and path:
# abc1234... week01-PersonalPortfolio (heads/main)
# def5678... week01-2TierApp (heads/main)
# ghi9012... week02-DockerProject (heads/main)
```

---

## Working with Submodules

### Cloning Repository with Submodules

**For someone else (or you on a new machine):**

**Option 1: Clone with submodules in one command:**
```bash
git clone --recursive https://github.com/yourusername/LivingDevOpsJan26.git
cd LivingDevOpsJan26

# Everything is ready!
ls
# week01-PersonalPortfolio/  week01-2TierApp/  week02-DockerProject/
```

**Option 2: Clone parent, then initialize submodules:**
```bash
git clone https://github.com/yourusername/LivingDevOpsJan26.git
cd LivingDevOpsJan26

# At this point, submodule folders exist but are empty
ls week01-PersonalPortfolio/
# (empty)

# Initialize submodules
git submodule init

# Fetch submodule content
git submodule update

# Or combine both commands
git submodule update --init --recursive
```

**Option 3: Clone only specific submodule:**
```bash
# Clone just the 2TierApp project
git clone https://github.com/yourusername/2TierApp.git
cd 2TierApp

# This is a standalone repository, work normally
git checkout -b new-feature
# ... work ...
git push
```

### Making Changes to a Submodule

**Scenario: Update the 2TierApp**

```bash
# Navigate to parent repository
cd ~/LivingDevOpsJan26

# Go into the submodule
cd week01-2TierApp

# Check current status
git status
# You're in a "detached HEAD" state by default

# Create or checkout a branch
git checkout main
# or
git checkout -b add-new-feature

# Make changes
echo "New feature" >> app.py

# Commit in the submodule
git add app.py
git commit -m "feat: Add new feature to 2TierApp"

# Push the submodule
git push origin main
# or
git push -u origin add-new-feature

# Go back to parent repository
cd ..

# Parent repo now shows submodule has new commits
git status
# Output: modified: week01-2TierApp (new commits)

# Update parent to track new submodule commit
git add week01-2TierApp
git commit -m "Update 2TierApp to latest version"
git push
```

### Updating Submodules to Latest Version

**Pull latest changes in all submodules:**
```bash
# From parent repository
cd ~/LivingDevOpsJan26

# Update all submodules to latest commit on their tracking branch
git submodule update --remote

# Check what changed
git status

# Commit the updates in parent
git add .
git commit -m "Update all submodules to latest versions"
git push
```

**Update specific submodule:**
```bash
# Update only 2TierApp
git submodule update --remote week01-2TierApp

# Commit the update
git add week01-2TierApp
git commit -m "Update 2TierApp to latest version"
git push
```

### Working on Submodule Feature Branch

**Complete workflow for adding a feature:**

```bash
# 1. Navigate to submodule
cd ~/LivingDevOpsJan26/week01-2TierApp

# 2. Make sure you're on main and up to date
git checkout main
git pull origin main

# 3. Create feature branch
git checkout -b feature/delete-user

# 4. Make changes
# ... edit files ...

# 5. Commit in submodule
git add .
git commit -m "feat: Add delete user functionality"

# 6. Push feature branch
git push -u origin feature/delete-user

# 7. Create PR on the submodule repository (on GitHub)
# After PR is merged...

# 8. Update submodule to main
git checkout main
git pull origin main

# 9. Update parent repository
cd ..  # back to parent
git add week01-2TierApp
git commit -m "Update 2TierApp with delete user feature"
git push
```

---

## Common Operations

### Add New Submodule

```bash
# From parent repository
cd ~/LivingDevOpsJan26

# Add new week03 project
git submodule add https://github.com/yourusername/KubernetesProject.git week03-KubernetesProject

# Commit
git add .
git commit -m "Add week03 Kubernetes project"
git push
```

### Remove Submodule

```bash
# From parent repository
cd ~/LivingDevOpsJan26

# 1. Deinitialize the submodule
git submodule deinit -f week02-DockerProject

# 2. Remove from git
git rm -f week02-DockerProject

# 3. Remove from .git/modules
rm -rf .git/modules/week02-DockerProject

# 4. Commit the removal
git commit -m "Remove DockerProject submodule"
git push
```

### Clone Specific Submodule Only on EC2

**Scenario: EC2 instance only needs 2TierApp**

```bash
# SSH into EC2
ssh ec2-user@ec2-ip

# Option 1: Clone parent but only init specific submodule
git clone https://github.com/yourusername/LivingDevOpsJan26.git
cd LivingDevOpsJan26

# Initialize only 2TierApp submodule
git submodule update --init week01-2TierApp

# Now you only have week01-2TierApp, others are empty folders
ls week01-2TierApp/
# app.py  setup.sh  ...

ls week01-PersonalPortfolio/
# (empty)

# Option 2: Clone the submodule repository directly (simpler!)
git clone https://github.com/yourusername/2TierApp.git
cd 2TierApp
./setup.sh
```

### Update All Submodules

```bash
# From parent repository
cd ~/LivingDevOpsJan26

# Pull latest for all submodules
git submodule update --remote --merge

# Or using foreach
git submodule foreach git pull origin main

# Commit updates
git add .
git commit -m "Update all submodules to latest versions"
git push
```

### Check Submodule Status

```bash
# From parent repository
git submodule status

# Detailed status
git submodule foreach 'git status'

# See which commit each submodule is at
git submodule
```

---

## Real-World Scenarios

### Scenario 1: Deploy Only 2TierApp on EC2

```bash
# SSH to EC2
ssh ec2-user@ec2-ip

# Option A: Clone just the submodule repository
git clone https://github.com/yourusername/2TierApp.git
cd 2TierApp
./setup.sh

# Option B: Clone parent, init only one submodule
git clone https://github.com/yourusername/LivingDevOpsJan26.git
cd LivingDevOpsJan26
git submodule update --init week01-2TierApp
cd week01-2TierApp
./setup.sh
```

### Scenario 2: Work on 2TierApp Feature Independently

```bash
# Clone just 2TierApp (it's its own repo!)
git clone https://github.com/yourusername/2TierApp.git
cd 2TierApp

# Create feature branch
git checkout -b feature/add-pagination

# Make changes
# ... edit files ...

# Commit and push
git add .
git commit -m "feat: Add pagination to user list"
git push -u origin feature/add-pagination

# Create PR, get it merged

# No need to touch the parent repository at all!
# Later, someone can update parent to use new version
```

### Scenario 3: Multiple People Working on Different Projects

**Team Member 1 (working on PersonalPortfolio):**
```bash
# Clone just PersonalPortfolio
git clone https://github.com/yourusername/PersonalPortfolio.git
cd PersonalPortfolio

# Work independently
git checkout -b update-design
# ... make changes ...
git push -u origin update-design
```

**Team Member 2 (working on 2TierApp):**
```bash
# Clone just 2TierApp
git clone https://github.com/yourusername/2TierApp.git
cd 2TierApp

# Work independently  
git checkout -b add-authentication
# ... make changes ...
git push -u origin add-authentication
```

**Repository Owner (you):**
```bash
# After both PRs are merged, update parent
cd ~/LivingDevOpsJan26

# Update both submodules
git submodule update --remote

# Commit the updates
git add .
git commit -m "Update PersonalPortfolio and 2TierApp to latest"
git push
```

### Scenario 4: Branch Specific to One Project

```bash
# Clone just the project you want to branch
git clone https://github.com/yourusername/2TierApp.git
cd 2TierApp

# Create and work on branch
git checkout -b experimental-redis-cache

# Make experimental changes
# ... lots of changes ...

# Push branch
git push -u origin experimental-redis-cache

# This branch exists ONLY in 2TierApp repository
# It doesn't affect PersonalPortfolio or DockerProject at all!

# If experiment works:
git checkout main
git merge experimental-redis-cache
git push

# If experiment fails:
git branch -D experimental-redis-cache
git push origin --delete experimental-redis-cache
```

---

## Troubleshooting

### Submodule Folder is Empty

**Problem**: Cloned parent but submodule folders are empty

**Solution**:
```bash
git submodule update --init --recursive
```

### "Detached HEAD" in Submodule

**Problem**: When you cd into submodule, you're in detached HEAD state

**Solution**:
```bash
cd week01-2TierApp
git checkout main
# Now you're on a branch and can work normally
```

### Submodule Changes Not Showing in Parent

**Problem**: Made changes in submodule but parent doesn't see them

**Solution**:
```bash
# Make sure you committed in the submodule
cd week01-2TierApp
git status
git add .
git commit -m "My changes"
git push

# Now parent will see the change
cd ..
git status
# Shows: modified: week01-2TierApp

git add week01-2TierApp
git commit -m "Update 2TierApp"
git push
```

### Can't Push Submodule Changes

**Problem**: Error when trying to push from submodule

**Solution**:
```bash
cd week01-2TierApp

# Make sure you're on a branch, not detached HEAD
git checkout main

# Make sure you have push permissions
git remote -v

# Try pushing
git push origin main
```

### Submodule URL Changed

**Problem**: Submodule repository was moved/renamed

**Solution**:
```bash
# Edit .gitmodules file
nano .gitmodules

# Update the URL
[submodule "week01-2TierApp"]
	path = week01-2TierApp
	url = https://github.com/yourusername/NEW-REPO-NAME.git

# Sync the change
git submodule sync
git submodule update --init --recursive

# Commit the change
git add .gitmodules
git commit -m "Update submodule URL"
git push
```

---

## Quick Reference

### Essential Submodule Commands

```bash
# Add submodule
git submodule add <url> <path>

# Clone with submodules
git clone --recursive <url>

# Initialize submodules after clone
git submodule update --init --recursive

# Update submodule to latest
git submodule update --remote

# Update specific submodule
git submodule update --remote <path>

# Remove submodule
git submodule deinit <path>
git rm <path>
rm -rf .git/modules/<path>

# Check submodule status
git submodule status

# Run command in all submodules
git submodule foreach '<command>'

# Example: Pull all submodules
git submodule foreach 'git pull origin main'
```

---

## Comparison: Monorepo vs Submodules

| Aspect | Monorepo (Week/Folders) | Submodules (Separate Repos) |
|--------|-------------------------|------------------------------|
| **Complexity** | Simple | More complex |
| **Branches** | Affect all projects | Per-project branches |
| **History** | Shared history | Separate histories |
| **Cloning** | Get everything | Can clone individually |
| **Best For** | Closely related code | Independent projects |
| **Team Work** | Everyone sees everything | Can have different permissions |
| **Your Use Case** | Learning/bootcamp | Production teams |

---

## Recommendation for Your Bootcamp

### Use Monorepo (Original Approach) If:
- ✅ You're the only one working on it
- ✅ Projects are learning exercises
- ✅ You want simplicity
- ✅ You don't mind branches affecting all projects

### Use Submodules If:
- ✅ You want to practice advanced Git
- ✅ Projects are truly independent
- ✅ You might want to show individual projects in interviews
- ✅ Different projects might have different collaborators
- ✅ You want experience with real-world team workflows

---

## Summary

**With Submodules:**
- Each project = separate repository
- Parent repo = container that tracks specific commits of each project
- Can work on projects completely independently
- Branches in one project don't affect others
- More realistic for real-world team scenarios
- Slightly more complex but more powerful

**Key Takeaway**: Submodules give you true independence between projects while still organizing them under one umbrella repository.

---

**Created by:** Kanishka Mahanama  
**Purpose:** Understanding Git Submodules for Bootcamp Projects  
**Date:** February 2026

---

*Remember: Submodules are powerful but add complexity. Start simple, then graduate to submodules when you need the independence they provide!*
