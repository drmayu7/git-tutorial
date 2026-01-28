# Module 3: Your First Git Workflow

[← Previous: Setup](02-setup.md) | [Back to Course Overview](../README.md) | [Next: Understanding Changes →](04-understanding-changes.md)

---

## 🎯 Learning Objectives

By the end of this module, you will:

- Master the core add-commit workflow
- Make your first commits using both RStudio and command line
- Understand when and why to commit
- View your project's history
- Write effective commit messages

---

## 🔄 The Basic Git Workflow

The fundamental Git workflow has three steps:

```mermaid
flowchart LR
    subgraph Step1["1. WORK"]
        A[Edit files]
    end
    
    subgraph Step2["2. STAGE"]
        B[Select changes<br/>git add]
    end
    
    subgraph Step3["3. COMMIT"]
        C[Save snapshot<br/>git commit]
    end
    
    A --> B --> C --> A
    
    style Step1 fill:#ffcccc
    style Step2 fill:#ffffcc
    style Step3 fill:#ccffcc
```

Let's understand each step in detail.

---

## 📝 Part 1: Creating and Tracking Files

### Scenario: Starting a Data Analysis Project

Let's work through a realistic scenario. You're starting a new analysis of COVID-19 data.

**Step 1: Create a new R project with Git**

1. File → New Project → New Directory → New Project
2. Name: `covid-analysis`
3. ☑ Create a git repository
4. Create Project

**Step 2: Create your first R script**

Create a new file called `analysis.R`:

```r
# COVID-19 Data Analysis
# Author: Your Name
# Date: 2024-01-15

# Load required packages
library(tidyverse)
library(lubridate)

# Set working directory (handled by R Project)
# Load data
covid_data <- read_csv("data/covid_cases.csv")

# Initial exploration
head(covid_data)
summary(covid_data)
```

**Step 3: Save the file**

After saving, look at the Git pane:

```
┌─────────────────────────────────────────────────────────────┐
│ Git                                                         │
├─────────────────────────────────────────────────────────────┤
│ ┌────┬────────┬────────────────────────────────────────────┐│
│ │ □  │ Status │ Path                                       ││
│ ├────┼────────┼────────────────────────────────────────────┤│
│ │ ☐  │   ?    │ .gitignore                                 ││
│ │ ☐  │   ?    │ analysis.R                    ← NEW FILE!  ││
│ │ ☐  │   ?    │ covid-analysis.Rproj                       ││
│ └────┴────────┴────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

The `?` means these files are **untracked** - Git sees them but isn't tracking changes yet.

---

## 📦 Part 2: Staging Files (git add)

**Staging** means selecting which changes you want to include in your next commit.

### Why Stage Files?

```mermaid
flowchart TB
    subgraph Changes["All Your Changes"]
        A[analysis.R - main code]
        B[test.R - temporary testing]
        C[notes.txt - personal notes]
    end
    
    subgraph Staged["What You Stage"]
        D[analysis.R only]
    end
    
    subgraph Commit["Your Commit"]
        E["Clean, focused commit<br/>Contains only analysis.R"]
    end
    
    A --> D
    D --> E
    
    style Changes fill:#ffcccc
    style Staged fill:#ffffcc
    style Commit fill:#ccffcc
```

You might have made changes to 5 files, but only want to commit 2 that are related. The staging area gives you this control.

### Method 1: Using RStudio (Recommended for Beginners)

1. **In the Git pane, check the boxes** next to files you want to stage:

```
┌─────────────────────────────────────────────────────────────┐
│ Git                                                         │
├─────────────────────────────────────────────────────────────┤
│ ┌────┬────────┬────────────────────────────────────────────┐│
│ │ ☑  │   A    │ .gitignore                    ← Staged!   ││
│ │ ☑  │   A    │ analysis.R                    ← Staged!   ││
│ │ ☑  │   A    │ covid-analysis.Rproj          ← Staged!   ││
│ └────┴────────┴────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

Notice the status changed from `?` to `A` (Added).

### Method 2: Using Command Line

```bash
# Stage a single file
git add analysis.R

# Stage multiple specific files
git add analysis.R covid-analysis.Rproj

# Stage all files (use with caution)
git add .

# Stage all files of a certain type
git add *.R
```

### Viewing What's Staged

```bash
# See the current status
git status
```

Output:

