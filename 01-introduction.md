# Module 1: Introduction to Version Control

[← Back to Course Overview](../README.md) | [Next: Setting Up Your Environment →](02-setup.md)

---

## 🎯 Learning Objectives

By the end of this module, you will:

- Understand what version control is and why it matters
- Recognize the problems that Git solves for researchers
- Know the fundamental concepts of Git
- See how Git fits into the R/RStudio ecosystem

---

## 📖 What is Version Control?

Version control is a system that records changes to files over time. Think of it as an **unlimited undo button** combined with a **time machine** for your code and documents.

### A Familiar Scenario

You're working on an R analysis script. Over a few weeks, you might end up with:

```
project/
├── analysis.R
├── analysis_backup.R
├── analysis_v2.R
├── analysis_v2_fixed.R
├── analysis_final.R
├── analysis_final_v2.R
├── analysis_FINAL.R
├── analysis_FINAL_really_final.R
└── analysis_FINAL_supervisor_comments.R
```

**Sound familiar?** This is informal version control, and it has serious problems:

| Problem | Consequence |
|---------|-------------|
| File name chaos | Which version is actually current? |
| No change description | Why did you create each version? |
| Disk space waste | Multiple copies of similar files |
| Collaboration nightmare | How do you merge changes from colleagues? |
| No way back | If you delete a "backup," that work is gone |

### How Git Changes Everything

With Git, your project looks like this:

```
project/
├── analysis.R          # The ONE current file
├── data/
├── outputs/
└── .git/               # Git's hidden folder (stores all history)
```

One file. **All versions preserved invisibly.** You can:

- See exactly what changed, when, and why
- Go back to any previous version instantly
- Experiment fearlessly (branches)
- Collaborate without emailing files

---

## 🧠 Core Concepts

Let's build your mental model of Git using concepts familiar to R users.

### Concept 1: The Repository (Repo)

A **repository** is a project folder that Git is tracking. Think of it as an R project with superpowers.

```
Regular R Project:              Git Repository:
                               
my_project/                    my_project/
├── analysis.R                 ├── analysis.R
├── data/                      ├── data/
└── outputs/                   ├── outputs/
                               └── .git/  ← Git's database
                                   ├── Complete history
                                   ├── All previous versions
                                   └── Change metadata
```

The `.git` folder is where Git stores everything. You never need to look inside it directly.

### Concept 2: Commits (Snapshots)

A **commit** is a snapshot of your project at a specific point in time. It's like saving a checkpoint in a video game.

```mermaid
gitGraph
    commit id: "Initial analysis"
    commit id: "Add data cleaning"
    commit id: "Fix bug in filter"
    commit id: "Add visualizations"
    commit id: "Update for reviewer"
```

Each commit contains:

| Component | Description | Example |
|-----------|-------------|---------|
| **Snapshot** | The state of all tracked files | Your code at that moment |
| **Message** | Description of what changed | "Add histogram for age distribution" |
| **Author** | Who made the change | "Naufal <naufal@example.com>" |
| **Timestamp** | When it was made | "2024-01-15 10:30:45" |
| **Parent** | The previous commit | Links to form a chain |

#### R Analogy: Commits Are Like `saveRDS()` for Your Whole Project

```r
# What you might do now:
saveRDS(my_results, "results_checkpoint_20240115.rds")

# What Git does (conceptually):
# git commit -m "Complete regression analysis"
# → Saves EVERYTHING, with a message, forever retrievable
```

### Concept 3: The Three States

Files in a Git repository exist in one of three states:

```mermaid
flowchart LR
    subgraph WD["Working Directory"]
        A[Modified files]
    end
    
    subgraph SA["Staging Area"]
        B[Files ready to commit]
    end
    
    subgraph Repo["Repository"]
        C[Committed snapshots]
    end
    
    A -->|git add| B
    B -->|git commit| C
    C -.->|git checkout| A
    
    style WD fill:#ffcccc
    style SA fill:#ffffcc
    style Repo fill:#ccffcc
```

