# Complete Git Tutorial for Beginners

## Table of Contents
1. [What is Git?](#what-is-git)
2. [Why Do We Use Git?](#why-do-we-use-git)
3. [Version Control Systems](#version-control-systems)
4. [Account Creation on GitHub](#account-creation-on-github)
5. [Local Git Setup](#local-git-setup)
6. [Understanding Git Workflow](#understanding-git-workflow)
7. [Git Repositories](#git-repositories)
8. [Git Clone](#git-clone)
9. [Git Add](#git-add)
10. [Git Commit](#git-commit)
11. [Git Push](#git-push)
12. [Git Pull](#git-pull)
13. [Branches and Branch Policy](#branches-and-branch-policy)
14. [Merge and Conflicts](#merge-and-conflicts)
15. [Additional Important Concepts](#additional-important-concepts)
16. [Best Practices](#best-practices)
17. [Common Mistakes and Solutions](#common-mistakes-and-solutions)
18. [Git Commands Cheat Sheet](#git-commands-cheat-sheet)

---

## 1. What is Git?

### Simple Definition
Git is a **version control system** that helps you track changes in your files over time. Think of it as a sophisticated "save game" feature for your documents and code.

### Real-Life Analogy
Imagine you're writing a novel:
- **Without Git**: You save your document as "Novel.doc", then "Novel_v2.doc", "Novel_final.doc", "Novel_final_FINAL.doc", "Novel_final_FINAL_v2.doc"... Sound familiar?
- **With Git**: You have one document, but Git remembers every change you've ever made. You can go back to any previous version, see what changed when, and even work on different chapters simultaneously without confusion.

### Technical Definition
Git is a distributed version control system created by Linus Torvalds in 2005. It allows multiple people to work on the same project without overwriting each other's changes, maintains a complete history of all changes, and enables experimentation through branching.

### Key Characteristics:
- **Distributed**: Every user has a complete copy of the project history
- **Fast**: Most operations are performed locally
- **Secure**: Uses SHA-1 hashing to ensure data integrity
- **Free and Open Source**: Available for everyone to use

---

## 2. Why Do We Use Git?

### Problem Git Solves

#### Without Git - The Chaos:
```
Project_Folder/
├── website_backup_jan.html
├── website_backup_feb.html
├── website_john_changes.html
├── website_sarah_edits.html
├── website_FINAL.html
├── website_FINAL_FINAL.html
└── website_FINAL_USE_THIS_ONE.html
```

#### With Git - The Order:
```
Project_Folder/
└── website.html (Git tracks all versions internally)
```

### Benefits of Using Git:

#### 1. **Version History**
- Track who changed what, when, and why
- Revert to any previous version if something breaks
- Compare changes between versions

**Real Example**: You accidentally delete 100 lines of important code. With Git, you can recover it in seconds.

#### 2. **Collaboration**
- Multiple people can work on the same project simultaneously
- Merge everyone's work intelligently
- See who contributed what

**Real Example**: A team of 10 developers working on Facebook's codebase without stepping on each other's toes.

#### 3. **Backup**
- Your code exists in multiple places (your computer + GitHub/GitLab)
- If your laptop dies, your work is safe

**Real Example**: Your computer crashes the night before project submission. With Git + GitHub, you can clone your project on any computer and continue.

#### 4. **Experimentation**
- Try new features without breaking the working version
- Create "branches" for experiments
- Merge successful experiments, discard failed ones

**Real Example**: Instagram wants to test a new filter feature without affecting the current app. They create a branch, develop the feature, and merge it only when ready.

#### 5. **Documentation**
- Every change includes a message explaining why it was made
- Creates a narrative of your project's evolution

---

## 3. Version Control Systems

### What is Version Control?

Version control is a system that records changes to files over time so you can recall specific versions later.

### Types of Version Control Systems:

#### 1. **Local Version Control**
- Keeps version database on your computer only
- Example: Time Machine on Mac
- Problem: Can't collaborate, single point of failure

#### 2. **Centralized Version Control (CVCS)**
- Single server contains all versioned files
- Examples: SVN, Perforce
- Problem: Server down = no work, single point of failure

#### 3. **Distributed Version Control (DVCS)**
- Every user has complete repository copy
- Examples: Git, Mercurial
- Advantage: Work offline, multiple backups, faster

### Git as a Distributed System:

```
     GitHub (Remote Repository)
            ↓↑
    ┌───────────────┐
    │               │
    ↓               ↓
Developer A     Developer B
(Full Copy)     (Full Copy)
```

Each developer has the entire project history, not just the latest version.

---

## 4. Account Creation on GitHub

### What is GitHub?

GitHub is a web-based platform that hosts Git repositories online. Think of Git as the technology and GitHub as the social network for code.

### Analogy:
- **Git** = Email technology
- **GitHub** = Gmail service

### Steps to Create a GitHub Account:

#### Step 1: Navigate to GitHub
1. Open your web browser
2. Go to https://github.com
3. Click "Sign up" button (usually top-right corner)

#### Step 2: Enter Your Details
```
Username: [Choose wisely - this will be your identity]
         Example: johnsmith or j-smith-dev
         Avoid: coolguy123, superman99

Email: [Use a professional email]
       Good: john.smith@email.com
       Avoid: partyanimal@email.com

Password: [Make it strong]
          Include: uppercase, lowercase, numbers, symbols
          Minimum 15 characters or use a passphrase
```

#### Step 3: Verify Your Account
- Solve the puzzle to prove you're human
- Click "Create account"

#### Step 4: Verify Email
- Check your email inbox
- Click the verification link GitHub sends
- Your account is now active!

#### Step 5: Choose a Plan
- Select "Free" plan (perfect for learning and most projects)
- You get unlimited public and private repositories

#### Step 6: Personalize Your Profile
- Add a profile picture (professional photo recommended)
- Write a bio describing yourself
- Add your location and website if applicable

### GitHub Profile Best Practices:
- Use your real name for professional credibility
- Choose a username you won't be embarrassed about in job interviews
- Keep the same username across platforms (LinkedIn, Twitter, etc.)
- Enable two-factor authentication for security

---

## 5. Local Git Setup

### Installing Git on Windows

#### Method 1: Git for Windows (Recommended)
1. Visit https://git-scm.com/download/win
2. Download the installer
3. Run the installer with these recommended settings:
   - **Editor**: Choose your preferred (VS Code, Notepad++, etc.)
   - **PATH environment**: "Git from the command line and also from 3rd-party software"
   - **Line ending conversions**: "Checkout Windows-style, commit Unix-style"
   - **Terminal emulator**: "Use MinTTY"
   - Leave other options as default

4. Verify installation:
   - Open Command Prompt or PowerShell
   - Type: `git --version`
   - You should see: `git version 2.xx.x`

#### Method 2: Using Package Managers
- **With Chocolatey**: `choco install git`
- **With Winget**: `winget install --id Git.Git`

### Installing Git on Mac

#### Method 1: Xcode Command Line Tools (Easiest)
1. Open Terminal (Spotlight search → "Terminal")
2. Type: `git --version`
3. If Git isn't installed, macOS will prompt you to install Xcode Command Line Tools
4. Click "Install" and wait for completion

#### Method 2: Homebrew (Recommended for developers)
1. Install Homebrew if you haven't:
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
2. Install Git:
   ```bash
   brew install git
   ```

#### Method 3: Official Installer
1. Visit https://git-scm.com/download/mac
2. Download and run the installer
3. Follow the installation wizard

### Initial Git Configuration

After installation, configure Git with your identity:

```bash
# Set your name (use your real name)
git config --global user.name "John Smith"

# Set your email (use the same email as GitHub)
git config --global user.email "john.smith@email.com"

# Set default branch name to 'main'
git config --global init.defaultBranch main

# Set default editor (optional)
git config --global core.editor "code --wait"  # For VS Code
# OR
git config --global core.editor "nano"  # For nano (simple)

# Enable colors in Git output (makes it easier to read)
git config --global color.ui auto

# View all configurations
git config --list
```

---

## 6. Understanding Git Workflow

### The Three States of Git

Git has three main states where your files can reside:

```
Working Directory ──→ Staging Area ──→ Git Repository
   (Modified)          (Staged)         (Committed)
       ↓                   ↓                 ↓
   Your files         Ready to save     Permanently saved
```

#### Real-Life Analogy: Online Shopping
1. **Working Directory** = Browsing products (making changes)
2. **Staging Area** = Shopping cart (selecting what to buy)
3. **Repository** = Purchased items (confirmed and saved)

### Basic Git Workflow:

1. **Modify** files in your working directory
2. **Stage** the changes you want to include in the next commit
3. **Commit** to save the staged changes permanently
4. **Push** to share with others (if using remote repository)

---

## 7. Git Repositories

### What is a Repository?

A repository (or "repo") is a storage location for your project. It contains all your project files and the entire revision history.

### Types of Repositories:

#### 1. **Local Repository**
- Exists on your computer
- Contains complete project history
- Can work offline

#### 2. **Remote Repository**
- Exists on a server (GitHub, GitLab, etc.)
- Allows collaboration
- Serves as backup

### Creating a New Repository

#### Method 1: Start Locally
```bash
# Navigate to your project folder
cd /path/to/your/project

# Initialize Git repository
git init

# You'll see: Initialized empty Git repository in /path/to/your/project/.git/
```

#### Method 2: Start on GitHub
1. Log into GitHub
2. Click "+" icon → "New repository"
3. Fill in details:
   - Repository name: my-first-project
   - Description: Learning Git basics
   - Public/Private: Choose based on needs
   - Initialize with README: Check this for beginners
4. Click "Create repository"

### Repository Structure
```
my-project/
├── .git/           (Hidden folder containing Git data)
│   ├── config      (Repository configuration)
│   ├── HEAD        (Points to current branch)
│   ├── objects/    (All your commits and files)
│   └── refs/       (Branches and tags)
├── README.md       (Project description)
├── index.html      (Your project files)
└── style.css       (Your project files)
```

---

## 8. Git Clone

### What is Git Clone?

Git clone creates a copy of an existing repository from a remote location (like GitHub) to your local machine.

### Analogy:
It's like downloading a complete project folder from the cloud to your computer, including all its history.

### How to Clone:

#### Step 1: Get the Repository URL
1. Go to the GitHub repository
2. Click green "Code" button
3. Copy the URL (HTTPS recommended for beginners)

Example URL: `https://github.com/username/repository-name.git`

#### Step 2: Clone the Repository
```bash
# Navigate to where you want the project
cd ~/Documents/Projects

# Clone the repository
git clone https://github.com/username/repository-name.git

# This creates a new folder with the repository name
# Navigate into it
cd repository-name
```

### Clone vs Download ZIP:

| Aspect | Git Clone | Download ZIP |
|--------|-----------|--------------|
| History | Complete history included | Only current version |
| Updates | Can pull updates easily | Must re-download entirely |
| Contribution | Can push changes back | Cannot contribute back |
| Size | Larger (includes history) | Smaller (current files only) |

### Advanced Clone Options:

```bash
# Clone with a different folder name
git clone https://github.com/user/repo.git my-custom-name

# Clone only the latest commit (shallow clone)
git clone --depth 1 https://github.com/user/repo.git

# Clone a specific branch
git clone -b branch-name https://github.com/user/repo.git
```

---

## 9. Git Add

### What is Git Add?

Git add moves changes from your working directory to the staging area. It's like selecting which changes you want to save in your next commit.

### Analogy:
Imagine packing for a trip:
- **Working Directory** = All clothes in your closet
- **Git Add** = Putting clothes in your suitcase
- **Git Commit** = Closing and locking the suitcase

### Basic Git Add Commands:

```bash
# Add a specific file
git add filename.txt

# Add multiple specific files
git add file1.txt file2.txt file3.txt

# Add all files in current directory
git add .

# Add all changes in entire repository
git add -A
# OR
git add --all

# Add all modified and deleted files (not new files)
git add -u

# Add files interactively (choose what to add)
git add -i
```

### Real-World Examples:

#### Example 1: Adding a New Feature
```bash
# You created a new login page
git add login.html
git add login.css
git add login.js

# Or add all at once
git add login.*
```

#### Example 2: Selective Adding
```bash
# You changed 5 files but only want to commit 2
git add header.html
git add navigation.css
# The other 3 files remain unstaged
```

### Checking What's Staged:

```bash
# See status of files
git status

# Output will show:
# - Green text: Staged files (ready to commit)
# - Red text: Unstaged changes (not ready to commit)
```

### Unstaging Files:

```bash
# Remove file from staging area (keep changes)
git restore --staged filename.txt
# OR (older method)
git reset HEAD filename.txt

# Remove all files from staging area
git restore --staged .
```

---

## 10. Git Commit

### What is Git Commit?

A commit is a snapshot of your project at a specific point in time. It permanently saves the changes that are in your staging area.

### Analogy:
Think of commits like:
- **Save points in a video game**: You can return to any save point
- **Chapters in a book**: Each commit tells part of your project's story
- **Receipts for purchases**: Proof of what changed and when

### Basic Commit Commands:

```bash
# Commit with a message
git commit -m "Add login functionality"

# Commit with a detailed message
git commit -m "Add login functionality" -m "- Added username/password fields
- Implemented validation
- Connected to authentication API"

# Open editor for longer commit message
git commit

# Add all modified files and commit (skip staging)
git commit -am "Update homepage content"
```

### Writing Good Commit Messages:

#### The Golden Rules:
1. **Be Clear and Concise**: Others (including future you) should understand what changed
2. **Use Present Tense**: "Add feature" not "Added feature"
3. **Explain Why, Not Just What**: Context is valuable

#### Good vs Bad Commit Messages:

**❌ Bad Examples:**
- "Fixed stuff"
- "asdfasdf"
- "Latest changes"
- "Work from Tuesday"
- "."

**✅ Good Examples:**
- "Add email validation to registration form"
- "Fix navigation menu collapse on mobile devices"
- "Update README with installation instructions"
- "Remove deprecated API endpoints from user service"

#### Commit Message Format:
```
<type>: <subject> (50 characters or less)

<body> (Optional, explain why and what in detail)

<footer> (Optional, reference issues, breaking changes)
```

**Example:**
```
feat: Add password strength indicator

Added a visual indicator that shows password strength as users type.
Uses regex patterns to check for uppercase, lowercase, numbers, and
special characters. Changes color from red to green based on strength.

Closes #123
```

### Viewing Commit History:

```bash
# View commit history
git log

# One line per commit
git log --oneline

# With graph for branches
git log --graph --oneline --all

# Show last 5 commits
git log -5

# Show commits by author
git log --author="John Smith"

# Show commits since date
git log --since="2024-01-01"
```

### Amending Commits:

```bash
# Change the last commit message
git commit --amend -m "New message"

# Add forgotten files to last commit
git add forgotten-file.txt
git commit --amend --no-edit
```

---

## 11. Git Push

### What is Git Push?

Git push uploads your local commits to a remote repository (like GitHub). It's how you share your work with others.

### Analogy:
- **Local commits** = Saving documents on your computer
- **Git push** = Uploading those documents to Google Drive
- Now others can see and download your work

### Basic Push Commands:

```bash
# Push to remote repository
git push

# Push to specific remote and branch
git push origin main

# Push and set upstream (first time pushing a branch)
git push -u origin branch-name
# After this, just 'git push' will work

# Force push (DANGEROUS - overwrites remote)
git push --force
# OR
git push -f
```

### First Time Push Setup:

```bash
# 1. Add remote repository (if not cloned)
git remote add origin https://github.com/username/repo.git

# 2. Verify remote is added
git remote -v

# 3. Push with upstream set
git push -u origin main
```

### Common Push Scenarios:

#### Scenario 1: Simple Push
```bash
# After making commits locally
git push
# Your commits are now on GitHub!
```

#### Scenario 2: Push Rejected
```bash
# If someone else pushed changes before you
git push
# Error: rejected because remote contains work you don't have

# Solution:
git pull  # Get their changes
git push  # Now push your changes
```

#### Scenario 3: Pushing New Branch
```bash
# Create and switch to new branch
git checkout -b new-feature

# Make changes and commit
git add .
git commit -m "Add new feature"

# Push new branch to remote
git push -u origin new-feature
```

### Push Best Practices:
1. **Pull before push**: Always sync with remote first
2. **Commit related changes together**: Don't mix unrelated changes
3. **Push frequently**: Don't wait weeks to share your work
4. **Never force push on shared branches**: You might delete others' work

---

## 12. Git Pull

### What is Git Pull?

Git pull downloads changes from a remote repository and immediately merges them into your current branch.

### Analogy:
It's like syncing your phone with the cloud - you get all the latest updates that others have uploaded.

### Basic Pull Commands:

```bash
# Pull from remote repository
git pull

# Pull from specific remote and branch
git pull origin main

# Pull and rebase instead of merge
git pull --rebase
```

### Pull vs Fetch:

```bash
# git pull = git fetch + git merge

# Fetch only (downloads but doesn't merge)
git fetch
# You can review changes before merging
git merge origin/main

# Pull (downloads and merges immediately)
git pull
```

### Common Pull Scenarios:

#### Scenario 1: Clean Pull
```bash
# No local changes, just getting updates
git pull
# Successfully updates your local repository
```

#### Scenario 2: Pull with Local Changes
```bash
# You have uncommitted changes
git pull
# Error: Your local changes would be overwritten

# Solution 1: Commit your changes first
git add .
git commit -m "My local changes"
git pull

# Solution 2: Stash changes temporarily
git stash
git pull
git stash pop
```

#### Scenario 3: Merge Conflicts During Pull
```bash
git pull
# CONFLICT: Merge conflict in filename.txt

# Fix conflicts manually, then:
git add filename.txt
git commit -m "Resolve merge conflicts"
```

---

## 13. Branches and Branch Policy

### What are Branches?

Branches allow you to develop features, fix bugs, or experiment in isolated environments without affecting the main codebase.

### Analogy:
Imagine writing a book:
- **Main branch** = Published book
- **Feature branches** = Draft chapters you're working on
- You can write multiple chapters simultaneously
- Only merge chapters into the book when they're ready

### Visual Representation:
```
main:     A---B---C---F---G
               \         /
feature:        D---E---/
```

### Basic Branch Commands:

```bash
# List all branches
git branch

# List all branches (including remote)
git branch -a

# Create new branch
git branch feature-name

# Switch to branch
git checkout feature-name
# OR (newer command)
git switch feature-name

# Create and switch to new branch
git checkout -b feature-name
# OR
git switch -c feature-name

# Delete branch
git branch -d feature-name  # Safe delete
git branch -D feature-name  # Force delete

# Rename branch
git branch -m old-name new-name
```

### Common Branching Strategies:

#### 1. **Git Flow**
```
main (production)
  ├── develop (development)
  │     ├── feature/login
  │     ├── feature/payment
  │     └── feature/search
  ├── hotfix/critical-bug
  └── release/v1.0
```

**Rules:**
- `main`: Always stable, production-ready
- `develop`: Integration branch for features
- `feature/*`: New features
- `hotfix/*`: Emergency fixes
- `release/*`: Prepare for production

#### 2. **GitHub Flow (Simplified)**
```
main
  ├── feature-1
  ├── feature-2
  └── bugfix-1
```

**Rules:**
- `main`: Always deployable
- Feature branches: Short-lived, specific purpose
- Deploy from feature branch, merge after success

#### 3. **GitLab Flow**
```
main
  ├── feature-branches
  ├── pre-production
  └── production
```

### Branch Policies (GitHub/GitLab):

#### Protected Branches:
```yaml
Main Branch Protection Rules:
- Require pull request reviews (2 approvals)
- Dismiss stale reviews when new commits pushed
- Require status checks to pass
- Require branches to be up to date
- Include administrators
- Prevent force pushes
- Prevent deletions
```

#### Branch Naming Conventions:
```bash
# Features
feature/user-authentication
feature/payment-integration

# Bugfixes
bugfix/login-error
bugfix/cart-calculation

# Hotfixes
hotfix/security-patch
hotfix/critical-payment-bug

# Releases
release/v1.0.0
release/2024-q1
```

### Working with Branches - Real Example:

```bash
# You're working on main branch
git checkout main

# Create feature branch for new navbar
git checkout -b feature/responsive-navbar

# Make changes
echo "/* Navbar CSS */" >> style.css
git add style.css
git commit -m "Add responsive navbar styles"

# Push branch to remote
git push -u origin feature/responsive-navbar

# Create Pull Request on GitHub
# After review and approval, merge to main

# Clean up local branch
git checkout main
git pull
git branch -d feature/responsive-navbar
```

---

## 14. Merge and Conflicts

### What is Merging?

Merging combines changes from different branches into one branch.

### Types of Merges:

#### 1. **Fast-Forward Merge**
When there are no divergent commits:
```
Before:
main:     A---B
               \
feature:        C---D

After:
main:     A---B---C---D
```

```bash
git checkout main
git merge feature
```

#### 2. **Three-Way Merge**
When branches have diverged:
```
Before:
main:     A---B---E
               \
feature:        C---D

After:
main:     A---B---E---F (F is merge commit)
               \     /
feature:        C---D
```

#### 3. **Squash Merge**
Combines all commits into one:
```bash
git merge --squash feature
git commit -m "Add complete feature"
```

### What are Merge Conflicts?

Conflicts occur when Git can't automatically merge changes because the same lines were modified in different ways.

### Conflict Example:

#### File on main branch:
```html
<header>
  <h1>Welcome</h1>
</header>
```

#### File on feature branch:
```html
<header>
  <h1>Welcome to Our Site</h1>
</header>
```

#### During merge, Git shows:
```html
<header>
<<<<<<< HEAD
  <h1>Welcome</h1>
=======
  <h1>Welcome to Our Site</h1>
>>>>>>> feature
</header>
```

### Resolving Conflicts:

#### Step-by-Step Process:

1. **Attempt to merge:**
```bash
git checkout main
git merge feature
# CONFLICT message appears
```

2. **Check conflict status:**
```bash
git status
# Shows conflicted files in red
```

3. **Open conflicted file:**
```
<<<<<<< HEAD
Current branch version
=======
Incoming branch version
>>>>>>> feature
```

4. **Resolve manually:**
   - Delete the conflict markers
   - Keep the version you want (or combine both)
   - Save the file

5. **Mark as resolved:**
```bash
git add conflicted-file.txt
```

6. **Complete the merge:**
```bash
git commit -m "Merge feature branch and resolve conflicts"
```

### Conflict Resolution Strategies:

#### Strategy 1: Accept Current (Ours)
```bash
git checkout --ours filename.txt
git add filename.txt
```

#### Strategy 2: Accept Incoming (Theirs)
```bash
git checkout --theirs filename.txt
git add filename.txt
```

#### Strategy 3: Manual Resolution
Edit the file manually to combine both changes appropriately.

### Preventing Conflicts:

1. **Communicate with team**: Discuss who's working on what
2. **Pull frequently**: Stay updated with remote changes
3. **Keep branches short-lived**: Merge feature branches quickly
4. **Make small, focused commits**: Easier to resolve conflicts
5. **Use proper branching strategy**: Avoid working on same files

---

## 15. Additional Important Concepts

### 1. Git Stash

Save uncommitted changes temporarily:

```bash
# Save current changes
git stash

# Save with description
git stash save "Work in progress on login"

# List stashes
git stash list

# Apply most recent stash
git stash apply

# Apply and remove stash
git stash pop

# Apply specific stash
git stash apply stash@{2}

# Delete all stashes
git stash clear
```

**Real Use Case**: Your boss asks you to fix a critical bug immediately, but you're in the middle of a feature:
```bash
git stash           # Save current work
git checkout main   # Switch to main
# Fix bug...
git commit -m "Fix critical bug"
git checkout feature-branch
git stash pop       # Resume your work
```

### 2. Git Reset

Undo commits (use carefully!):

```bash
# Soft reset (keeps changes staged)
git reset --soft HEAD~1

# Mixed reset (keeps changes unstaged) - Default
git reset HEAD~1

# Hard reset (discards changes) - DANGEROUS
git reset --hard HEAD~1

# Reset to specific commit
git reset --hard abc123
```

### 3. Git Revert

Create a new commit that undoes a previous commit:

```bash
# Revert last commit
git revert HEAD

# Revert specific commit
git revert abc123

# Revert without creating commit immediately
git revert -n HEAD
```

### 4. Git Cherry-pick

Apply specific commits from one branch to another:

```bash
# Apply commit from another branch
git cherry-pick abc123

# Apply multiple commits
git cherry-pick abc123 def456
```

### 5. .gitignore File

Specify files Git should ignore:

```bash
# .gitignore example
# Dependencies
node_modules/
vendor/

# Build outputs
dist/
build/
*.exe
*.dll

# Environment files
.env
.env.local

# IDE files
.vscode/
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Temporary files
*.tmp
temp/
```

### 6. Git Tags

Mark specific points in history (releases):

```bash
# Create lightweight tag
git tag v1.0.0

# Create annotated tag
git tag -a v1.0.0 -m "First release"

# List tags
git tag

# Push tags
git push --tags

# Checkout specific tag
git checkout v1.0.0
```

### 7. Git Rebase

Alternative to merge, creates linear history:

```bash
# Rebase current branch onto main
git rebase main

# Interactive rebase (edit history)
git rebase -i HEAD~3

# Continue after resolving conflicts
git rebase --continue

# Abort rebase
git rebase --abort
```

### 8. Git Blame

See who changed what and when:

```bash
# Show who modified each line
git blame filename.txt

# Show blame for specific lines
git blame -L 10,20 filename.txt
```

### 9. Git Diff

Compare changes:

```bash
# Show unstaged changes
git diff

# Show staged changes
git diff --staged

# Compare branches
git diff main feature-branch

# Compare commits
git diff abc123 def456
```

### 10. Git Remote

Manage remote repositories:

```bash
# List remotes
git remote -v

# Add remote
git remote add origin https://github.com/user/repo.git

# Remove remote
git remote remove origin

# Rename remote
git remote rename origin upstream

# Show remote info
git remote show origin
```

---

## 16. Best Practices

### 1. Commit Best Practices

✅ **DO:**
- Commit early and often
- Write meaningful commit messages
- Make atomic commits (one logical change per commit)
- Test before committing
- Review changes before committing (`git diff`)

❌ **DON'T:**
- Commit generated files
- Commit sensitive information (passwords, API keys)
- Mix formatting changes with functional changes
- Commit broken code to main branch
- Use generic messages like "fix" or "update"

### 2. Branching Best Practices

✅ **DO:**
- Create branches for new features/fixes
- Keep branches short-lived
- Delete branches after merging
- Use descriptive branch names
- Keep main branch stable

❌ **DON'T:**
- Work directly on main branch
- Keep branches open for months
- Create branches from outdated main
- Use unclear names like "test" or "temp"

### 3. Collaboration Best Practices

✅ **DO:**
- Pull before starting work
- Communicate with team about major changes
- Review others' pull requests
- Document your code
- Follow team conventions

❌ **DON'T:**
- Force push to shared branches
- Merge without review
- Ignore CI/CD failures
- Work in isolation for too long
- Change agreed conventions without discussion

### 4. Security Best Practices

✅ **DO:**
- Use SSH keys or tokens, not passwords
- Keep repositories private when needed
- Use .gitignore for sensitive files
- Rotate credentials if exposed
- Enable 2FA on GitHub

❌ **DON'T:**
- Commit credentials or API keys
- Share access tokens
- Ignore security warnings
- Use weak passwords
- Trust unknown repositories

---

## 17. Common Mistakes and Solutions

### Mistake 1: Committed to Wrong Branch
```bash
# Solution: Move commit to correct branch
git checkout correct-branch
git cherry-pick commit-hash
git checkout wrong-branch
git reset --hard HEAD~1
```

### Mistake 2: Forgot to Add Files to Commit
```bash
# Solution: Amend the commit
git add forgotten-file.txt
git commit --amend --no-edit
```

### Mistake 3: Wrong Commit Message
```bash
# Solution: Amend message
git commit --amend -m "Correct message"
```

### Mistake 4: Committed Sensitive Data
```bash
# Solution: Remove from history (if not pushed)
git reset --hard HEAD~1

# If already pushed, you need more complex solutions
# Consider using git filter-branch or BFG Repo-Cleaner
# And immediately change the exposed credentials!
```

### Mistake 5: Accidentally Deleted Branch
```bash
# Solution: Recover using reflog
git reflog
# Find the commit hash
git checkout -b recovered-branch commit-hash
```

### Mistake 6: Merge Conflicts Seem Impossible
```bash
# Solution: Start fresh
git merge --abort
# OR
git rebase --abort

# Try different strategy
git pull --rebase
```

### Mistake 7: Repository is Messy
```bash
# Solution: Clean up
git gc                  # Garbage collection
git prune              # Remove unreachable objects
git clean -fd          # Remove untracked files/directories
```

---

## 18. Git Commands Cheat Sheet

### Setup & Configuration
```bash
git --version                                 # Check Git version
git config --global user.name "Name"         # Set username
git config --global user.email "email"       # Set email
git config --list                            # View all settings
git config --global init.defaultBranch main  # Set default branch name
```

### Creating & Cloning Repositories
```bash
git init                                      # Initialize new repo
git clone <url>                               # Clone remote repo
git clone <url> <dir-name>                    # Clone with custom name
```

### Basic Workflow
```bash
git status                                    # Check status
git add <file>                                # Stage specific file
git add .                                     # Stage all files
git commit -m "message"                       # Commit with message
git commit -am "message"                      # Add and commit (tracked files only)
git push                                      # Push to remote
git pull                                      # Pull from remote
git fetch                                     # Fetch without merging
```

### Branching & Merging
```bash
git branch                                    # List local branches
git branch -a                                 # List all branches
git branch <name>                             # Create branch
git checkout <branch>                         # Switch branch
git checkout -b <branch>                      # Create and switch
git switch <branch>                           # Switch branch (new way)
git switch -c <branch>                        # Create and switch (new way)
git merge <branch>                            # Merge branch
git branch -d <branch>                        # Delete branch (safe)
git branch -D <branch>                        # Delete branch (force)
git push origin --delete <branch>             # Delete remote branch
```

### Viewing History & Differences
```bash
git log                                       # View commit history
git log --oneline                             # Condensed log
git log --graph --all                         # Visual branch history
git log -n 5                                  # Last 5 commits
git log --author="Name"                       # Commits by author
git log --since="2024-01-01"                  # Commits since date
git diff                                      # Show unstaged changes
git diff --staged                             # Show staged changes
git diff <branch1> <branch2>                  # Compare branches
git blame <file>                              # Show who changed what
git show <commit>                             # Show commit details
```

### Undoing Changes
```bash
git restore <file>                            # Discard changes in working directory
git restore --staged <file>                   # Unstage file
git reset HEAD~1                              # Undo last commit (keep changes)
git reset --soft HEAD~1                       # Undo commit (keep staged)
git reset --hard HEAD~1                       # Undo commit (discard changes)
git revert <commit>                           # Create new commit that undoes
git clean -fd                                 # Remove untracked files/dirs
```

### Stashing
```bash
git stash                                     # Stash changes
git stash save "description"                  # Stash with message
git stash list                                # List stashes
git stash pop                                 # Apply and remove stash
git stash apply                               # Apply stash (keep in list)
git stash drop                                # Delete latest stash
git stash clear                               # Delete all stashes
```

### Remote Repositories
```bash
git remote -v                                 # View remotes
git remote add <name> <url>                   # Add remote
git remote remove <name>                      # Remove remote
git remote rename <old> <new>                 # Rename remote
git push -u origin <branch>                   # Push and set upstream
git push --force                              # Force push (careful!)
git pull --rebase                             # Pull with rebase
```

### Tags
```bash
git tag                                       # List tags
git tag <name>                                # Create lightweight tag
git tag -a <name> -m "message"                # Create annotated tag
git push --tags                               # Push all tags
git push origin <tag>                         # Push specific tag
git tag -d <tag>                              # Delete local tag
git push origin --delete <tag>                # Delete remote tag
```

### Advanced Operations
```bash
git cherry-pick <commit>                      # Apply specific commit
git rebase <branch>                           # Rebase onto branch
git rebase -i HEAD~3                          # Interactive rebase
git bisect start                              # Start binary search for bug
git reflog                                    # View reference log
git gc                                        # Garbage collection
git fsck                                      # File system check
```

### Helpful Aliases (Add to ~/.gitconfig)
```bash
[alias]
    st = status
    co = checkout
    br = branch
    cm = commit -m
    unstage = restore --staged
    last = log -1 HEAD
    visual = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --all
    undo = reset HEAD~1
    amend = commit --amend --no-edit
```

### Emergency Commands
```bash
# Abort ongoing operation
git merge --abort                             # Abort merge
git rebase --abort                            # Abort rebase
git cherry-pick --abort                       # Abort cherry-pick

# Recovery
git reflog                                    # Find lost commits
git checkout <commit-hash>                    # Recover specific commit
git reset --hard origin/main                  # Reset to remote state

# Fix mistakes
git update-ref -d HEAD                        # Remove all commits (careful!)
git filter-branch --tree-filter 'rm -f <file>' HEAD  # Remove file from history
```

### Common Workflows

#### Start New Feature
```bash
git checkout main
git pull
git checkout -b feature/new-feature
# Make changes...
git add .
git commit -m "Add new feature"
git push -u origin feature/new-feature
# Create pull request on GitHub
```

#### Fix Bug in Production
```bash
git checkout main
git pull
git checkout -b hotfix/bug-fix
# Fix bug...
git add .
git commit -m "Fix critical bug"
git push -u origin hotfix/bug-fix
# Create pull request, merge quickly
git checkout main
git pull
```

#### Update Feature Branch with Latest Main
```bash
git checkout main
git pull
git checkout feature-branch
git merge main
# OR
git rebase main
```

#### Contribute to Open Source
```bash
# Fork on GitHub first, then:
git clone <your-fork-url>
git remote add upstream <original-repo-url>
git checkout -b feature
# Make changes...
git commit -m "Add feature"
git push origin feature
# Create pull request on GitHub
```

---

## Conclusion

Congratulations! You now have a comprehensive understanding of Git and GitHub. Remember:

1. **Practice makes perfect**: Create test repositories and experiment
2. **Don't fear mistakes**: Git allows you to undo almost anything
3. **Read error messages**: Git's error messages are usually helpful
4. **Use GUI tools if needed**: Tools like GitHub Desktop, SourceTree, or GitKraken can help
5. **Keep learning**: Git has many advanced features to explore

### Next Steps:
- Create your first repository
- Make your first commit
- Create a pull request
- Contribute to an open-source project
- Explore Git hooks and automation
- Learn about CI/CD with GitHub Actions

### Resources:
- Official Git Documentation: https://git-scm.com/doc
- GitHub Learning Lab: https://lab.github.com/
- Interactive Git Tutorial: https://learngitbranching.js.org/
- Pro Git Book (Free): https://git-scm.com/book

Remember: Every expert was once a beginner. The key is to start using Git in your daily workflow, and you'll become proficient before you know it!

---

**Happy Coding! 🚀**