```
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitignore
        new file:   analysis.R
        new file:   covid-analysis.Rproj
```

---

## 💾 Part 3: Committing Changes (git commit)

A **commit** is a permanent snapshot of your staged changes.

### Anatomy of a Commit

```mermaid
flowchart TB
    subgraph Commit["Commit Structure"]
        ID["Unique ID (hash)<br/>a1b2c3d4e5f6..."]
        MSG["Message<br/>'Add initial analysis script'"]
        AUTHOR["Author<br/>Naufal <naufal@moh.gov.my>"]
        TIME["Timestamp<br/>2024-01-15 10:30:00"]
        SNAP["Snapshot<br/>All staged file contents"]
        PARENT["Parent Commit<br/>Points to previous commit"]
    end
    
    style Commit fill:#e8f5e9
```

### Method 1: Using RStudio

1. Click the **"Commit"** button in the Git pane

2. The Commit dialog opens:

```
┌─────────────────────────────────────────────────────────────┐
│ Review Changes                                              │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────┬───────────────────┐│
│ │ Staged files:                       │ Changes in file:  ││
│ │ ☑ .gitignore                        │ + library(tidyverse)│
│ │ ☑ analysis.R                        │ + library(lubridate)│
│ │ ☑ covid-analysis.Rproj              │ + covid_data <- ...││
│ └─────────────────────────────────────┴───────────────────┘│
│                                                             │
│ Commit message:                                             │
│ ┌─────────────────────────────────────────────────────────┐│
│ │ Initial commit: set up COVID analysis project           ││
│ │                                                         ││
│ │ - Created RStudio project                               ││
│ │ - Added initial analysis script with data loading       ││
│ │ - Set up .gitignore for R projects                      ││
│ └─────────────────────────────────────────────────────────┘│
│                                                             │
│                                        [Commit]             │
└─────────────────────────────────────────────────────────────┘
```

3. Write a commit message (see best practices below)
4. Click **"Commit"**

### Method 2: Using Command Line

```bash
# Commit with a short message
git commit -m "Initial commit: set up COVID analysis project"

# Commit with a longer message (opens editor)
git commit
```

For multi-line messages in the editor:

```
Initial commit: set up COVID analysis project

- Created RStudio project
- Added initial analysis script with data loading
- Set up .gitignore for R projects
```

### Shortcut: Add and Commit Together

```bash
# Stage all modified (not new) files and commit
git commit -am "Update analysis script"

# Note: This only works for files already tracked by Git
# New files still need explicit 'git add' first
```

---

## ✍️ Part 4: Writing Good Commit Messages

Your commit messages are documentation for future you (and your team).

### The Bad vs. Good

| ❌ Bad Message | ✅ Good Message |
|----------------|-----------------|
| `update` | `Add age distribution histogram` |
| `fix` | `Fix off-by-one error in age calculation` |
| `changes` | `Refactor data cleaning into separate function` |
| `asdfasdf` | `Add summary statistics table` |
| `WIP` | `[WIP] Start implementing regression analysis` |

### The Commit Message Format

```
Short summary (50 chars or less)

Longer description if needed. Wrap at 72 characters.
Explain what and why, not how (the code shows how).

- Bullet points are fine
- Use present tense: "Add" not "Added"
```

### R Research Examples

```
# Data processing commits
Add data cleaning step for missing values

# Analysis commits  
Implement logistic regression for mortality prediction

# Visualization commits
Add forest plot for subgroup analysis

# Bug fix commits
Fix incorrect date parsing for Malaysian date format

# Documentation commits
Add comments explaining statistical methodology
```

### When to Commit

Think of commits as "logical units of work":

```mermaid
timeline
    title Good Commit Frequency for an Analysis Day
    section Morning
        9:00 : Initial setup<br/>Create project structure
        10:30 : Data loading<br/>Import and validate data
        11:30 : Cleaning<br/>Handle missing values
    section Afternoon
        14:00 : Analysis<br/>Implement main model
        15:30 : Results<br/>Generate output tables
        16:30 : Visualization<br/>Create figures
```

**Good rules of thumb:**

- Commit when you complete a logical piece of work
- Commit before trying something risky
- Commit at least once per work session
- Commit when you'd say "let me save this in case I break something"

---

## 📜 Part 5: Viewing History (git log)

### Method 1: Using RStudio

