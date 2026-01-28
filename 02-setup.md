# Module 2: Setting Up Your Environment

[← Previous: Introduction](01-introduction.md) | [Back to Course Overview](../README.md) | [Next: Basic Workflow →](03-basic-workflow.md)

---

## 🎯 Learning Objectives

By the end of this module, you will:

- Install Git on your operating system
- Configure Git with your identity
- Understand RStudio's Git integration
- Create your first Git repository
- Know how to verify your setup is working

---

## 🔧 Part 1: Installing Git

### Windows

1. **Download Git for Windows**
   - Go to: https://git-scm.com/download/win
   - Download will start automatically

2. **Run the installer**
   - Accept the license
   - Use default installation location
   - **Important settings during installation:**

   ```
   ┌─────────────────────────────────────────────────────────┐
   │ Select Components                                       │
   │ ☑ Git Bash Here                    ← Keep checked      │
   │ ☑ Git GUI Here                     ← Keep checked      │
   │ ☑ Associate .git* with default editor                  │
   └─────────────────────────────────────────────────────────┘
   
   ┌─────────────────────────────────────────────────────────┐
   │ Choosing the default editor                             │
   │ ○ Use Vim                                               │
   │ ○ Use Notepad++                                         │
   │ ● Use Visual Studio Code         ← Recommended         │
   │ ○ Use Notepad                                           │
   └─────────────────────────────────────────────────────────┘
   
   ┌─────────────────────────────────────────────────────────┐
   │ Adjusting your PATH environment                         │
   │ ○ Use Git from Git Bash only                           │
   │ ● Git from command line and 3rd party ← Select this    │
   │ ○ Use Git and Unix tools from Command Prompt           │
   └─────────────────────────────────────────────────────────┘
   ```

3. **Verify installation**
   - Open Command Prompt or Git Bash
   - Type: `git --version`
   - You should see: `git version 2.xx.x`

### macOS

**Option 1: Xcode Command Line Tools (Easiest)**

```bash
# Open Terminal and run:
xcode-select --install
```

A dialog will appear asking to install command line developer tools. Click "Install".

**Option 2: Homebrew**

```bash
# If you have Homebrew installed:
brew install git
```

**Option 3: Direct Download**
- Go to: https://git-scm.com/download/mac
- Download and run the installer

**Verify installation:**

```bash
git --version
# Expected: git version 2.xx.x
```

### Linux (Ubuntu/Debian)

```bash
# Update package list
sudo apt update

# Install Git
sudo apt install git

# Verify installation
git --version
```

### Linux (Fedora/RHEL)

```bash
sudo dnf install git
git --version
```

---

## ⚙️ Part 2: Configuring Git

Git needs to know who you are so it can label your commits. This information is public when you push to GitHub.

### Essential Configuration

Open your terminal (or RStudio Terminal) and run these commands:

```bash
# Set your name (use your real name)
git config --global user.name "Your Full Name"

# Set your email (use the same email as your GitHub account)
git config --global user.email "your.email@example.com"

# Set default branch name to 'main' (modern standard)
git config --global init.defaultBranch main

# Set VS Code as default editor (optional, but recommended)
git config --global core.editor "code --wait"
```

**Example for a researcher:**

```bash
git config --global user.name "Naufal Ahmad"
git config --global user.email "naufal@moh.gov.my"
git config --global init.defaultBranch main
```

### Verify Your Configuration

```bash
# View all your settings
git config --list

# View specific settings
git config user.name
git config user.email
```

Expected output:

```
user.name=Naufal Ahmad
user.email=naufal@moh.gov.my
init.defaultbranch=main
```

### Configuration Levels

Git has three configuration levels:

```mermaid
flowchart TB
    subgraph System["System Level"]
        S["--system<br/>All users on computer"]
    end
    
    subgraph Global["Global Level"]
        G["--global<br/>All your repositories"]
    end
    
    subgraph Local["Local Level"]
        L["--local<br/>Current repository only"]
    end
    
    S --> G --> L
    
    style S fill:#ffcccc
    style G fill:#ffffcc
    style L fill:#ccffcc
```

