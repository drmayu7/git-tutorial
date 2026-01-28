# Module 5: Branching - Safe Experimentation

[← Previous: Understanding Changes](04-understanding-changes.md) | [Back to Course Overview](../README.md) | [Next: Remote Repositories →](06-remote-repositories.md)

---

## 🎯 Learning Objectives

By the end of this module, you will:

- Understand what branches are and why they're powerful
- Create, switch, and delete branches
- Merge branches together
- Resolve merge conflicts
- Apply branching strategies to your R research workflow

---

## 🌳 Part 1: What Are Branches?

### The Problem: Fear of Breaking Things

Have you ever wanted to try a different statistical approach but were afraid of breaking your working analysis?

```r
# Your working analysis.R
model <- lm(outcome ~ predictor1 + predictor2, data = df)

# You want to try:
model <- glm(outcome ~ predictor1 + predictor2, data = df, family = "binomial")

# But what if it doesn't work?
# Do you create analysis_v2.R? analysis_experimental.R?
```

### The Solution: Branches

A **branch** is an independent line of development. Think of it as a parallel universe for your code.

```mermaid
gitGraph
    commit id: "Working analysis"
    commit id: "Add data cleaning"
    branch try-glm
    checkout try-glm
    commit id: "Try GLM model"
    commit id: "Adjust parameters"
    checkout main
    commit id: "Fix typo in main"
    checkout try-glm
    commit id: "GLM working!"
    checkout main
    merge try-glm id: "Merge GLM"
```

**Key insight:** Your main code stays safe while you experiment on a branch.

### R Analogy

```r
# Without branches (what you might do now):
analysis_main.R
analysis_try_glm.R
analysis_try_gam.R
analysis_back_to_lm_but_different.R

# With Git branches:
# One file (analysis.R) on different branches:
# main           → Working linear model
# try-glm        → Experimenting with GLM
# try-gam        → Experimenting with GAM
# All isolated, all tracked, easy to switch
```

---

## 📋 Part 2: Understanding the Default Branch

When you create a Git repository, you start with one branch called **`main`** (or `master` in older setups).

```mermaid
gitGraph
    commit id: "Initial commit"
    commit id: "Second commit"
    commit id: "Third commit" tag: "HEAD → main"
```

- **HEAD** = Where you are now
- **main** = The default branch name
- Commits on `main` are typically your stable, working code

### Checking Your Current Branch

**RStudio:**
Look at the Git pane—current branch is shown in the dropdown:

```
┌─────────────────────────────────────────────────────────────┐
│ Git                                                         │
├─────────────────────────────────────────────────────────────┤
│ Branch: [main ▼]    ← Current branch                       │
│                                                             │
│ [Commit] [Pull ↓] [Push ↑] [History] [More ▼]              │
└─────────────────────────────────────────────────────────────┘
```

**Command Line:**

```bash
# Show current branch
git branch

# Output:
* main         ← Asterisk shows current branch
  experiment
  feature-viz
```

---

## ➕ Part 3: Creating Branches

### Method 1: RStudio

1. In the Git pane, click the branch dropdown
2. Click **"New Branch"**
3. Enter a name (e.g., `try-glm-model`)
4. Click **"Create"**

```
┌─────────────────────────────────────────────────────────────┐
│ New Branch                                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ Name: try-glm-model                                         │
│ ┌─────────────────────────────────────────┐                │
│ │ try-glm-model                           │                │
│ └─────────────────────────────────────────┘                │
│                                                             │
│ Remote: (None)                                              │
│                                                             │
│ ☑ Sync branch with remote    ← Usually check this          │
│                                                             │
│                    [Create]  [Cancel]                       │
└─────────────────────────────────────────────────────────────┘
```

### Method 2: Command Line

```bash
# Create a new branch
git branch try-glm-model

# Create AND switch to new branch (more common)
git checkout -b try-glm-model

# Modern syntax (Git 2.23+)
git switch -c try-glm-model
```