Click the **"History"** button (clock icon) in the Git pane:

```
┌─────────────────────────────────────────────────────────────┐
│ History                                                     │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────┐│
│ │ Subject                    │ Author    │ Date           ││
│ ├────────────────────────────┼───────────┼────────────────┤│
│ │ Add visualization code     │ Naufal    │ Jan 15, 15:30  ││
│ │ Implement regression       │ Naufal    │ Jan 15, 14:00  ││
│ │ Clean missing values       │ Naufal    │ Jan 15, 11:30  ││
│ │ Initial commit             │ Naufal    │ Jan 15, 09:00  ││
│ └─────────────────────────────────────────────────────────┘│
│                                                             │
│ Commit: a1b2c3d4                                           │
│ Author: Naufal <naufal@moh.gov.my>                         │
│ Date: Jan 15, 2024 15:30                                   │
│                                                             │
│ Add visualization code                                      │
│                                                             │
│ - Create histogram for age distribution                     │
│ - Add time series plot for daily cases                      │
│ - Format plots for publication                              │
│                                                             │
│ Files changed: analysis.R                                   │
└─────────────────────────────────────────────────────────────┘
```

### Method 2: Using Command Line

```bash
# Basic log
git log

# Compact one-line format
git log --oneline

# Visual graph (great for branches)
git log --oneline --graph --all

# Show last 5 commits
git log -5

# Show commits by a specific author
git log --author="Naufal"

# Show commits with file changes
git log --stat
```

Example output of `git log --oneline`:

```
a1b2c3d (HEAD -> main) Add visualization code
e4f5g6h Implement regression analysis
i7j8k9l Clean missing values
m0n1o2p Initial commit: set up project
```

### Understanding the Log

```mermaid
gitGraph
    commit id: "m0n1o2p" tag: "Initial"
    commit id: "i7j8k9l" tag: "Cleaning"
    commit id: "e4f5g6h" tag: "Analysis"
    commit id: "a1b2c3d" tag: "HEAD"
```

| Term | Meaning |
|------|---------|
| `HEAD` | Where you are now (current commit) |
| `main` | The main branch |
| Hash (a1b2c3d) | Unique identifier for the commit |

---

## 🔍 Part 6: Checking Status (git status)

The `git status` command is your best friend. Use it often!

### In RStudio

The Git pane constantly shows you the status. Colors and symbols tell you:

| Symbol | Color | Meaning |
|--------|-------|---------|
| `?` | Yellow | Untracked (new file) |
| `A` | Green | Staged (ready to commit) |
| `M` | Blue | Modified |
| `D` | Red | Deleted |

### In Command Line

```bash
git status
```

**Scenario: You've been working and want to see where things stand**

```
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   analysis.R

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   data_cleaning.R

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        temp_notes.txt
```

This tells you:

