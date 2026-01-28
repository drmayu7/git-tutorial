# Module 4: Understanding Changes

[← Previous: Basic Workflow](03-basic-workflow.md) | [Back to Course Overview](../README.md) | [Next: Branching →](05-branching.md)

---

## 🎯 Learning Objectives

By the end of this module, you will:

- Read and understand diffs (what changed between versions)
- Use `git diff` to inspect changes before committing
- Undo changes at different stages (unstage, discard, revert)
- Navigate to previous versions of your project
- Recover from common mistakes

---

## 🔍 Part 1: Reading Diffs

A **diff** (short for "difference") shows exactly what changed between two versions of a file.

### What Does a Diff Look Like?

```diff
@@ -10,7 +10,9 @@ library(tidyverse)
 # Load data
 covid_data <- read_csv("data/covid_cases.csv")
 
-# Basic summary
-summary(covid_data)
+# Clean data
+covid_clean <- covid_data |>
+  filter(!is.na(cases)) |>
+  mutate(date = as.Date(date))
+
+# Summary of cleaned data
+summary(covid_clean)
```

### Understanding Diff Notation

| Symbol | Meaning | Color in RStudio |
|--------|---------|------------------|
| `-` | Line removed | Red |
| `+` | Line added | Green |
| (no symbol) | Unchanged context | Gray |
| `@@` | Location in file | Blue header |

### Reading the Header

```diff
@@ -10,7 +10,9 @@
```

This means:
- `-10,7` = In the old version: starting at line 10, showing 7 lines
- `+10,9` = In the new version: starting at line 10, showing 9 lines

### Visual Example

```mermaid
flowchart LR
    subgraph Before["Before"]
        A["Line 10: # Basic summary
Line 11: summary(covid_data)"]
    end
    
    subgraph After["After"]
        B["Line 10: # Clean data
Line 11: covid_clean <- covid_data |>
Line 12:   filter(!is.na(cases)) |>
Line 13:   mutate(date = as.Date(date))
Line 14: 
Line 15: # Summary of cleaned data
Line 16: summary(covid_clean)"]
    end
    
    Before -->|"git diff"| After
    
    style Before fill:#ffcccc
    style After fill:#ccffcc
```

---

## 📊 Part 2: Viewing Diffs in Practice

### Method 1: RStudio (Visual)

1. **In the Git pane**, click on a modified file
2. The **Diff** shows in the commit window:

```
┌─────────────────────────────────────────────────────────────┐
│ Review Changes: analysis.R                                  │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────┐│
│ │  10   # Load data                                       ││
│ │  11   covid_data <- read_csv("data/covid_cases.csv")   ││
│ │  12                                                     ││
│ │ -13 - # Basic summary                    ← REMOVED     ││
│ │ -14 - summary(covid_data)               ← REMOVED      ││
│ │ +13 + # Clean data                       ← ADDED       ││
│ │ +14 + covid_clean <- covid_data |>      ← ADDED        ││
│ │ +15 +   filter(!is.na(cases)) |>        ← ADDED        ││
│ │ +16 +   mutate(date = as.Date(date))    ← ADDED        ││
│ └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

### Method 2: Command Line

```bash
# See all unstaged changes
git diff

# See changes for a specific file
git diff analysis.R

# See staged changes (what will be committed)
git diff --staged

# See changes between commits
git diff a1b2c3d e4f5g6h

# See changes from a specific commit to now
git diff a1b2c3d
```

### Diff with Context

```bash
# Show more context lines (default is 3)
git diff -U5 analysis.R  # Shows 5 lines of context
```

---

## 🔄 Part 3: Comparing Versions

### Compare Working Directory vs. Last Commit

```mermaid
flowchart LR
    WD["Working Directory<br/>(your current changes)"]
    LC["Last Commit<br/>(saved version)"]
    
    WD <-->|"git diff"| LC
```

```bash
git diff
# Shows: What have I changed since my last commit?
```

### Compare Staged vs. Last Commit

```mermaid
flowchart LR
    SA["Staging Area<br/>(ready to commit)"]
    LC["Last Commit<br/>(saved version)"]
    
    SA <-->|"git diff --staged"| LC
```

```bash
git diff --staged
# Shows: What will be included in my next commit?
```

### Compare Any Two Commits

```bash
# Compare two specific commits
git diff a1b2c3d e4f5g6h

# Compare commit with HEAD (current)
git diff a1b2c3d HEAD

# Compare with previous commit
git diff HEAD~1 HEAD

# Compare with 3 commits ago
git diff HEAD~3 HEAD
```

### R Analogy

```r
# Git diff is like comparing two R objects:
old_data <- readRDS("data_v1.rds")
new_data <- readRDS("data_v2.rds")

# What changed?
all.equal(old_data, new_data)  # Like 'git diff'

