# Module 6: Remote Repositories - Your Research in the Cloud

[← Previous: Branching](05-branching.md) | [Back to Course Overview](../README.md) | [Next: Collaboration →](07-collaboration.md)

---

## 🎯 Learning Objectives

By the end of this module, you will:

- Understand the relationship between local and remote repositories
- Create a GitHub repository
- Connect your local project to GitHub
- Push your code to the cloud
- Clone existing repositories
- Pull changes from remote

---

## 🌐 Part 1: Local vs. Remote Repositories

So far, everything has been on your computer. **Remote repositories** are copies hosted on a server (like GitHub).

```mermaid
flowchart TB
    subgraph Local["Your Computer"]
        LR["Local Repository<br/>.git folder"]
        WD["Working Directory<br/>Your files"]
    end
    
    subgraph Cloud["Internet/Cloud"]
        GH["GitHub Repository<br/>Backup & Sharing"]
    end
    
    LR <-->|"push / pull"| GH
    WD <--> LR
    
    style Local fill:#e8f5e9
    style Cloud fill:#e3f2fd
```

### Why Use Remote Repositories?

| Benefit | Description |
|---------|-------------|
| **Backup** | Your code is safe even if your laptop dies |
| **Collaboration** | Team members can access and contribute |
| **Sharing** | Make your research publicly available |
| **Portfolio** | Showcase your work to employers/peers |
| **Versioned Archive** | Publishers and journals increasingly require it |

### Popular Remote Hosts

| Platform | Best For | URL |
|----------|----------|-----|
| **GitHub** | Open source, portfolios | github.com |
| **GitLab** | Self-hosted options, CI/CD | gitlab.com |
| **Bitbucket** | Private repos, Atlassian integration | bitbucket.org |

This course uses **GitHub**, but the concepts apply to all platforms.

---

## 🆕 Part 2: Creating a GitHub Repository

### Step 1: Create Repository on GitHub