| Level | Scope | Config File Location |
|-------|-------|---------------------|
| `--system` | All users | `/etc/gitconfig` |
| `--global` | Your user account | `~/.gitconfig` |
| `--local` | Single repository | `.git/config` |

For most purposes, `--global` is what you need.

---

## 🖥️ Part 3: RStudio Git Integration

RStudio has excellent built-in Git support. Let's make sure it's configured properly.

### Verify RStudio Can Find Git

1. Open RStudio
2. Go to **Tools → Global Options → Git/SVN**

```
┌─────────────────────────────────────────────────────────────┐
│ Global Options                                              │
│─────────────────────────────────────────────────────────────│
│ General                                                     │
│ Code                                                        │
│ Appearance                                                  │
│ Pane Layout                                                 │
│ Packages                                                    │
│ R Markdown                                                  │
│ Sweave                                                      │
│ Spelling                                                    │
│ Git/SVN  ←── Click here                                    │
│ Publishing                                                  │
│ Terminal                                                    │
└─────────────────────────────────────────────────────────────┘
```

3. Check the settings:

```
┌─────────────────────────────────────────────────────────────┐
│ Git/SVN                                                     │
│─────────────────────────────────────────────────────────────│
│                                                             │
│ ☑ Enable version control interface for RStudio projects    │
│                                                             │
│ Git executable:                                             │
│ ┌─────────────────────────────────────────┐ [Browse...]    │
│ │ /usr/bin/git                            │                │
│ └─────────────────────────────────────────┘                │
│                                                             │
│ SVN executable:                                             │
│ ┌─────────────────────────────────────────┐ [Browse...]    │
│ │ /usr/bin/svn                            │                │
│ └─────────────────────────────────────────┘                │
│                                                             │
│ SSH RSA key:                                                │
│ ┌─────────────────────────────────────────┐ [View...]      │
│ │ ~/.ssh/id_rsa                           │ [Create...]    │
│ └─────────────────────────────────────────┘                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Finding Git Executable Path

If RStudio can't find Git automatically:

**Windows:**
```
C:\Program Files\Git\bin\git.exe
```

**macOS:**
```bash
# Find path in Terminal:
which git
# Usually: /usr/bin/git or /usr/local/bin/git
```

**Linux:**
```bash
which git
# Usually: /usr/bin/git
```

### Restart RStudio

After configuring, restart RStudio to ensure all changes take effect.

---

## 🚀 Part 4: Creating Your First Repository

Let's create a Git repository using RStudio's interface.

### Method 1: New Project with Git (Recommended)

1. **File → New Project**

```
┌─────────────────────────────────────────────────────────────┐
│ New Project Wizard                                          │
│─────────────────────────────────────────────────────────────│
│                                                             │
│   ┌───────────────┐                                        │
│   │ New Directory │  ← Click this                          │
│   └───────────────┘                                        │
│                                                             │
│   ┌───────────────────┐                                    │
│   │ Existing Directory│                                    │
│   └───────────────────┘                                    │
│                                                             │
│   ┌───────────────────┐                                    │
│   │ Version Control   │                                    │
│   └───────────────────┘                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

2. **Select "New Project"**