### What Happens When You Create a Branch?

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C" tag: "main, try-glm-model"
```

Both branches point to the same commit—they're identical until you make changes.

### Branch Naming Conventions

| Pattern | Example | Use Case |
|---------|---------|----------|
| `feature/name` | `feature/add-visualization` | New functionality |
| `fix/name` | `fix/date-parsing` | Bug fixes |
| `experiment/name` | `experiment/try-random-forest` | Trying new approaches |
| `analysis/name` | `analysis/sensitivity` | Analysis variations |

**Good branch names:**
- Descriptive: `add-age-stratification`
- Lowercase with hyphens: `fix-missing-values`
- Short but meaningful: `refactor-cleaning`

**Avoid:**
- Spaces: `my branch` ❌
- Special characters: `feature@2.0` ❌
- Vague names: `test`, `new`, `stuff` ❌

---

## 🔄 Part 4: Switching Branches

### Method 1: RStudio

1. Click the branch dropdown in the Git pane
2. Select the branch you want

```
┌─────────────────────────────────────────────────────────────┐
│ Branch: [main ▼]                                            │
├─────────────────────────────────────────────────────────────┤
│ main                    ← Click to switch                  │
│ try-glm-model                                               │
│ add-visualization                                           │
│ ─────────────────────                                       │
│ + New Branch                                                │
└─────────────────────────────────────────────────────────────┘
```

### Method 2: Command Line

```bash
# Switch to existing branch
git checkout try-glm-model

# Modern syntax (Git 2.23+)
git switch try-glm-model

# List all branches
git branch -a
```

### What Happens When You Switch?

Your working directory **instantly changes** to match that branch's files.

```mermaid
flowchart LR
    subgraph Main["Branch: main"]
        M["analysis.R contains:<br/>lm() model"]
    end
    
    subgraph GLM["Branch: try-glm-model"]
        G["analysis.R contains:<br/>glm() model"]
    end
    
    Main <-->|"git switch"| GLM
```

**RStudio will update:**
- All file contents
- The files shown in the Files pane
- The Git pane status

### ⚠️ Important: Uncommitted Changes

If you have uncommitted changes and try to switch branches:

```bash
git switch other-branch
# error: Your local changes would be overwritten by checkout.
# Please commit your changes or stash them before you switch branches.
```

**Solutions:**

1. **Commit your changes:**
   ```bash
   git add .
   git commit -m "WIP: save progress before switching"
   ```

2. **Stash your changes** (temporary storage):
   ```bash
   git stash
   git switch other-branch
   # ... do work ...
   git switch original-branch
   git stash pop  # Restore your changes
   ```

3. **Discard your changes** (if you don't need them):
   ```bash
   git restore .
   git switch other-branch
   ```

---

## 🔀 Part 5: Merging Branches

When your experiment succeeds, you'll want to bring those changes into your main branch.

### The Merge Process

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch experiment
    checkout experiment
    commit id: "C: Try new approach"
    commit id: "D: Refine approach"
    checkout main
    commit id: "E: Unrelated fix"
    merge experiment id: "F: Merge experiment"
```

### Method 1: RStudio

1. Switch to the branch you want to merge **into** (usually `main`)
2. Click **"More"** in the Git pane
3. Select **"Merge Branch"** (or use Terminal)

### Method 2: Command Line

```bash
# Step 1: Switch to the target branch (usually main)
git checkout main

# Step 2: Merge the other branch into it
git merge try-glm-model

# Step 3: (Optional) Delete the merged branch
git branch -d try-glm-model
```

### Types of Merges

#### Fast-Forward Merge

When main hasn't changed since you branched:

```mermaid
gitGraph
    commit id: "A"
    commit id: "B" tag: "main was here"
    branch experiment
    checkout experiment
    commit id: "C"
    commit id: "D" tag: "experiment"
    checkout main
    merge experiment tag: "main moves forward"
```

Git simply moves the `main` pointer forward. No merge commit needed.

#### Three-Way Merge