1. Go to [github.com](https://github.com) and sign in
2. Click the **+** in the top right → **New repository**

```
┌─────────────────────────────────────────────────────────────┐
│ Create a new repository                                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ Repository name *                                           │
│ ┌─────────────────────────────────────────┐                │
│ │ covid-analysis                          │                │
│ └─────────────────────────────────────────┘                │
│ Great repository names are short and memorable.             │
│                                                             │
│ Description (optional)                                      │
│ ┌─────────────────────────────────────────┐                │
│ │ Analysis of COVID-19 cases in Malaysia  │                │
│ └─────────────────────────────────────────┘                │
│                                                             │
│ ○ Public   Anyone can see this repository                  │
│ ● Private  You choose who can see and commit               │
│                                                             │
│ Initialize this repository with:                            │
│ ☐ Add a README file                                        │
│ ☐ Add .gitignore   Template: None ▼                        │
│ ☐ Choose a license                                         │
│                                                             │
│ ⚠️ Leave these UNCHECKED if you have existing code!        │
│                                                             │
│                          [Create repository]                │
└─────────────────────────────────────────────────────────────┘
```

### Step 2: Connect Your Local Repository

After creating, GitHub shows connection instructions:

```
┌─────────────────────────────────────────────────────────────┐
│ Quick setup — if you've done this kind of thing before      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ …or push an existing repository from the command line       │
│                                                             │
│ git remote add origin git@github.com:username/covid.git    │
│ git branch -M main                                          │
│ git push -u origin main                                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Step 3: Add Remote and Push

In your local project's terminal:

```bash
# Add GitHub as a remote called "origin"
git remote add origin https://github.com/YOUR-USERNAME/covid-analysis.git

# Verify the remote was added
git remote -v
# origin  https://github.com/YOUR-USERNAME/covid-analysis.git (fetch)
# origin  https://github.com/YOUR-USERNAME/covid-analysis.git (push)

# Push your code to GitHub
git push -u origin main
```

The `-u` flag sets up tracking, so future pushes can just use `git push`.

### Using SSH Instead of HTTPS

If you set up SSH keys (Module 2), use SSH URL:

```bash
# SSH URL format
git remote add origin git@github.com:YOUR-USERNAME/covid-analysis.git
```

**Benefits of SSH:**
- No password prompt every time
- More secure
- Required for some organizations

---

## ⬆️ Part 3: Pushing Changes

**Push** = Send your local commits to the remote repository

### Basic Push Workflow

```mermaid
sequenceDiagram
    participant WD as Working Directory
    participant LR as Local Repo
    participant GH as GitHub
    
    WD->>LR: git commit
    LR->>GH: git push
    Note over GH: Changes visible<br/>to everyone
```

### Method 1: RStudio

1. Make and commit changes locally
2. Click the **Push** button (↑ arrow) in the Git pane

```
┌─────────────────────────────────────────────────────────────┐
│ Git                                                         │
├─────────────────────────────────────────────────────────────┤
│ Branch: [main ▼]                                            │
│                                                             │
│ [Commit] [Pull ↓] [Push ↑] [History]                       │
│                    ^^^^^^^^                                 │
│                    Click this!                              │
└─────────────────────────────────────────────────────────────┘
```

### Method 2: Command Line

```bash
# Basic push (after initial setup)
git push

# Push a specific branch
git push origin main

# Push all branches
git push --all origin

# Push and set upstream (first time for a branch)
git push -u origin feature-branch
```

### What Gets Pushed?

- Only **committed** changes
- Only the **current branch** (by default)
- **Not** your working directory changes
- **Not** staged but uncommitted files

```mermaid
flowchart LR
    subgraph WillPush["✓ Will be pushed"]
        C[Committed changes]
    end
    
    subgraph WontPush["✗ Won't be pushed"]
        U[Uncommitted changes]
        S[Staged but not committed]
        UT[Untracked files]
    end
```

---

## ⬇️ Part 4: Pulling Changes

**Pull** = Get changes from the remote repository to your local copy

### When to Pull?

- Before starting work each day
- Before pushing (to avoid conflicts)
- When collaborators have made changes
- Whenever you see "Your branch is behind"

### Method 1: RStudio

Click the **Pull** button (↓ arrow) in the Git pane

### Method 2: Command Line

```bash
# Basic pull
git pull

# Pull from specific remote and branch
git pull origin main

# Pull with rebase (cleaner history)
git pull --rebase origin main
```

### What Pull Actually Does

`git pull` is actually two commands combined:

```mermaid
flowchart LR
    subgraph Pull["git pull ="]
        F["git fetch<br/>(download changes)"]
        M["git merge<br/>(integrate changes)"]
    end
    
    F --> M
```

---

## 📥 Part 5: Cloning Repositories

**Clone** = Download an entire repository (with full history) to your computer

### Cloning Your Own Repository

If you're on a new computer or lost your local copy:

```bash
git clone https://github.com/YOUR-USERNAME/covid-analysis.git
```

This creates a new folder called `covid-analysis` with all your code.

### Cloning Someone Else's Repository

Find any public repository on GitHub and clone it:

```bash
# Clone a public R package
git clone https://github.com/tidyverse/dplyr.git

# Clone with a different folder name
git clone https://github.com/tidyverse/dplyr.git my-dplyr-copy
```

### Cloning in RStudio

1. **File → New Project → Version Control → Git**

```
┌─────────────────────────────────────────────────────────────┐
│ Clone Git Repository                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ Repository URL:                                             │
│ ┌─────────────────────────────────────────────────────────┐│
│ │ https://github.com/username/repo.git                    ││
│ └─────────────────────────────────────────────────────────┘│
│                                                             │
│ Project directory name:                                     │
│ ┌─────────────────────────────────────────────────────────┐│
│ │ repo                              ← Auto-filled         ││
│ └─────────────────────────────────────────────────────────┘│
│                                                             │
│ Create project as subdirectory of:                          │
│ ┌─────────────────────────────────────────────────────────┐│
│ │ ~/Documents/R-projects            │ [Browse...]         ││
│ └─────────────────────────────────────────────────────────┘│
│                                                             │
│                           [Create Project]                  │
└─────────────────────────────────────────────────────────────┘
```

2. RStudio downloads the repo and opens it as a project

---

## 🔗 Part 6: Managing Remotes

### View Configured Remotes

```bash
git remote -v
# origin  https://github.com/username/repo.git (fetch)
# origin  https://github.com/username/repo.git (push)
```

### Add a Remote

```bash
git remote add upstream https://github.com/original-author/repo.git
```

### Remove a Remote

```bash
git remote remove upstream
```

### Change Remote URL

```bash
# Switch from HTTPS to SSH
git remote set-url origin git@github.com:username/repo.git
```

### Multiple Remotes

You might have:
- `origin` = Your fork on GitHub
- `upstream` = The original repository you forked from

```mermaid
flowchart TB
    subgraph Local["Your Computer"]
        LR["Local Repository"]
    end
    
    subgraph GitHub["GitHub"]
        OR["origin<br/>(Your fork)"]
        UP["upstream<br/>(Original repo)"]
    end
    
    LR <-->|"push/pull"| OR
    LR <-.->|"fetch updates"| UP
    UP -.->|"fork"| OR
```

---

## 📊 Part 7: Complete Remote Workflow

### Daily Workflow for Solo Projects

```mermaid
flowchart TD
    A[Start of day] --> B[git pull]
    B --> C[Make changes]
    C --> D[git add & commit]
    D --> E{More work?}
    E -->|Yes| C
    E -->|No| F[git push]
    F --> G[End of day]
```

```bash
# Morning: Get latest changes
git pull

# During the day: Work and commit
# ... make changes ...
git add analysis.R
git commit -m "Add sensitivity analysis"

# ... more changes ...
git add analysis.R
git commit -m "Improve visualization"

# End of day: Push to GitHub
git push
```

### Workflow with Branches

```mermaid
flowchart TD
    A[Start feature] --> B[Create branch<br/>git checkout -b feature]
    B --> C[Work & commit]
    C --> D[Push branch<br/>git push -u origin feature]
    D --> E[Create Pull Request]
    E --> F[Code review]
    F --> G[Merge on GitHub]
    G --> H[Pull to local<br/>git pull]
    H --> I[Delete local branch<br/>git branch -d feature]
```

---

## 🎮 Hands-On Practice: Push to GitHub

### Exercise: Your First Push

**Step 1: Create GitHub Repository**

1. Go to github.com → New repository
2. Name: `my-r-analysis`
3. Leave "Initialize" options **unchecked**
4. Create repository

**Step 2: Connect Local Project**

Open your existing RStudio project (or create one):

```bash
# In RStudio Terminal
git remote add origin https://github.com/YOUR-USERNAME/my-r-analysis.git
git branch -M main
git push -u origin main
```

**Step 3: Verify**

- Refresh your GitHub page
- You should see all your files!

**Step 4: Make a Change and Push**

```r
# Add a comment to your R file
# Last updated: [today's date]
```

```bash
git add .
git commit -m "Add timestamp comment"
git push
```

**Step 5: Check GitHub**

- Refresh the page
- See your new commit!

---

## 🔒 Part 8: Public vs. Private Repositories

### Public Repositories

- Anyone can **see** the code
- Only collaborators can **modify**
- Great for: Open source, portfolios, reproducible research

### Private Repositories

- Only you and invited collaborators can see
- Good for: Work in progress, sensitive data documentation
- ⚠️ **Never** put actual sensitive data in Git!

### Changing Visibility

GitHub → Repository → Settings → Danger Zone → Change visibility

---

## 📝 Part 9: README and Repository Best Practices

### The README.md File

Every repository should have a README. GitHub displays it on the repository page.

Create `README.md`:

```markdown
# COVID-19 Analysis

Analysis of COVID-19 case data for Malaysia.

## Data Source

Data from [KKMNow](https://data.moh.gov.my/)

## Requirements

- R >= 4.0
- tidyverse
- lubridate

## Usage

```r
source("analysis.R")
```

## Author

Your Name (@github-username)

## License

MIT License
```

### Repository Structure Best Practice

```
my-research-project/
├── README.md              # Project overview
├── .gitignore             # Files to ignore
├── analysis/              # R scripts
│   ├── 01-data-cleaning.R
│   ├── 02-analysis.R
│   └── 03-visualization.R
├── data/                  # Data files (if appropriate)
│   └── raw/
├── outputs/               # Generated outputs
│   ├── figures/
│   └── tables/
├── docs/                  # Documentation
└── my-project.Rproj       # RStudio project file
```

---

## ❌ Part 10: Common Issues and Solutions

### "Permission denied"

```
Permission denied (publickey).
fatal: Could not read from remote repository.
```

**Solution:** Set up SSH keys (see Module 2) or use HTTPS with a personal access token.

### "Updates were rejected"

```
! [rejected]        main -> main (fetch first)
hint: Updates were rejected because the remote contains work that you do not have locally.
```

**Solution:** Pull first, then push:

```bash
git pull
git push
```

### "Merge conflict during pull"

```
CONFLICT (content): Merge conflict in analysis.R
```

**Solution:** Resolve the conflict (see Module 5), then complete the merge:

```bash
# Edit the file to resolve conflict
git add analysis.R
git commit -m "Resolve merge conflict"
git push
```

### "Repository not found"

```
remote: Repository not found.
```

**Solutions:**
1. Check the URL is correct
2. Make sure you have access (for private repos)
3. Check your authentication

---

## ✅ Knowledge Check

1. **What's the difference between push and pull?**
   <details>
   <summary>Answer</summary>
   Push sends your local commits to the remote repository. Pull downloads changes from the remote to your local repository.
   </details>

2. **What does `git clone` do?**
   <details>
   <summary>Answer</summary>
   Downloads an entire repository including all history to your computer.
   </details>

3. **What is "origin"?**
   <details>
   <summary>Answer</summary>
   The default name for your primary remote repository (usually your GitHub repo).
   </details>

4. **Why should you pull before pushing?**
   <details>
   <summary>Answer</summary>
   To integrate any changes made by collaborators and avoid rejected pushes or conflicts.
   </details>

---

## 🎯 Summary

| Task | Command |
|------|---------|
| Add remote | `git remote add origin URL` |
| View remotes | `git remote -v` |
| Push | `git push` |
| Pull | `git pull` |
| Clone | `git clone URL` |
| First push | `git push -u origin main` |

### The Push/Pull Mental Model

```mermaid
flowchart LR
    subgraph You["Your Computer"]
        L[Local Repo]
    end
    
    subgraph GitHub["GitHub"]
        R[Remote Repo]
    end
    
    L -->|"push<br/>(upload)"| R
    R -->|"pull<br/>(download)"| L
    R -.->|"clone<br/>(initial download)"| L
```

---

## 🚀 What's Next?

Your code is now safely backed up on GitHub! In the next module, we'll:

- Learn collaborative workflows
- Work with pull requests
- Contribute to team projects
- Handle collaboration challenges

---

[← Previous: Branching](05-branching.md) | [Back to Course Overview](../README.md) | [Next: Collaboration →](07-collaboration.md)