```
┌─────────────────────────────────────────────────────────────┐
│ Project Type                                                │
│─────────────────────────────────────────────────────────────│
│                                                             │
│   ┌───────────────┐                                        │
│   │ New Project   │  ← Click this                          │
│   └───────────────┘                                        │
│                                                             │
│   ┌───────────────┐                                        │
│   │ R Package     │                                        │
│   └───────────────┘                                        │
│                                                             │
│   ┌───────────────┐                                        │
│   │ Shiny App     │                                        │
│   └───────────────┘                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

3. **Configure the project**

```
┌─────────────────────────────────────────────────────────────┐
│ Create New Project                                          │
│─────────────────────────────────────────────────────────────│
│                                                             │
│ Directory name: my-first-repo                               │
│ ┌─────────────────────────────────────────┐                │
│ │ my-first-repo                           │                │
│ └─────────────────────────────────────────┘                │
│                                                             │
│ Create project as subdirectory of:                          │
│ ┌─────────────────────────────────────────┐ [Browse...]    │
│ │ ~/Documents/R-projects                  │                │
│ └─────────────────────────────────────────┘                │
│                                                             │
│ ☑ Create a git repository  ← CHECK THIS BOX!               │
│ ☐ Use renv with this project                               │
│ ☐ Open in new session                                      │
│                                                             │
│                    [Create Project]                         │
└─────────────────────────────────────────────────────────────┘
```

4. **Success!** You now have a Git repository.

### What RStudio Created

```
my-first-repo/
├── .git/                    ← Git's hidden folder
├── .gitignore               ← Files Git should ignore
├── my-first-repo.Rproj      ← RStudio project file
└── .Rproj.user/             ← RStudio user settings (ignored)
```

### The Git Pane in RStudio

After creating a Git repository, you'll see a new "Git" tab:

```
┌─────────────────────────────────────────────────────────────┐
│ Environment  History  Connections  Build  Git  Tutorial     │
│                                        ↑                    │
│                                   Git tab appears!          │
├─────────────────────────────────────────────────────────────┤
│ ┌────┬────────┬────────────────────────────────────────────┐│
│ │ □  │ Status │ Path                                       ││
│ ├────┼────────┼────────────────────────────────────────────┤│
│ │ ☐  │   ?    │ .gitignore                                ││
│ │ ☐  │   ?    │ my-first-repo.Rproj                       ││
│ └────┴────────┴────────────────────────────────────────────┘│
│                                                             │
│ [Commit] [Pull ↓] [Push ↑] [History] [More ▼]              │
└─────────────────────────────────────────────────────────────┘
```

### Understanding Status Symbols

| Symbol | Meaning | Description |
|--------|---------|-------------|
| `?` | Untracked | New file Git doesn't know about |
| `A` | Added | File staged to be committed |
| `M` | Modified | File has been changed |
| `D` | Deleted | File has been removed |
| `R` | Renamed | File has been renamed |
| `C` | Conflict | Merge conflict needs resolution |

### Method 2: Adding Git to Existing Project

Have an existing R project without Git? Here's how to add it:

**Using Terminal (in RStudio: Tools → Terminal → New Terminal):**

```bash
# Navigate to your project folder
cd ~/Documents/existing-project

# Initialize Git repository
git init
```

**Or using RStudio:**

1. Open the existing project
2. **Tools → Version Control → Project Setup**
3. Select "Git" from the dropdown
4. Click "Yes" when asked to initialize

---

## 🔑 Part 5: Setting Up SSH Keys (Optional but Recommended)

SSH keys let you connect to GitHub without entering your password every time.

### Generate SSH Key

**In RStudio:**
1. **Tools → Global Options → Git/SVN**
2. Click **"Create RSA Key..."**
3. Click **"Create"** (leave passphrase empty for convenience, or add one for security)

**Or in Terminal:**

```bash
# Generate a new SSH key
ssh-keygen -t ed25519 -C "your.email@example.com"

# When prompted:
# - Press Enter to accept default file location
# - Enter a passphrase (optional)
```

### View Your Public Key

**In RStudio:**
1. **Tools → Global Options → Git/SVN**
2. Click **"View public key"**
3. Copy the entire key

**Or in Terminal:**

```bash
# Display your public key
cat ~/.ssh/id_ed25519.pub
# or
cat ~/.ssh/id_rsa.pub
```

The key looks like:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... your.email@example.com
```

### Add Key to GitHub

1. Go to https://github.com/settings/keys
2. Click **"New SSH key"**
3. Give it a title (e.g., "Work Laptop")
4. Paste your public key
5. Click **"Add SSH key"**

### Test Connection

