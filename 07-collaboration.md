# Module 7: Team Collaboration

[← Previous: Remote Repositories](06-remote-repositories.md) | [Back to Course Overview](../README.md) | [Next: Best Practices →](08-best-practices.md)

---

## 🎯 Learning Objectives

By the end of this module, you will:

- Understand collaborative Git workflows
- Work with pull requests on GitHub
- Conduct code reviews
- Handle collaboration challenges
- Apply collaboration patterns to research teams

---

## 👥 Part 1: Why Collaborate with Git?

### Traditional Research Collaboration

```
Email chain:
├── analysis_v1_ali.R
├── analysis_v2_mei.R
├── analysis_v2_mei_comments_from_ali.R
├── analysis_final_ali_merged.R
├── analysis_final_ali_merged_v2.R
└── 🤯 WHERE IS THE CURRENT VERSION?!
```

### Git Collaboration

```mermaid
flowchart TB
    subgraph Team["Research Team"]
        A[Dr. Ali]
        M[Dr. Mei]
        N[Naufal]
    end
    
    subgraph GitHub["Central Repository"]
        GH["analysis.R<br/>Single source of truth"]
    end
    
    A <-->|"push/pull"| GH
    M <-->|"push/pull"| GH
    N <-->|"push/pull"| GH
```

**Benefits:**
- Everyone works on the same codebase
- Changes are tracked and attributed
- Conflicts are managed systematically
- Full history of who changed what and why

---

## 🔄 Part 2: Collaborative Workflows

### Workflow 1: Shared Repository (Small Teams)

Best for: Small, trusted teams (2-5 people)

```mermaid
flowchart TD
    A[All team members] --> B[Have write access<br/>to same repo]
    B --> C[Create branches<br/>for features]
    C --> D[Push branches<br/>to origin]
    D --> E[Create Pull Request]
    E --> F[Code review]
    F --> G[Merge to main]
```

**Setup:**
1. Create repository on GitHub
2. Add collaborators: Settings → Collaborators → Add people
3. Each person clones the repository
4. Work on branches, merge via pull requests

### Workflow 2: Fork and Pull (Open Source)

Best for: Open source projects, large teams, external contributors

```mermaid
flowchart TD
    subgraph Original["Original Repository"]
        UP[upstream/main]
    end
    
    subgraph Fork["Your Fork"]
        OR[origin/main]
        FB[feature-branch]
    end
    
    subgraph Local["Your Computer"]
        LM[local/main]
        LF[local/feature]
    end
    
    UP -.->|"1. Fork"| OR
    OR -->|"2. Clone"| LM
    LM -->|"3. Branch"| LF
    LF -->|"4. Push"| FB
    FB -.->|"5. Pull Request"| UP
```

**Setup:**
1. Fork the repository on GitHub
2. Clone your fork locally
3. Add upstream remote
4. Create feature branches
5. Submit pull requests to original repo

---

## 📤 Part 3: Pull Requests (PRs)

A **Pull Request** (or Merge Request in GitLab) is a proposal to merge your changes into another branch.

### Creating a Pull Request

**Step 1: Push your branch to GitHub**

```bash
git checkout -b feature/add-analysis
# ... make changes and commit ...
git push -u origin feature/add-analysis
```

**Step 2: Create PR on GitHub**

After pushing, GitHub shows a prompt:

```
┌─────────────────────────────────────────────────────────────┐
│ feature/add-analysis had recent pushes                      │
│                                                             │
│ [Compare & pull request]  ← Click this                     │
└─────────────────────────────────────────────────────────────┘
```

Or go to: **Pull requests → New pull request**

**Step 3: Fill in the PR details**