# Git tells you EXACTLY what lines changed
# R's all.equal just says "they're different"
```

---

## ↩️ Part 4: Undoing Changes

Git provides safety nets for every situation. Let's learn them all.

### The Undo Cheat Sheet

```mermaid
flowchart TB
    subgraph Situations["What Do You Want to Undo?"]
        A["Changes in Working Directory<br/>(haven't staged yet)"]
        B["Staged Changes<br/>(staged but not committed)"]
        C["Last Commit<br/>(committed but want to change)"]
        D["Older Commit<br/>(already pushed/shared)"]
    end
    
    subgraph Solutions["Solution"]
        A1["git restore filename"]
        B1["git restore --staged filename"]
        C1["git commit --amend"]
        D1["git revert commit-hash"]
    end
    
    A --> A1
    B --> B1
    C --> C1
    D --> D1
    
    style A fill:#ffcccc
    style B fill:#ffffcc
    style C fill:#cce5ff
    style D fill:#f5f5f5
```

### Situation 1: Discard Unstaged Changes

**Scenario:** You made changes to `analysis.R` but want to go back to the last committed version.

**RStudio:**
1. In Git pane, right-click the file
2. Select **"Revert"**
3. Confirm the action

**Command Line:**

```bash
# Discard changes to a specific file
git restore analysis.R

# Discard changes to all files (dangerous!)
git restore .

# Old syntax (still works)
git checkout -- analysis.R
```

⚠️ **Warning:** This permanently discards your changes. There's no undo!

### Situation 2: Unstage Files (Keep Changes)

**Scenario:** You staged `analysis.R` but want to remove it from staging (keep your changes, just don't commit yet).

**RStudio:**
- Uncheck the box next to the file in the Git pane

**Command Line:**

```bash
# Unstage a specific file
git restore --staged analysis.R

# Unstage all files
git restore --staged .

# Old syntax (still works)
git reset HEAD analysis.R
```

Your changes are preserved—they just move from "staged" back to "unstaged."

### Situation 3: Modify the Last Commit

**Scenario:** You just committed but forgot to add a file, or want to change the message.

```bash
# Add forgotten file to last commit
git add forgotten_file.R
git commit --amend --no-edit

# Change the commit message
git commit --amend -m "New, better commit message"

# Change both files and message
git add another_file.R
git commit --amend -m "Include all required files"
```

⚠️ **Warning:** Only amend commits you haven't pushed yet!

### Situation 4: Revert an Older Commit

**Scenario:** A commit from last week broke something. You need to undo it.

```bash
# Create a new commit that undoes a specific commit
git revert a1b2c3d

# This opens an editor for the revert message
# Or provide message directly
git revert a1b2c3d -m "Revert: broken analysis code"
```

```mermaid
gitGraph
    commit id: "Good code"
    commit id: "Bad code" tag: "← This broke things"
    commit id: "More changes"
    commit id: "Revert bad code" tag: "← git revert creates this"
```

**Why revert instead of delete?** History is preserved. Others who have pulled won't have conflicts.

---

## ⏰ Part 5: Viewing Previous Versions

### See a File at a Specific Commit

```bash
# View file content at a specific commit (doesn't change your files)
git show a1b2c3d:analysis.R

# View file from 2 commits ago
git show HEAD~2:analysis.R
```

### Temporarily Switch to an Old Version

```bash
# Look at the entire project at a specific commit
git checkout a1b2c3d

# You're now in "detached HEAD" state
# Look around, but don't make changes here

# Return to current version
git checkout main
```

```mermaid
flowchart LR
    subgraph Timeline["Git Timeline"]
        C1[Commit 1] --> C2[Commit 2] --> C3[Commit 3] --> C4["HEAD (main)"]
    end
    
    subgraph Detached["Detached HEAD State"]
        D["Looking at Commit 2<br/>(read-only view)"]
    end
    
    C4 -.->|"git checkout a1b2c3d"| C2
    C2 -->|"git checkout main"| C4
```

### Restore a File from History

```bash
# Restore a specific file from a previous commit
git checkout a1b2c3d -- analysis.R

# Now analysis.R is the old version
# Stage and commit if you want to keep it
git add analysis.R
git commit -m "Restore analysis.R from previous version"
```

---

## 🛟 Part 6: Common Recovery Scenarios

### "I accidentally deleted a file!"

```bash
# If not committed yet, restore from last commit
git restore deleted_file.R

# If you committed the deletion, restore from before
git checkout HEAD~1 -- deleted_file.R
```

### "I want to see what I had yesterday"

```bash
# Find commits from yesterday
git log --since="yesterday" --until="today"

# Or find by date
git log --after="2024-01-14" --before="2024-01-15"

# Then checkout that version
git checkout a1b2c3d
```

### "I committed to the wrong branch"

```bash
# On wrong branch with new commit:
git log --oneline
# abc1234 (HEAD -> wrong-branch) My new feature  ← This one

# Move to correct branch
git checkout correct-branch

