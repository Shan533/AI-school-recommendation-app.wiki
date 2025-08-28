# Stacked PR Workflow (Using Graphite CLI)

## Table of Contents 📑

1. [Purpose](#-purpose)
2. [When to Use Stacked PRs](#-when-to-use-stacked-prs)
3. [Visual Model](#-visual-model)
4. [How to Stack PRs](#-how-to-stack-prs)
   - [Start from Up-to-Date main](#1-start-from-up-to-date-main)
   - [Create the First Layer](#2-create-the-first-layer-base)
   - [Create the Next Layer](#3-create-the-next-layer)
   - [Keep Stacking](#4-keep-stacking)
5. [Commit as Usual](#-commit-as-usual)
6. [Submit and View Stack](#️-submit-and-view-stack)
   - [Submit All PRs](#️-submit-all-prs)
   - [View Your Stack](#-view-your-stack)
   - [Update PR Details and Test Plan](#-update-pr-details-and-test-plan)
7. [Handling PR Feedback and Updates](#-handling-pr-feedback-and-updates)
   - [Making Changes After PR Creation](#making-changes-after-pr-creation)
   - [Update Test Plan After Changes](#update-test-plan-after-changes)
   - [Re-request Review](#re-request-review)
   - [Rebasing and Syncing with Main](#rebasing-and-syncing-with-main)
8. [Merging Strategy](#-merging-strategy)
   - [After PR Approval](#after-pr-approval)
9. [Tips](#-tips)

---

### 🚀 Purpose

This guide explains how to create and manage stacked pull requests (PRs) using the `gt` CLI from Graphite. It is designed to extend our [main Git Commit Workflow](Commit-Workflow) and help teams build clean, reviewable layers of changes.

---

### 🔧 When to Use Stacked PRs

* You are working on a large feature split into steps
* You want to get early feedback on one part while continuing the next
* You are building features that depend on an unmerged base branch

---

### 📊 Visual Model

```
main
  └── PR A (feature-setup)     # gt create -m "feat: setup login UI"
      └── PR B (feature-api)       # gt create -m "feat: hook up login API"
          └── PR C (feature-errors)  # gt create -m "feat: login error UI"
```

Each PR builds on the previous one.

---

### 🔹 How to Stack PRs

#### 1. **Start from Up-to-Date `main`**

```bash
git checkout main
git pull origin main
```

#### 2. **Create the First Layer (Base)**

```bash
gt create -m "feat: setup login UI #101"
```

> This creates a new branch, commits, and submits PR A.

#### 3. **Create the Next Layer**

```bash
gt create -m "feat: hook up login API #102"
```

> This automatically stacks PR B on top of A.

#### 4. **Keep Stacking**

```bash
gt create -m "feat: add login error UI #103"
```

---

### 📈 Commit as Usual

Within each branch, commit your changes normally:

```bash
git add .
git commit -m "refactor: extract login logic #102"
```

---

### 🛠️ Submit and View Stack

#### ✉️ Submit All PRs

```bash
gt submit
```

#### 🔍 View Your Stack

```bash
gt stack
```

Shows all stacked PRs, their order, and status.

#### 📝 Update PR Details and Test Plan

After submitting, update each PR with proper documentation:

1. **Edit PR Description** (on GitHub web interface)
   - Follow our [PR creation template](PR-Review-Guidelines#pr-title-and-description)
   - Add screenshots and testing evidence
   - Update test plan with specific scenarios

2. **Request Reviews**
   - Tag reviewers and add labels via GitHub interface
   
3. **Monitor Review Status**

4. **Address Comments or Rebase and Merge**
   - Follow next steps

---

### 🔄 Handling PR Feedback and Updates

#### Making Changes After PR Creation

1. **For the Current Branch**
   ```bash
   # Option 1: Amend to previous commit (recommended for small fixes)
   git add .
   git commit --amend --no-edit  # keeps the same commit message
   # or
   git commit --amend -m "feat: updated commit message #102"
   
   # Option 2: New commit (for substantial changes)
   git add .
   git commit -m "fix: address review feedback #102"
   
   # Update the PR
   gt submit
   ```

2. **Update Test Plan After Changes**
   - Edit PR description on GitHub to reflect new changes
   - Add new screenshots if UI was modified
   - Update testing checklist with additional scenarios
   - See [PR Review Guidelines](PR-Review-Guidelines#required-content) for requirements

3. **Re-request Review**
   ```bash
   # After updating PR, request re-review
   gh pr ready  # if PR was in draft
   # Ping reviewers in PR comments about updates
   ```

4. **If Changes Affect Lower Branches in Stack**
   ```bash
   # After making changes to a lower branch
   gt restack
   # This updates all dependent branches automatically
   ```

#### Rebasing and Syncing with Main

1. **Rebase Entire Stack on Latest Main**
   ```bash
   git checkout main
   git pull origin main
   gt rebase --onto main
   ```

2. **Handle Conflicts During Rebase**
   ```bash
   # When conflicts occur
   git status  # see conflicted files
   # Resolve conflicts manually
   git add .
   git rebase --continue
   
   # Update stack after resolving
   gt restack
   ```

### 🚀 Merging Strategy

#### After PR Approval

1. **Check Stack Status**
   ```bash
   gt stack
   # Ensure all PRs in stack are approved
   ```

2. **Merge from Bottom to Top**
   ```bash
   # Merge the first PR (base of stack)
   gt merge  # while on the base branch
   
   # Move to next branch and rebase
   gt down  # move to next branch in stack
   gt rebase --onto main
   gt merge
   
   # Repeat for all branches in stack
   ```

3. **Clean Up After Merge**
   ```bash
   gt delete  # removes merged branches
   git checkout main
   git pull origin main
   ```

### 🎉 Tips

* Keep each PR small and focused
* Include the issue number in each commit and PR title
* Rebase frequently to avoid conflicts
* Always rebase before requesting final review
* Merge PRs in order from bottom to top of the stack
* Use `gt restack` after any changes to maintain stack integrity

---

**Related Documents**:
- [Commit Workflow](Commit-Workflow) - Basic Git and commit conventions
- [PR & Review Guidelines](PR-Review-Guidelines) - Standards for pull requests and code review
- [Development Extensions](Development-Extensions) - Tools to help with PR workflow

Let me know if you want to add code review rules, CI behavior, or Graphite web UI usage in this guide ✨