```
┌─────────────────────────────────────────────────────────────┐
│ Open a pull request                                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ base: main ← ... compare: feature/add-analysis             │
│                                                             │
│ Title:                                                      │
│ ┌─────────────────────────────────────────────────────────┐│
│ │ Add sensitivity analysis for age groups                 ││
│ └─────────────────────────────────────────────────────────┘│
│                                                             │
│ Description:                                                │
│ ┌─────────────────────────────────────────────────────────┐│
│ │ ## What                                                 ││
│ │ Added sensitivity analysis stratified by age groups    ││
│ │                                                         ││
│ │ ## Why                                                  ││
│ │ Reviewer requested age-stratified results              ││
│ │                                                         ││
│ │ ## Testing                                              ││
│ │ Ran analysis on full dataset, results in outputs/      ││
│ └─────────────────────────────────────────────────────────┘│
│                                                             │
│ Reviewers:  [+ Add]                                        │
│ Assignees:  [+ Add]                                        │
│                                                             │
│                           [Create pull request]             │
└─────────────────────────────────────────────────────────────┘
```

### Anatomy of a Good Pull Request

| Element | Purpose | Example |
|---------|---------|---------|
| **Title** | Brief description | "Add age-stratified analysis" |
| **Description** | Context and details | What changed, why, how to test |
| **Linked Issues** | Connect to tasks | "Closes #42" |
| **Reviewers** | Who should review | Your supervisor or collaborator |
| **Labels** | Categorization | "enhancement", "documentation" |

### PR Description Template for Research

```markdown
## Summary
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New analysis/feature
- [ ] Documentation update
- [ ] Code refactoring

## Changes Made
- List specific changes
- Include file names if helpful

## Testing Done
- How did you verify this works?
- What outputs did you check?

## Related Issues
Closes #XX (if applicable)

## Checklist
- [ ] Code runs without errors
- [ ] Output files are correct
- [ ] Documentation updated
```

---

## 👀 Part 4: Code Reviews

Code review is when collaborators examine your changes before merging.

### Why Review R Code?

| Benefit | Example |
|---------|---------|
| **Catch bugs** | "This filter removes valid data" |
| **Improve logic** | "You could use `case_when()` instead" |
| **Share knowledge** | "I didn't know about this function!" |
| **Maintain standards** | "Let's keep the variable naming consistent" |
| **Ensure reproducibility** | "This hardcoded path won't work on my machine" |

### The Review Process

```mermaid
flowchart LR
    A[Author creates PR] --> B[Reviewers assigned]
    B --> C[Review code changes]
    C --> D{Approval?}
    D -->|Changes requested| E[Author updates]
    E --> C
    D -->|Approved| F[Merge PR]
```

### Reviewing in GitHub

1. Open the pull request
2. Go to **"Files changed"** tab
3. Review the diff
4. Add comments by clicking the `+` next to line numbers

```
┌─────────────────────────────────────────────────────────────┐
│ Files changed (2)                                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ analysis.R                                                  │
│ ─────────────────────────────────────────────────────────── │
│  10   # Calculate statistics                                │
│  11   results <- data |>                                    │
│  12     group_by(region) |>                                │
│ +13 +   summarise(mean = mean(value))  ←── Click + to comment│
│                                                             │
│ ┌─────────────────────────────────────────────────────────┐│
│ │ 💬 Add comment here:                                    ││
│ │ Should we also include median for robustness?           ││
│ │                                                         ││
│ │ [Add single comment] [Start a review]                   ││
│ └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
```

### Types of Review Comments

| Type | When to Use | Example |
|------|-------------|---------|
| **Question** | Need clarification | "Why did you use median here?" |
| **Suggestion** | Propose alternative | "Consider using `across()` for multiple columns" |
| **Nitpick** | Minor style issue | "Nit: extra space here" |
| **Blocker** | Must fix before merge | "This will error with missing data" |
| **Praise** | Good work! | "Nice approach to handling outliers!" |

### Submitting Your Review

After commenting, submit your review:

