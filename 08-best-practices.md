# Module 8: Best Practices for R Projects

[← Previous: Collaboration](07-collaboration.md) | [Back to Course Overview](../README.md)

---

## 🎯 Learning Objectives

By the end of this module, you will:

- Configure .gitignore properly for R projects
- Organize R projects for version control
- Write meaningful commit messages
- Apply best practices for reproducible research
- Know what to track and what to exclude

---

## 🚫 Part 1: The .gitignore File

A `.gitignore` file tells Git which files to ignore. This is crucial for R projects!

### Why Ignore Files?

| Category | Examples | Why Ignore |
|----------|----------|------------|
| **Generated outputs** | `.png`, `.pdf`, `.html` | Can be recreated |
| **R workspace** | `.RData`, `.Rhistory` | Session-specific |
| **Large files** | Data files > 100MB | GitHub has limits |
| **Sensitive data** | Passwords, API keys | Security |
| **System files** | `.DS_Store`, `Thumbs.db` | OS-specific junk |

### The Complete .gitignore for R Projects

Create a file named `.gitignore` in your project root:

```gitignore
# =============================================================================
# .gitignore for R Projects
# =============================================================================

# R Session Files
# ---------------
.RData           # Saved workspace (large, session-specific)
.Rhistory        # Command history
.RDataTmp        # Temporary data files
.Rproj.user/     # RStudio project user settings

# R Package Development
# ---------------------
*.Rcheck/        # Package check results
*.tar.gz         # Built packages
.Rbuildignore    # Build ignore file

# Compiled Code
# -------------
*.o              # Object files
*.so             # Shared objects (Unix)
*.dll            # Shared objects (Windows)

# Generated Output Files
# ----------------------
# Uncomment the lines below if you don't want to track outputs
# *.html         # Rendered HTML
# *.pdf          # Generated PDFs
# *.png          # Generated images
# *.jpeg
# *.jpg

# Knitr/R Markdown
# ----------------
*_cache/         # Knitr cache directories
*_files/         # Knitr generated files
*.knit.md        # Intermediate markdown
*.utf8.md        # Intermediate markdown
.Rproj.user      # RStudio project settings

# Data Files (CUSTOMIZE THIS!)
# ----------------------------
# Track small, shareable data. Ignore large or sensitive data.
# data/raw/       # Uncomment if raw data shouldn't be tracked
# *.csv           # Uncomment if CSVs are too large
# *.xlsx          # Uncomment if Excel files shouldn't be tracked
# *.rds           # Uncomment if RDS files are too large
# *.parquet       # Uncomment for parquet files

# Sensitive Information (ALWAYS IGNORE!)
# --------------------------------------
.Renviron        # Contains API keys, passwords
.httr-oauth      # OAuth tokens
*.pem            # SSL certificates
secrets/         # Directory for sensitive files
credentials/     # Credentials directory

# System Files
# ------------
.DS_Store        # macOS folder metadata
Thumbs.db        # Windows thumbnail cache
*.bak            # Backup files
*~               # Editor temp files

# IDE and Editor Files
# --------------------
.vscode/         # VS Code settings
.idea/           # JetBrains IDE settings
*.swp            # Vim swap files
*.swo            # Vim swap files

# Temporary Files
# ---------------
tmp/             # Temporary directory
temp/            # Temporary directory
scratch/         # Scratch work directory

# Large Files
# -----------
*.zip            # Compressed archives
*.gz             # Gzipped files (except source packages)
*.7z             # 7-zip archives
```

### Checking What's Ignored

```bash
# List all ignored files
git status --ignored

# Check if a specific file would be ignored
git check-ignore -v filename.csv
```

### Already Tracked Files

If you've already committed a file and then add it to `.gitignore`, Git will keep tracking it!

**To stop tracking a file:**

```bash
# Remove from Git (keep the file locally)
git rm --cached .RData

# Commit the removal
git commit -m "Stop tracking .RData"

# Now .gitignore will work for this file
```

---

## 📁 Part 2: Project Organization

A well-organized project is easier to version control.

### Recommended R Project Structure