| State | Description | R Analogy |
|-------|-------------|-----------|
| **Working Directory** | Files you're actively editing | Your current R script in the editor |
| **Staging Area** | Files you've marked to include in the next commit | Variables you've assigned but haven't saved |
| **Repository** | Permanently saved snapshots | Saved `.rds` or `.RData` files |

#### Why a Staging Area?

The staging area lets you control exactly what goes into each commit. You might have changed 5 files but only want to commit 2 of them.

```r
# R analogy: Selective saving
# You have multiple objects: data, model, results, temp_var

# You wouldn't do:
save.image("everything.RData")  # Saves EVERYTHING including temp variables

# You'd do:
save(data, model, results, file = "analysis.RData")  # Selective

# Git staging = selecting what to include in your commit
```

### Concept 4: Branches

A **branch** is an independent line of development. Think of it as a parallel universe for your code.

```mermaid
gitGraph
    commit id: "Initial"
    commit id: "Add analysis"
    branch experiment
    checkout experiment
    commit id: "Try new method"
    commit id: "Refine approach"
    checkout main
    commit id: "Fix typo"
    merge experiment id: "Merge experiment"
    commit id: "Final cleanup"
```

#### R Analogy: Branches Are Like `tryCatch()` for Your Entire Project

```r
# Without Git: Copy the whole project folder before experimenting
# analysis/
# analysis_experimental_copy/

# With Git branches:
# Create branch: git checkout -b experiment
# - Try risky changes
# - If it works: merge back to main
# - If it fails: delete branch, main is untouched
```

---

## 🏆 Benefits for Researchers

### 1. Reproducibility

```mermaid
flowchart TB
    subgraph Without["Without Git"]
        A1[Paper submitted] --> A2[Reviewer asks about analysis]
        A2 --> A3["Which version did I use? 🤷"]
    end
    
    subgraph With["With Git"]
        B1[Paper submitted] --> B2[Tag: v1.0-submission]
        B2 --> B3[Reviewer asks about analysis]
        B3 --> B4["git checkout v1.0-submission ✓"]
    end
```

You can **recreate any analysis** from any point in your project's history.

### 2. Collaboration

```mermaid
flowchart LR
    subgraph Team["Research Team"]
        R1[Researcher A]
        R2[Researcher B]
        R3[Researcher C]
    end
    
    subgraph GitHub["Central Repository"]
        GH[GitHub/GitLab]
    end
    
    R1 <-->|push/pull| GH
    R2 <-->|push/pull| GH
    R3 <-->|push/pull| GH
```

Everyone works on their own copy and Git intelligently merges changes.

### 3. Backup

Your code exists in multiple places:

- Your computer (local repository)
- GitHub (remote repository)
- Each collaborator's computer

If your laptop is stolen, your work survives.

### 4. Documentation

Every commit message documents **why** you made a change:

```
commit a1b2c3d
Author: Naufal <naufal@moh.gov.my>
Date:   Mon Jan 15 14:30:00 2024

    Fix age calculation to use date of birth instead of year only
    
    Previous calculation was off by up to 364 days for some patients.
    This affected the under-5 mortality rate calculations.
```

This is **automatically generated documentation** for your project.

### 5. Experimentation

Branches let you try new approaches without risk:

```mermaid
gitGraph
    commit id: "Working analysis"
    branch try-glm
    commit id: "Switch to GLM"
    commit id: "Not working well"
    checkout main
    branch try-gam
    checkout try-gam
    commit id: "Try GAM instead"
    commit id: "Much better!"
    checkout main
    merge try-gam id: "Use GAM approach"
```

---

## 🔄 Git vs. Other Version Control

You might have heard of other systems. Here's why Git is the standard:

| Feature | Git | Dropbox/Drive | SharePoint | Manual Copies |
|---------|-----|---------------|------------|---------------|
| Full history | ✅ | ⚠️ Limited | ⚠️ Limited | ❌ |
| Offline work | ✅ | ❌ | ❌ | ✅ |
| Branching | ✅ | ❌ | ❌ | ❌ |
| Merge changes | ✅ | ❌ | ❌ | ❌ |
| Free & open | ✅ | ❌ | ❌ | ✅ |
| Industry standard | ✅ | ❌ | ❌ | ❌ |