```
┌─────────────────────────────────────────────────────────────┐
│ Finish your review                                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ ○ Comment                                                   │
│   Submit general feedback without approval                  │
│                                                             │
│ ○ Approve                                                   │
│   Submit feedback and approve merging                       │
│                                                             │
│ ○ Request changes                                           │
│   Submit feedback that must be addressed                    │
│                                                             │
│ Summary:                                                    │
│ ┌─────────────────────────────────────────────────────────┐│
│ │ Looks good! Just one question about the median.         ││
│ └─────────────────────────────────────────────────────────┘│
│                                                             │
│                               [Submit review]               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔀 Part 5: Merging Pull Requests

Once approved, the PR can be merged.

### Merge Options

```mermaid
flowchart LR
    subgraph Options["GitHub Merge Options"]
        A["Merge commit<br/>Keep all commits + merge commit"]
        B["Squash and merge<br/>Combine into one commit"]
        C["Rebase and merge<br/>Linear history"]
    end
```

| Option | Best For | Result |
|--------|----------|--------|
| **Merge commit** | Keeping full history | All commits preserved |
| **Squash and merge** | Clean history | One commit per PR |
| **Rebase and merge** | Linear history | No merge commit |

### After Merging

**On GitHub:**
- PR shows as "Merged"
- Branch can be deleted

**On Your Computer:**

```bash
# Switch to main
git checkout main

# Pull the merged changes
git pull

# Delete the local feature branch
git branch -d feature/add-analysis

# Delete the remote branch (if not auto-deleted)
git push origin --delete feature/add-analysis
```

---

## 🔄 Part 6: Keeping Your Fork Updated

If you forked a repository, you need to sync with the original.

### Add Upstream Remote

```bash
# Add the original repository as "upstream"
git remote add upstream https://github.com/original-owner/repo.git

# Verify remotes
git remote -v
# origin    https://github.com/your-username/repo.git (fetch)
# origin    https://github.com/your-username/repo.git (push)
# upstream  https://github.com/original-owner/repo.git (fetch)
# upstream  https://github.com/original-owner/repo.git (push)
```

### Sync Your Fork

```bash
# Fetch from upstream
git fetch upstream

# Switch to main
git checkout main

# Merge upstream changes
git merge upstream/main

# Push to your fork
git push origin main
```

```mermaid
flowchart LR
    UP[upstream/main] -->|"fetch"| LR[Local repo]
    LR -->|"merge"| LM[local/main]
    LM -->|"push"| OR[origin/main]