```
my-research-project/
│
├── .git/                    # Git repository (hidden)
├── .gitignore               # Files to ignore
├── .Renviron                # Environment variables (ignored!)
├── README.md                # Project documentation
├── my-project.Rproj         # RStudio project file
│
├── R/                       # R scripts (functions)
│   ├── 01-load-data.R
│   ├── 02-clean-data.R
│   ├── 03-analyze.R
│   └── utils.R              # Helper functions
│
├── analysis/                # Analysis scripts (executable)
│   ├── main-analysis.Rmd
│   └── sensitivity-analysis.Rmd
│
├── data/                    # Data files
│   ├── raw/                 # Original, immutable data
│   │   └── data-2024-01.csv
│   └── processed/           # Cleaned data
│       └── clean-data.rds
│
├── outputs/                 # Generated outputs
│   ├── figures/
│   │   └── figure-1.png
│   └── tables/
│       └── table-1.csv
│
├── docs/                    # Documentation
│   └── methods.md
│
└── renv/                    # Package management (optional)
    └── ...
```

### What to Track vs. Ignore

```mermaid
flowchart TD
    subgraph Track["✓ TRACK in Git"]
        T1[R scripts .R]
        T2[R Markdown .Rmd]
        T3[README and docs]
        T4[.gitignore]
        T5[Small, shareable data]
        T6[Configuration files]
    end
    
    subgraph Ignore["✗ IGNORE in Git"]
        I1[.RData .Rhistory]
        I2[Large data files]
        I3[Sensitive data]
        I4[Generated outputs]
        I5[.Renviron]
        I6[Cache directories]
    end
    
    style Track fill:#c8e6c9
    style Ignore fill:#ffcdd2
```

### File Naming Conventions

| Convention | Example | Benefit |
|------------|---------|---------|
| Lowercase | `analysis.R` not `Analysis.R` | Cross-platform |
| Hyphens for spaces | `data-cleaning.R` | URL-friendly |
| Numbers for order | `01-load.R`, `02-clean.R` | Clear sequence |
| Descriptive names | `survival-analysis.R` | Self-documenting |

**Avoid:**
- Spaces: `my analysis.R` ❌
- Special characters: `analysis@v2.R` ❌
- Capital letters: `MyAnalysis.R` ❌ (use `my-analysis.R`)

---

## ✍️ Part 3: Commit Message Best Practices

Good commit messages are documentation for your project.

### The Seven Rules of Great Commit Messages

1. **Separate subject from body with a blank line**
2. **Limit subject line to 50 characters**
3. **Capitalize the subject line**
4. **Do not end the subject line with a period**
5. **Use imperative mood** ("Add" not "Added")
6. **Wrap body at 72 characters**
7. **Explain what and why, not how**

### Commit Message Template

```
Short summary of changes (50 chars or less)

More detailed explanation if needed. Wrap at 72 characters.
Explain the motivation for the change and how it differs from
the previous implementation.

- Bullet points are okay
- Use a hyphen or asterisk

Resolves: #123
See also: #456
```

### Good Commit Messages for R Research

```
# Feature additions
Add logistic regression model for mortality prediction

# Bug fixes
Fix incorrect date parsing for Malaysian date format (DD/MM/YYYY)

# Refactoring
Refactor data cleaning into modular functions

# Documentation
Add methodology section to README

# Analysis updates
Update sensitivity analysis with age stratification

Requested by Dr. Ali during team meeting. Age groups:
- 0-17: Pediatric
- 18-64: Adult
- 65+: Elderly

# Data updates
Update raw data with December 2024 release

New data includes:
- 15,234 additional records
- Corrections to October values
- New district codes
```

### Conventional Commits (Optional)

A structured format used by many teams:

```
<type>(<scope>): <subject>

<body>

<footer>
```

| Type | When to Use |
|------|-------------|
| `feat` | New feature/analysis |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting (no code change) |
| `refactor` | Code restructuring |
| `test` | Adding tests |
| `chore` | Maintenance tasks |

**Examples:**

```
feat(analysis): add survival analysis module
fix(data): correct age calculation overflow
docs(readme): add installation instructions
refactor(cleaning): extract validation functions
```

---

## 🔬 Part 4: Best Practices for Reproducible Research

### 1. Relative Paths, Not Absolute

```r
# ❌ Bad: Absolute path (won't work on other computers)
data <- read_csv("/Users/naufal/Documents/project/data/cases.csv")

# ✅ Good: Relative path (works anywhere)
data <- read_csv("data/cases.csv")

# ✅ Better: Using here package
library(here)
data <- read_csv(here("data", "cases.csv"))
```