# Cherry-pick the commit
git cherry-pick abc1234

# Go back and remove from wrong branch
git checkout wrong-branch
git reset --hard HEAD~1
```

### "I want to undo everything and start fresh"

```bash
# Reset to last commit (careful: destroys all changes!)
git reset --hard HEAD

# Reset to a specific commit
git reset --hard a1b2c3d
```

---

## 📋 Part 7: The Complete Undo Reference

### Visual Decision Tree

```mermaid
flowchart TD
    Start["I want to undo something"] --> Q1{"Have you<br/>committed yet?"}
    
    Q1 -->|No| Q2{"Have you<br/>staged it?"}
    Q1 -->|Yes| Q3{"Did you push<br/>to remote?"}
    
    Q2 -->|No| A1["git restore filename<br/>(discard changes)"]
    Q2 -->|Yes| A2["git restore --staged filename<br/>(unstage, keep changes)"]
    
    Q3 -->|No| Q4{"Want to change<br/>last commit?"}
    Q3 -->|Yes| A3["git revert commit-hash<br/>(safe undo)"]
    
    Q4 -->|Yes| A4["git commit --amend"]
    Q4 -->|No| A5["git reset --hard HEAD~1<br/>(remove last commit)"]
    
    style A1 fill:#ffcccc
    style A2 fill:#ffffcc
    style A3 fill:#ccffcc
    style A4 fill:#cce5ff
    style A5 fill:#ffcccc
```

### Quick Reference Table

| Situation | Command | Effect |
|-----------|---------|--------|
| Discard unstaged changes | `git restore file.R` | ⚠️ Permanently deletes changes |
| Unstage a file | `git restore --staged file.R` | Moves from staged to unstaged |
| Change last commit message | `git commit --amend -m "new msg"` | Rewrites last commit |
| Add file to last commit | `git add file; git commit --amend` | Modifies last commit |
| Undo a pushed commit | `git revert hash` | Creates new "undo" commit |
| Go back to previous state | `git reset --hard HEAD~1` | ⚠️ Deletes last commit |
| View old version | `git show hash:file.R` | Read-only view |
| Restore old file | `git checkout hash -- file.R` | Replaces current file |

---

## 🎮 Hands-On Practice

### Exercise 1: Viewing Changes

1. Open your `sales-analysis` project from Module 3
2. Modify `analysis.R`:

```r
# Add this line after the summary stats
# Calculate growth rate
growth_rate <- (sales_data$revenue - lag(sales_data$revenue)) / lag(sales_data$revenue)
```

3. **Before staging**, run:
   ```bash
   git diff analysis.R
   ```
4. Stage the file and run:
   ```bash
   git diff --staged
   ```

### Exercise 2: Undoing Mistakes

1. Make a bad change to `analysis.R`:
   ```r
   # Delete everything and write:
   # OOPS I broke everything!
   ```

2. **Don't panic!** Use:
   ```bash
   git restore analysis.R
   ```

3. Check that your file is back to normal

### Exercise 3: Amending a Commit

1. Add and commit a change:
   ```bash
   git add analysis.R
   git commit -m "Add growht rate"  # Note the typo!
   ```

2. Fix the typo:
   ```bash
   git commit --amend -m "Add growth rate calculation"
   ```

3. Verify with:
   ```bash
   git log --oneline -1
   ```

---

## ✅ Knowledge Check

1. **What does `git diff --staged` show?**
   <details>
   <summary>Answer</summary>
   Changes that are staged and will be included in the next commit.
   </details>

2. **How do you discard changes to a file that hasn't been staged?**
   <details>
   <summary>Answer</summary>
   `git restore filename` or right-click → Revert in RStudio
   </details>

3. **What's the difference between `git restore --staged` and `git restore`?**
   <details>
   <summary>Answer</summary>
   `--staged` moves files from staging area back to working directory (keeps changes).
   Without `--staged`, it discards changes entirely.
   </details>

4. **When should you use `git revert` vs `git reset`?**
   <details>
   <summary>Answer</summary>
   Use `revert` for commits you've already pushed (creates new undo commit).
   Use `reset` for local commits you haven't shared (rewrites history).
   </details>

---

## 🎯 Summary

| Task | Command |
|------|---------|
| View unstaged changes | `git diff` |
| View staged changes | `git diff --staged` |
| Discard file changes | `git restore file.R` |
| Unstage a file | `git restore --staged file.R` |
| Modify last commit | `git commit --amend` |
| Undo a pushed commit | `git revert hash` |
| View file at commit | `git show hash:file.R` |

---

## 🚀 What's Next?

You now understand how to track and undo changes. In the next module, we'll learn:

- Creating branches for safe experimentation
- Switching between branches
- Merging your work back together

---

[← Previous: Basic Workflow](03-basic-workflow.md) | [Back to Course Overview](../README.md) | [Next: Branching →](05-branching.md)