- `analysis.R` - Modified and staged (will be in next commit)
- `data_cleaning.R` - Modified but not staged (won't be in next commit)
- `temp_notes.txt` - New file, not tracked

### Short Status

```bash
git status -s
```

Output:

```
M  analysis.R
 M data_cleaning.R
?? temp_notes.txt
```

The two columns mean: [staged status][working directory status]

---

## 🎮 Hands-On Practice: Complete Workflow

Let's practice the complete workflow with a realistic example.

### Exercise: Track an Analysis from Start to Finish

**Part A: Project Setup**

```r
# Create a new project called "sales-analysis" with Git
# File → New Project → New Directory → New Project
# ☑ Create a git repository
```

**Part B: Create Initial Files**

Create `analysis.R`:

```r
# Sales Data Analysis
# Author: Your Name
# Date: Today's date

# Load packages
library(tidyverse)

# Create sample data
sales_data <- tibble(
  month = month.name[1:12],
  revenue = c(45000, 52000, 48000, 61000, 58000, 72000,
              75000, 78000, 69000, 82000, 91000, 95000),
  region = rep(c("North", "South"), 6)
)

# View data
print(sales_data)
```

**Part C: First Commit**

```bash
# In RStudio: Check all boxes in Git pane, click Commit
# Or in Terminal:
git add .
git commit -m "Initial commit: create sales analysis project"
```

**Part D: Add Analysis Code**

Update `analysis.R`:

```r
# Sales Data Analysis
# Author: Your Name
# Date: Today's date

# Load packages
library(tidyverse)

# Create sample data
sales_data <- tibble(
  month = month.name[1:12],
  revenue = c(45000, 52000, 48000, 61000, 58000, 72000,
              75000, 78000, 69000, 82000, 91000, 95000),
  region = rep(c("North", "South"), 6)
)

# Calculate summary statistics
summary_stats <- sales_data |>
  group_by(region) |>
  summarise(
    total_revenue = sum(revenue),
    avg_revenue = mean(revenue),
    max_month = month[which.max(revenue)]
  )

print(summary_stats)
```

**Part E: Second Commit**

```bash
git add analysis.R
git commit -m "Add summary statistics by region"
```

**Part F: Add Visualization**

Add to `analysis.R`:

```r
# Create visualization
ggplot(sales_data, aes(x = month, y = revenue, fill = region)) +
  geom_col(position = "dodge") +
  scale_x_discrete(limits = month.name) +
  theme_minimal() +
  labs(title = "Monthly Revenue by Region",
       x = "Month",
       y = "Revenue ($)")

ggsave("sales_plot.png", width = 10, height = 6)
```

**Part G: Third Commit**

```bash
git add analysis.R
git commit -m "Add bar chart visualization for monthly revenue"
```

**Part H: View Your History**

```bash
git log --oneline
```

You should see:

```
c3d4e5f (HEAD -> main) Add bar chart visualization
b2c3d4e Add summary statistics by region
a1b2c3d Initial commit: create sales analysis project
```

🎉 **Congratulations!** You've just completed a proper Git workflow!

---

## 📊 Workflow Visualization

Here's the complete workflow you just practiced:

```mermaid
sequenceDiagram
    participant WD as Working Directory
    participant SA as Staging Area
    participant Repo as Repository
    
    Note over WD: Create analysis.R
    WD->>SA: git add analysis.R
    SA->>Repo: git commit -m "Initial commit"
    
    Note over WD: Edit analysis.R
    WD->>SA: git add analysis.R
    SA->>Repo: git commit -m "Add statistics"
    
    Note over WD: Edit analysis.R again
    WD->>SA: git add analysis.R
    SA->>Repo: git commit -m "Add visualization"
```

---

## 🚨 Common Mistakes and How to Avoid Them

### Mistake 1: Forgetting to Stage

```bash
# This won't include your changes!
git commit -m "Update analysis"
# → "nothing to commit, working tree clean"

# Fix: Stage first
git add analysis.R
git commit -m "Update analysis"
```

### Mistake 2: Committing Everything at Once

```bash
# Don't do this without thinking:
git add .
git commit -m "Updates"

# Better: Stage specific files with clear commits
git add analysis.R
git commit -m "Add regression model"

git add visualization.R
git commit -m "Create publication figures"
```

### Mistake 3: Vague Commit Messages

```bash
# Bad
git commit -m "fix"

# Good
git commit -m "Fix date parsing error for DD/MM/YYYY format"
```

---

## ✅ Knowledge Check

Test your understanding:

1. **What command stages a file?**
   <details>
   <summary>Answer</summary>
   `git add filename` or checking the box in RStudio's Git pane
   </details>

2. **What's the difference between staged and committed?**
   <details>
   <summary>Answer</summary>
   Staged files are queued for the next commit but not yet saved. Committed files are permanently saved in Git's history.
   </details>

3. **How do you view your commit history?**
   <details>
   <summary>Answer</summary>
   `git log` or clicking "History" in RStudio's Git pane
   </details>

4. **Write a good commit message for: "Fixed a bug where age was calculated wrong"**
   <details>
   <summary>Answer</summary>
   "Fix age calculation to use full birth date instead of year only"
   </details>

---

## 🎯 Summary

| Action | RStudio | Command Line |
|--------|---------|--------------|
| Stage file | Check box | `git add filename` |
| Stage all | Check all boxes | `git add .` |
| Commit | Click "Commit", add message | `git commit -m "message"` |
| View status | Look at Git pane | `git status` |
| View history | Click "History" | `git log` |

---

## 🚀 What's Next?

Now that you can make commits, in the next module we'll learn:

- How to see what changed (diffs)
- How to undo mistakes
- How to go back to previous versions

---

[← Previous: Setup](02-setup.md) | [Back to Course Overview](../README.md) | [Next: Understanding Changes →](04-understanding-changes.md)