### 2. Document Package Dependencies

**Option A: Use renv (Recommended)**

```r
# Initialize renv
renv::init()

# Install packages normally
install.packages("tidyverse")

# Snapshot dependencies
renv::snapshot()

# This creates renv.lock - COMMIT THIS FILE!
```

**Option B: Session Info in README**

```r
# At the end of your main script
sessionInfo()
```

### 3. Seed Your Random Processes

```r
# ❌ Bad: Different results each run
sample(1:100, 10)

# ✅ Good: Reproducible randomness
set.seed(42)
sample(1:100, 10)
```

### 4. Never Modify Raw Data

```r
# ❌ Bad: Overwriting raw data
raw_data <- read_csv("data/raw/cases.csv")
raw_data <- raw_data |> filter(age > 0)
write_csv(raw_data, "data/raw/cases.csv")  # DANGER!

# ✅ Good: Create processed data
raw_data <- read_csv("data/raw/cases.csv")
clean_data <- raw_data |> filter(age > 0)
write_csv(clean_data, "data/processed/cases-clean.csv")
```

### 5. Use Environment Variables for Secrets

```r
# Create .Renviron file (add to .gitignore!)
# API_KEY=your-secret-key-here

# In your R script
api_key <- Sys.getenv("API_KEY")
```

---

## 📋 Part 5: Pre-Commit Checklist

Before each commit, ask yourself:

```
┌─────────────────────────────────────────────────────────────┐
│ Pre-Commit Checklist                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ Code Quality                                                │
│ ☐ Does the script run without errors?                      │
│ ☐ Are all paths relative?                                  │
│ ☐ Is random state seeded?                                  │
│                                                             │
│ Files                                                       │
│ ☐ Am I tracking any large files by mistake?                │
│ ☐ Am I tracking any sensitive data?                        │
│ ☐ Did I update .gitignore if needed?                       │
│                                                             │
│ Commit Message                                              │
│ ☐ Is my message descriptive?                               │
│ ☐ Does it explain why, not just what?                      │
│                                                             │
│ Collaboration                                               │
│ ☐ Did I pull before starting?                              │
│ ☐ Am I committing to the right branch?                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🏷️ Part 6: Using Tags for Milestones

Tags mark important points in your project's history.

### When to Tag

| Event | Tag Example |
|-------|-------------|
| Paper submission | `v1.0-submission` |
| Revision | `v1.1-revision1` |
| Final accepted version | `v2.0-accepted` |
| Data freeze | `data-2024-01` |
| Major milestone | `analysis-complete` |

### Creating Tags

```bash
# Create a lightweight tag
git tag v1.0-submission

# Create an annotated tag (recommended)
git tag -a v1.0-submission -m "Manuscript submitted to Journal X"

# Tag a specific commit
git tag -a v1.0-submission a1b2c3d -m "Tag old commit"

# Push tags to GitHub
git push origin v1.0-submission

# Push all tags
git push origin --tags
```

### Using Tags

```bash
# List all tags
git tag

# View tag details
git show v1.0-submission

# Checkout a specific tag (read-only)
git checkout v1.0-submission

# Return to main
git checkout main
```

### Release on GitHub

Tags can become releases:

1. Go to your repository on GitHub
2. Click "Releases" → "Create a new release"
3. Select your tag
4. Add release notes
5. Optionally attach files (data dictionary, etc.)

---

## 🔐 Part 7: Security Best Practices

### Never Commit Secrets

```r
# ❌ NEVER do this
api_key <- "sk-abc123xyz789"
password <- "supersecret123"

# ✅ Use environment variables
api_key <- Sys.getenv("API_KEY")
```

### Check for Secrets Before Committing

```bash
# Search for potential secrets in staged files
git diff --cached | grep -i "password\|secret\|api_key\|token"
```

### What If You Accidentally Committed a Secret?

```bash
# If not yet pushed, amend the commit
# 1. Remove the secret from your file
# 2. Stage and amend
git add -A
git commit --amend