When both branches have new commits:

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch experiment
    checkout experiment
    commit id: "C"
    checkout main
    commit id: "D"
    checkout experiment
    commit id: "E"
    checkout main
    merge experiment id: "F: Merge commit"
```

Git creates a **merge commit** that combines both lines of history.

---

## ⚔️ Part 6: Handling Merge Conflicts

Sometimes Git can't automatically merge because both branches changed the same lines.

### What Causes Conflicts?

```mermaid
flowchart TB
    subgraph Conflict["Same File, Same Lines, Different Changes"]
        Main["main: mean(x)"]
        Branch["branch: median(x)"]
    end
    
    Main --> |"Git can't decide"| CONFLICT["MERGE CONFLICT"]
    Branch --> CONFLICT
```

### What a Conflict Looks Like

```r
# analysis.R after merge conflict

# Calculate central tendency
<<<<<<< HEAD
summary_stat <- mean(data$value)
=======
summary_stat <- median(data$value)
>>>>>>> try-median
```

| Marker | Meaning |
|--------|---------|
| `<<<<<<< HEAD` | Start of your current branch's version |
| `=======` | Separator |
| `>>>>>>> branch-name` | End of incoming branch's version |

### Resolving Conflicts in RStudio

1. **Open the conflicted file** (marked with a `C` in Git pane)
2. **You'll see the conflict markers**
3. **Edit the file** to choose what you want:

```r
# Choose one version:
summary_stat <- mean(data$value)

# Or combine them:
summary_stat <- list(
  mean = mean(data$value),
  median = median(data$value)
)

# Or write something completely new
```

4. **Remove all conflict markers** (`<<<<<<<`, `=======`, `>>>>>>>`)
5. **Save the file**
6. **Stage and commit**:

```bash
git add analysis.R
git commit -m "Resolve conflict: keep both mean and median"
```

### Resolving Conflicts: Command Line

```bash
# After a conflict, check which files are affected
git status
# both modified: analysis.R

# Edit the file to resolve
# Then mark as resolved
git add analysis.R

# Complete the merge
git commit -m "Merge: resolve conflict in analysis.R"
```

### Visual Merge Tools

```bash
# Open a visual merge tool
git mergetool

# In RStudio: Install 'diffr' or use built-in viewer
```

---

## 🎮 Hands-On Practice: Complete Branching Workflow

Let's practice the entire workflow with a realistic scenario.

### Scenario: Testing a New Analysis Approach

**Step 1: Ensure you're on main with clean state**

```bash
git checkout main
git status
# Should show: nothing to commit, working tree clean
```

**Step 2: Create a feature branch**

```bash
git checkout -b analysis/try-glm
```

**Step 3: Make changes on the branch**

Edit `analysis.R`:

```r
# Replace the linear model with GLM
# Change from:
model <- lm(revenue ~ month, data = sales_data)

# To:
model <- glm(revenue ~ month, data = sales_data, family = gaussian)
summary(model)
```

**Step 4: Commit your changes**

```bash
git add analysis.R
git commit -m "Try GLM model instead of lm"
```

**Step 5: Make another change**

```r
# Add model diagnostics
plot(model)
```

```bash
git add analysis.R
git commit -m "Add model diagnostic plots"
```

**Step 6: Switch back to main**

```bash
git checkout main
# Notice: analysis.R now has the OLD code (lm model)
```

**Step 7: Make a fix on main**

```r
# Fix a typo in a comment
# Chart → Chart title
```

```bash
git add analysis.R
git commit -m "Fix typo in comment"
```

**Step 8: Merge your experiment**

```bash
# Still on main
git merge analysis/try-glm
# This creates a merge commit
```

**Step 9: Clean up**

```bash
# Delete the merged branch
git branch -d analysis/try-glm
```

**Step 10: View the result**

```bash
git log --oneline --graph
```

```
*   a1b2c3d (HEAD -> main) Merge branch 'analysis/try-glm'
|\
| * e4f5g6h Add model diagnostic plots
| * h7i8j9k Try GLM model instead of lm
* | k0l1m2n Fix typo in comment
|/
* n3o4p5q Initial analysis
```

🎉 **Congratulations!** You've completed a full branching workflow!

---

## 📊 Part 7: Branching Strategies for Research

### Strategy 1: Feature Branches

Best for: **Most research projects**

```mermaid
gitGraph
    commit id: "Main analysis"
    branch feature/add-viz
    commit id: "Start viz"
    commit id: "Complete viz"
    checkout main
    merge feature/add-viz
    branch feature/sensitivity
    commit id: "Sensitivity analysis"
    checkout main
    merge feature/sensitivity