---

## 🖥️ Git and RStudio Integration

RStudio has **built-in Git support**, so you don't need to use the command line for basic operations:

```
RStudio Interface:
┌─────────────────────────────────────────────────────────────┐
│  File  Edit  Code  View  Plots  Session  Build  Debug       │
│                                                             │
│  Git  Tools  Help                                           │
│   │                                                         │
│   ├── Commit...        ← Stage and commit changes           │
│   ├── Pull             ← Get changes from GitHub            │
│   ├── Push             ← Send changes to GitHub             │
│   ├── History          ← View all past commits              │
│   └── Branch           ← Create/switch branches             │
│                                                             │
│  ┌─────────────┐  ┌──────────────────────────────────────┐  │
│  │ Files       │  │  Git Tab (next to Environment)       │  │
│  │ Plots       │  │  ┌────────────────────────────────┐  │  │
│  │ Packages    │  │  │ Staged  Status  Path           │  │  │
│  │ Help        │  │  │   ☐       M    analysis.R      │  │  │
│  │ Viewer      │  │  │   ☐       ?    new_file.R      │  │  │
│  │ Git ←───────│──│  │   ☑       A    cleaned_data.R  │  │  │
│  └─────────────┘  │  └────────────────────────────────┘  │  │
└─────────────────────────────────────────────────────────────┘
```

We'll explore this interface hands-on in the next module.

---

## 📊 The Git Mental Model

Here's the complete picture of how Git works:

```mermaid
flowchart TB
    subgraph Local["Your Computer"]
        WD[Working Directory<br/>Your files]
        SA[Staging Area<br/>Ready for commit]
        LR[Local Repository<br/>Commit history]
    end
    
    subgraph Remote["GitHub/GitLab"]
        RR[Remote Repository<br/>Shared with team]
    end
    
    WD -->|"git add"| SA
    SA -->|"git commit"| LR
    LR -->|"git push"| RR
    RR -->|"git pull"| WD
    RR -->|"git clone"| WD
    LR -->|"git checkout"| WD
    
    style WD fill:#e1f5fe
    style SA fill:#fff9c4
    style LR fill:#c8e6c9
    style RR fill:#f3e5f5
```

---

## ✅ Knowledge Check

Before moving on, make sure you can answer:

1. **What is a repository?**
   <details>
   <summary>Answer</summary>
   A project folder that Git is tracking, containing your files plus a hidden `.git` folder with the complete history.
   </details>

2. **What is a commit?**
   <details>
   <summary>Answer</summary>
   A snapshot of your project at a specific point in time, with a message describing what changed.
   </details>

3. **Why is there a staging area?**
   <details>
   <summary>Answer</summary>
   It lets you control exactly which changes go into each commit, allowing you to make logical, focused commits.
   </details>

4. **What is a branch?**
   <details>
   <summary>Answer</summary>
   An independent line of development where you can experiment without affecting the main code.
   </details>

5. **Name two benefits of Git for research**
   <details>
   <summary>Answer</summary>
   Any two of: reproducibility, collaboration, backup, documentation, safe experimentation.
   </details>

---

## 🎯 Summary

| Concept | Key Point |
|---------|-----------|
| **Version Control** | Tracks changes to files over time |
| **Repository** | Project folder with Git tracking |
| **Commit** | Snapshot with message, author, and timestamp |
| **Staging Area** | Preparation zone for commits |
| **Branch** | Independent line of development |
| **Benefits** | Reproducibility, collaboration, backup, documentation |

---

## 🚀 What's Next?

In the next module, we'll get our hands dirty:

- Install Git on your computer
- Configure Git with your identity
- Set up RStudio's Git integration
- Create your first repository

---

[← Back to Course Overview](../README.md) | [Next: Setting Up Your Environment →](02-setup.md)