```

---

## 🤝 Part 7: Team Scenarios

### Scenario 1: Two Researchers, Same Project

```mermaid
flowchart TD
    subgraph Setup["Initial Setup"]
        A1[Create repo on GitHub]
        A2[Add collaborator]
        A3[Both clone repo]
    end
    
    subgraph Workflow["Daily Workflow"]
        B1[Pull before starting]
        B2[Work on separate branches]
        B3[Push branches]
        B4[Create PRs]
        B5[Review each other's work]
        B6[Merge to main]
    end
    
    Setup --> Workflow
```

**Communication Tips:**
- Assign yourself to issues before working
- Use PR descriptions to explain changes
- Mention collaborators with `@username`
- Use branch naming conventions

### Scenario 2: Supervisor Reviews Student Work

```mermaid
flowchart TD
    S[Student] -->|"Creates PR"| PR[Pull Request]
    PR -->|"Notifies"| SUP[Supervisor]
    SUP -->|"Reviews & comments"| PR
    PR -->|"Student addresses"| S
    SUP -->|"Approves"| M[Merge]
```

**Setting Up:**
1. Create repository under organization or student account
2. Add supervisor as collaborator with write access
3. Protect main branch to require reviews

**Branch Protection Rules:**
- Settings → Branches → Add rule
- Require pull request before merging
- Require approval from supervisor

### Scenario 3: Lab Team with Multiple Projects

```
Organization: my-research-lab
├── project-covid-analysis/
│   ├── Collaborators: Ali, Mei, Naufal
│   └── Branches: main, data-cleaning, analysis
├── project-dengue-surveillance/
│   ├── Collaborators: Mei, Siti
│   └── Branches: main, feature/dashboard
└── shared-utilities/
    └── Collaborators: Everyone
```

---

## 🎮 Hands-On Practice: Collaborative Workflow

### Exercise: Simulating Collaboration

You'll simulate collaboration by creating a PR and reviewing it yourself.

**Step 1: Create a Feature Branch**

```bash
git checkout main
git pull
git checkout -b feature/improve-documentation
```

**Step 2: Make Changes**

Update `README.md`:

```markdown
## Recent Updates

- Added sensitivity analysis for age groups
- Improved data cleaning pipeline
```

**Step 3: Commit and Push**

```bash
git add README.md
git commit -m "Update README with recent changes"
git push -u origin feature/improve-documentation
```

**Step 4: Create Pull Request on GitHub**

1. Go to your repository on GitHub
2. Click "Compare & pull request"
3. Fill in title and description
4. Create the PR

**Step 5: Review Your Own PR**

1. Go to "Files changed"
2. Add a comment: "Should we add more detail about the methods?"
3. Submit review as "Comment"

**Step 6: Respond and Merge**

1. Reply to your own comment
2. Approve the PR
3. Click "Merge pull request"
4. Delete the branch

**Step 7: Clean Up Locally**

```bash
git checkout main
git pull
git branch -d feature/improve-documentation
```

---

## 🚨 Part 8: Handling Collaboration Challenges

### Challenge: Merge Conflicts from Collaborators

**Scenario:** You and a colleague both edited the same file.

```bash
git pull
# Auto-merging analysis.R
# CONFLICT (content): Merge conflict in analysis.R
```

**Solution:**

```bash
# 1. Open the file and resolve conflicts
# 2. Look for <<<<<<, ======, >>>>>>

# 3. Edit to resolve
# 4. Stage and commit
git add analysis.R
git commit -m "Merge: resolve conflict in analysis"

# 5. Push
git push
```

### Challenge: Working on the Same Feature

**Scenario:** Two people need to work on related code.

**Solution:** Communicate and coordinate!

```mermaid
flowchart TD
    A[Discuss who does what] --> B[Create separate branches]
    B --> C[Work on different files/functions]
    C --> D[One person merges first]
    D --> E[Second person pulls, resolves conflicts]
    E --> F[Second person merges]
```

### Challenge: Someone Pushed to Main Directly

**Scenario:** A team member pushed directly without a PR.

**Prevention:** Enable branch protection rules

**Settings → Branches → Branch protection rules → Add rule:**
- Branch name: `main`
- ☑ Require a pull request before merging
- ☑ Require approvals

---

## ✅ Knowledge Check

1. **What is a pull request?**
   <details>
   <summary>Answer</summary>
   A proposal to merge changes from one branch into another, allowing for code review and discussion.
   </details>

2. **What's the difference between "origin" and "upstream"?**
   <details>
   <summary>Answer</summary>
   Origin is your remote repository (usually your fork). Upstream is the original repository you forked from.
   </details>

3. **Why do code reviews?**
   <details>
   <summary>Answer</summary>
   To catch bugs, share knowledge, maintain code quality, and ensure reproducibility.
   </details>

4. **How do you keep a fork synchronized?**
   <details>
   <summary>Answer</summary>
   Fetch from upstream, merge upstream/main into local main, then push to origin.
   </details>

---

## 🎯 Summary

| Task | Action |
|------|--------|
| Create PR | Push branch, click "Compare & pull request" |
| Review PR | Go to Files changed, add comments |
| Merge PR | Click "Merge pull request" |
| Sync fork | `git fetch upstream && git merge upstream/main` |
| Add collaborator | Settings → Collaborators |

### Collaboration Workflow

```mermaid
flowchart LR
    A[Create branch] --> B[Make changes]
    B --> C[Push branch]
    C --> D[Create PR]
    D --> E[Review]
    E --> F[Merge]
    F --> G[Pull main]
    G --> A
```

---

## 🚀 What's Next?

In the final module, we'll cover best practices:

- .gitignore for R projects
- Project organization
- Commit message conventions
- Tips for reproducible research

---

[← Previous: Remote Repositories](06-remote-repositories.md) | [Back to Course Overview](../README.md) | [Next: Best Practices →](08-best-practices.md)