```

**Rules:**
- `main` always has working code
- Create a branch for each new feature/analysis
- Merge back when complete and tested

### Strategy 2: Environment Branches

Best for: **Papers with multiple revisions**

```mermaid
gitGraph
    commit id: "Initial draft"
    branch revision-1
    commit id: "Address reviewer 1"
    commit id: "Address reviewer 2"
    checkout main
    merge revision-1 tag: "Resubmit"
    branch revision-2
    commit id: "Minor revisions"
    checkout main
    merge revision-2 tag: "Accepted!"
```

### Strategy 3: Experimental Branches

Best for: **Comparing multiple approaches**

```mermaid
gitGraph
    commit id: "Base analysis"
    branch method/linear
    commit id: "Linear model"
    checkout main
    branch method/gam
    commit id: "GAM model"
    checkout main
    branch method/rf
    commit id: "Random Forest"
    checkout main
    merge method/gam id: "GAM chosen"
```

---

## 🗑️ Part 8: Deleting Branches

### Safe Delete (Merged Branches)

```bash
# Delete a branch that's been merged
git branch -d feature-branch

# This will fail if branch has unmerged changes
```

### Force Delete (Unmerged Branches)

```bash
# Delete even if unmerged (use with caution!)
git branch -D abandoned-experiment
```

### Delete Remote Branch

```bash
git push origin --delete feature-branch
```

### List and Clean Up

```bash
# List all branches
git branch -a

# List merged branches (safe to delete)
git branch --merged

# Delete all merged branches (except main)
git branch --merged | grep -v main | xargs git branch -d
```

---

## ✅ Knowledge Check

1. **What is a branch?**
   <details>
   <summary>Answer</summary>
   An independent line of development that allows you to work on features/experiments without affecting the main code.
   </details>

2. **What command creates and switches to a new branch?**
   <details>
   <summary>Answer</summary>
   `git checkout -b branch-name` or `git switch -c branch-name`
   </details>

3. **What are merge conflict markers?**
   <details>
   <summary>Answer</summary>
   `<<<<<<< HEAD`, `=======`, and `>>>>>>> branch-name` - they show where Git couldn't automatically merge.
   </details>

4. **Which branch should you be on when running `git merge feature`?**
   <details>
   <summary>Answer</summary>
   You should be on the branch you want to merge INTO (usually `main`).
   </details>

---

## 🎯 Summary

| Task | Command |
|------|---------|
| Create branch | `git branch name` |
| Create & switch | `git checkout -b name` |
| Switch branch | `git checkout name` |
| List branches | `git branch` |
| Merge branch | `git merge branch-name` |
| Delete branch | `git branch -d name` |
| Force delete | `git branch -D name` |

### The Branching Workflow

```mermaid
flowchart TD
    A[Start on main] --> B[Create feature branch]
    B --> C[Work on feature]
    C --> D[Commit changes]
    D --> E{Done?}
    E -->|No| C
    E -->|Yes| F[Switch to main]
    F --> G[Merge feature branch]
    G --> H[Delete feature branch]
    H --> I[Continue on main]
```

---

## 🚀 What's Next?

You've mastered local Git! In the next module, we'll:

- Connect to GitHub
- Push your code to the cloud
- Clone existing repositories
- Collaborate with others

---

[← Previous: Understanding Changes](04-understanding-changes.md) | [Back to Course Overview](../README.md) | [Next: Remote Repositories →](06-remote-repositories.md)