# If already pushed - THE SECRET IS COMPROMISED
# 1. Revoke/change the credential immediately
# 2. Contact your admin/security team
# 3. Rewrite history (advanced, requires force push)
```

---

## 📊 Part 8: Git Workflow Cheatsheet

### Daily Workflow

```mermaid
flowchart TD
    A[Start of day] --> B{Any changes<br/>on remote?}
    B -->|Yes| C[git pull]
    B -->|No| D[Start working]
    C --> D
    D --> E[Make changes]
    E --> F[git status]
    F --> G{Changes ready?}
    G -->|No| E
    G -->|Yes| H[git add]
    H --> I[git commit]
    I --> J{More work?}
    J -->|Yes| E
    J -->|No| K[git push]
```

### Quick Reference

```bash
# Starting the day
git pull                          # Get latest changes

# Working
git status                        # Check what's changed
git diff                          # See actual changes
git add file.R                    # Stage specific file
git add .                         # Stage all changes
git commit -m "message"           # Commit with message

# End of day
git push                          # Send to GitHub

# Branching
git checkout -b feature-name      # Create and switch branch
git checkout main                 # Switch to main
git merge feature-name            # Merge branch
git branch -d feature-name        # Delete branch

# Undoing
git restore file.R                # Discard changes
git restore --staged file.R       # Unstage
git commit --amend                # Fix last commit

# Information
git log --oneline                 # View history
git remote -v                     # View remotes
git branch                        # List branches
```

---

## ✅ Final Knowledge Check

1. **What files should always be in .gitignore for R projects?**
   <details>
   <summary>Answer</summary>
   `.RData`, `.Rhistory`, `.Rproj.user/`, and `.Renviron` (for secrets)
   </details>

2. **Why use relative paths instead of absolute paths?**
   <details>
   <summary>Answer</summary>
   So the project works on any computer, not just yours.
   </details>

3. **What should a good commit message explain?**
   <details>
   <summary>Answer</summary>
   What changed and WHY (the motivation), not HOW (the code shows that).
   </details>

4. **When should you use tags?**
   <details>
   <summary>Answer</summary>
   For important milestones like paper submissions, data freezes, or releases.
   </details>

---

## 🎓 Course Summary

### What You've Learned

```mermaid
mindmap
  root((Git for R))
    Fundamentals
      Repositories
      Commits
      Staging
      History
    Local Workflow
      Add & Commit
      Diff & Status
      Undo mistakes
      Branches
    Remote Work
      GitHub
      Push & Pull
      Clone
    Collaboration
      Pull Requests
      Code Review
      Team workflows
    Best Practices
      .gitignore
      Organization
      Messages
      Reproducibility
```

### Your New Toolkit

| Tool | Purpose |
|------|---------|
| `git init` | Start tracking a project |
| `git add` | Stage changes |
| `git commit` | Save a snapshot |
| `git status` | See what's changed |
| `git diff` | See exactly what changed |
| `git log` | View history |
| `git branch` | Manage parallel work |
| `git checkout` | Switch contexts |
| `git merge` | Combine branches |
| `git push` | Share with team |
| `git pull` | Get team's changes |
| `git clone` | Copy a repository |

---

## 🚀 Next Steps

### Keep Learning

1. **Practice daily** - Use Git for all your R projects
2. **Explore GitHub features** - Issues, Projects, Actions
3. **Learn advanced topics** - Rebasing, cherry-picking, bisect
4. **Join the community** - R community, GitHub discussions

### Recommended Resources

| Resource | Type | Link |
|----------|------|------|
| Pro Git Book | Free book | git-scm.com/book |
| Happy Git with R | R-focused guide | happygitwithr.com |
| GitHub Skills | Interactive | skills.github.com |
| Oh Shit, Git!?! | Emergency fixes | ohshitgit.com |

### Practice Exercises

1. Create a new R project with Git
2. Make 10 meaningful commits
3. Create a feature branch and merge it
4. Push to GitHub and make a release
5. Collaborate with a colleague using PRs

---

## 🎉 Congratulations!

You've completed the Git for R Researchers course!

You now have the skills to:

- ✅ Track all changes to your research code
- ✅ Collaborate effectively with teammates
- ✅ Never lose work again
- ✅ Make your research more reproducible
- ✅ Build a professional coding portfolio

### Remember

> "The best time to start using Git was when you started your project. The second best time is now."

Welcome to the world of version-controlled research! 🎊

---

[← Previous: Collaboration](07-collaboration.md) | [Back to Course Overview](../README.md)