```bash
ssh -T git@github.com
```

Expected response:

```
Hi username! You've successfully authenticated, but GitHub does not 
provide shell access.
```

---

## 🧪 Part 6: Verify Your Setup

Let's make sure everything is working. Complete this checklist:

### Verification Checklist

```bash
# 1. Git is installed
git --version
# ✓ Should show: git version 2.xx.x

# 2. Configuration is set
git config user.name
git config user.email
# ✓ Should show your name and email

# 3. Default branch is 'main'
git config init.defaultBranch
# ✓ Should show: main
```

### In RStudio:

- [ ] Tools → Global Options → Git/SVN shows Git executable
- [ ] You can create a new project with "Create a git repository" checked
- [ ] The Git pane appears in your project

### Quick Test

1. Create a new file in your project:

```r
# Create a simple R script
# File: hello.R

message("Hello, Git!")
x <- 1:10
mean(x)
```

2. Save the file
3. Check the Git pane - you should see `hello.R` with a `?` status
4. **Success!** Git is tracking your project

---

## 🔧 Troubleshooting Common Issues

### "Git is not recognized"

**Windows:** Git is not in your PATH
- Solution: Reinstall Git, selecting "Git from the command line and also from 3rd-party software"

**macOS/Linux:** Git is not installed or not in PATH
```bash
# Check if Git is installed
which git

# If not found, install it
# macOS: xcode-select --install
# Linux: sudo apt install git
```

### "RStudio can't find Git"

1. Find Git's location:
   ```bash
   # macOS/Linux:
   which git
   
   # Windows (in Git Bash):
   where git
   ```

2. In RStudio: Tools → Global Options → Git/SVN
3. Click Browse and navigate to the Git executable

### "Permission denied (publickey)"

Your SSH key isn't set up correctly:

1. Check if you have a key:
   ```bash
   ls -la ~/.ssh
   ```

2. If no key exists, create one:
   ```bash
   ssh-keygen -t ed25519 -C "your.email@example.com"
   ```

3. Add the key to GitHub (see Part 5)

### "fatal: not a git repository"

You're not in a Git repository. Either:
- Navigate to your project folder: `cd path/to/project`
- Initialize Git: `git init`

---

## 📋 Configuration Summary

Here's a complete configuration script you can run:

```bash
# Essential Git configuration for R researchers

# Identity
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Default branch name
git config --global init.defaultBranch main

# Better diff for R files
git config --global diff.tool "rstudio"

# Line endings (important for cross-platform work)
# Windows:
git config --global core.autocrlf true
# macOS/Linux:
git config --global core.autocrlf input

# Color output
git config --global color.ui auto

# Default editor (choose one)
git config --global core.editor "code --wait"      # VS Code
# git config --global core.editor "nano"           # Nano
# git config --global core.editor "vim"            # Vim

# Helpful aliases (shortcuts)
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --all"
```

---

## ✅ Knowledge Check

Before moving on, make sure you can:

1. ✅ Run `git --version` and see a version number
2. ✅ Run `git config user.name` and see your name
3. ✅ Create a new RStudio project with Git enabled
4. ✅ See the Git pane in RStudio
5. ✅ Understand the status symbols (?, A, M, D)

---

## 🎯 Summary

| Task | Command/Action |
|------|----------------|
| Install Git | Download from git-scm.com |
| Configure name | `git config --global user.name "Name"` |
| Configure email | `git config --global user.email "email"` |
| Set default branch | `git config --global init.defaultBranch main` |
| View config | `git config --list` |
| Create repo (RStudio) | New Project → Check "Create git repository" |
| Create repo (Terminal) | `git init` |

---

## 🚀 What's Next?

Your environment is ready! In the next module, we'll:

- Learn the basic Git workflow
- Make our first commits
- Understand how to track changes
- View project history

---

[← Previous: Introduction](01-introduction.md) | [Back to Course Overview](../README.md) | [Next: Basic Workflow →](03-basic-workflow.md)
