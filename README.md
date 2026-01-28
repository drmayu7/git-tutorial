# Git for R Researchers: A Complete One-Day Course

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![RStudio](https://img.shields.io/badge/RStudio-2023+-blue.svg)](https://posit.co/download/rstudio-desktop/)

> **Transform your research workflow from chaos to clarity**

A hands-on, beginner-friendly course designed specifically for R users who want to master version control with Git. No prior Git experience required!

---

## 🎯 Who Is This Course For?

This course is designed for:

- **Researchers** who analyze data using R and RStudio
- **Data analysts** who want to track changes in their scripts
- **Teams** who collaborate on R projects but struggle with file versioning
- **Anyone** tired of files named `analysis_final_v2_FINAL_really_final.R`

```
Your current workflow:                    Your workflow after this course:
                                          
analysis.R                                ┌─────────────────────────────────┐
analysis_v2.R                             │  One file: analysis.R           │
analysis_final.R                   →      │  Complete history preserved     │
analysis_final_v2.R                       │  Easy collaboration             │
analysis_FINAL_really_final.R             │  Safe experimentation           │
analysis_backup_20240115.R                └─────────────────────────────────┘
```

---

## 🌟 Why Learn Git as an R User?

### The Problems You Face Today

| Problem | Sound Familiar? |
|---------|-----------------|
| **Version Chaos** | "Which version has the correct analysis?" |
| **Collaboration Confusion** | "Did you make changes? Let me email you my version..." |
| **Fear of Breaking Things** | "I want to try something but don't want to lose my work" |
| **No History** | "What did I change last week? Why did I change it?" |
| **Backup Anxiety** | "What if my computer crashes?" |

### How Git Solves These Problems

```mermaid
flowchart LR
    subgraph Before["❌ Before Git"]
        A[Multiple file copies]
        B[Email attachments]
        C[Overwritten work]
        D[Lost changes]
    end
    
    subgraph After["✅ After Git"]
        E[Single source of truth]
        F[Seamless collaboration]
        G[Complete history]
        H[Safe experimentation]
    end
    
    Before --> |"Learn Git"| After
```

---

## 📚 Course Modules

### Morning Session (9:00 AM - 12:30 PM)

| Module | Topic | Duration |
|--------|-------|----------|
| [Module 1](modules/01-introduction.md) | **Introduction to Version Control** | 45 min |
| | Why version control matters for research | |
| | Git concepts explained for R users | |
| [Module 2](modules/02-setup.md) | **Setting Up Your Environment** | 45 min |
| | Installing and configuring Git | |
| | RStudio Git integration | |
| [Module 3](modules/03-basic-workflow.md) | **Your First Git Workflow** | 60 min |
| | Creating repositories | |
| | The add-commit cycle | |
| | Viewing history | |
| ☕ | **Break** | 15 min |
| [Module 4](modules/04-understanding-changes.md) | **Understanding Changes** | 45 min |
| | Reading diffs | |
| | Undoing mistakes | |

### Afternoon Session (1:30 PM - 5:00 PM)

| Module | Topic | Duration |
|--------|-------|----------|
| [Module 5](modules/05-branching.md) | **Branching: Safe Experimentation** | 60 min |
| | Creating and switching branches | |
| | Merging your work | |
| [Module 6](modules/06-remote-repositories.md) | **GitHub: Your Research in the Cloud** | 60 min |
| | Creating GitHub repositories | |
| | Push, pull, and clone | |
| ☕ | **Break** | 15 min |
| [Module 7](modules/07-collaboration.md) | **Team Collaboration** | 45 min |
| | Collaborative workflows | |
| | Handling merge conflicts | |
| [Module 8](modules/08-best-practices.md) | **Best Practices for R Projects** | 30 min |
| | .gitignore for R | |
| | Project organization | |
| | Commit message conventions | |

---

## 🛠️ Prerequisites

Before attending this course, please ensure you have:

### Required Software

1. **R** (version 4.0 or higher)
   - Download: https://cran.r-project.org/

2. **RStudio Desktop** (version 2023.03 or higher)
   - Download: https://posit.co/download/rstudio-desktop/

3. **Git** (version 2.30 or higher)
   - Windows: https://git-scm.com/download/win
   - macOS: `xcode-select --install` or https://git-scm.com/download/mac
   - Linux: `sudo apt install git` (Ubuntu/Debian)

4. **GitHub Account** (free)
   - Sign up: https://github.com/join

### Verify Your Installation

Run these commands in your terminal (or RStudio Terminal):

```bash
# Check Git version
git --version
# Expected output: git version 2.30.0 (or higher)

# Check R version
R --version
# Expected output: R version 4.x.x
```

---

## 📁 Repository Structure

```
git-for-r-researchers/
├── README.md                    # This file
├── modules/                     # Course content
│   ├── 01-introduction.md
│   ├── 02-setup.md
│   ├── 03-basic-workflow.md
│   ├── 04-understanding-changes.md
│   ├── 05-branching.md
│   ├── 06-remote-repositories.md
│   ├── 07-collaboration.md
│   └── 08-best-practices.md
├── exercises/                   # Hands-on practice
│   ├── exercise-01-first-repo.md
│   ├── exercise-02-tracking-analysis.md
│   ├── exercise-03-branching.md
│   └── exercise-04-collaboration.md
├── resources/                   # Additional materials
│   ├── cheatsheet.md
│   ├── troubleshooting.md
│   └── further-reading.md
└── sample-project/              # Example R project
    ├── analysis.R
    ├── data/
    └── outputs/
```

---

## 🚀 Quick Start

If you want to get started right away:

```bash
# Clone this repository
git clone https://github.com/YOUR-USERNAME/git-for-r-researchers.git

# Open in RStudio
# File > Open Project > Navigate to the cloned folder
```

---

## 📖 How to Use This Course

### For Instructors

1. Fork this repository to your organization
2. Customize examples for your research domain
3. Follow the module order—each builds on the previous
4. Allow time for hands-on exercises (they're essential!)

### For Self-Learners

1. Work through modules in order
2. Complete all exercises before moving on
3. Practice with your own R projects
4. Refer to the cheatsheet when needed

---

## 🎓 Learning Outcomes

By the end of this course, you will be able to:

- ✅ Explain why version control is essential for reproducible research
- ✅ Set up Git and integrate it with RStudio
- ✅ Track changes in your R scripts and projects
- ✅ Navigate your project's history and understand what changed
- ✅ Use branches to experiment safely without breaking working code
- ✅ Publish your work to GitHub
- ✅ Collaborate with team members using Git workflows
- ✅ Resolve merge conflicts confidently
- ✅ Apply best practices for organizing R projects with Git

---

## 💡 Key Concepts at a Glance

```mermaid
mindmap
  root((Git for R))
    Version Control
      Track changes
      View history
      Undo mistakes
    Local Workflow
      Repository
      Staging area
      Commits
    Branching
      Create branches
      Switch contexts
      Merge changes
    Remote Work
      GitHub
      Push/Pull
      Clone
    Collaboration
      Team workflows
      Pull requests
      Conflict resolution
```

---

## 📞 Support

- **During the course**: Raise your hand or ask in the chat
- **After the course**: Open an issue in this repository
- **General Git help**: [Pro Git Book](https://git-scm.com/book/en/v2) (free)

---

## 📜 License

This course material is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt this material for any purpose, provided you give appropriate credit.

---

## 🙏 Acknowledgments

This course was developed for researchers at the National Institute of Health Malaysia. Special thanks to all contributors and the R community for their invaluable resources.

---

<div align="center">

**Ready to transform your research workflow?**

[Start with Module 1 →](modules/01-introduction.md)

</div>
