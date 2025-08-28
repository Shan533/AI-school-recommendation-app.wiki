# Graphite + Git Commit Workflow (for Team Collaboration) ✨

## Table of Contents 📑

1. [Purpose](#-purpose)
2. [Setup (One-Time)](#-setup-one-time)
3. [Daily Workflow Options](#-daily-workflow-options)
   - [Option A: Using Graphite](#option-a--using-graphite-stacked-pr-workflow)
   - [Option B: Standard Git Flow](#option-b--standard-git-flow-single-pr)
4. [Commit Message Rules](#-commit-message-rules)
   - [Examples](#-examples)
   - [Common Types](#-common-types)
5. [Rules of Thumb](#-rules-of-thumb-team-guidelines)
6. [Handling PR Reviews and Updates](#-handling-pr-reviews-and-updates)
   - [After Creating a PR](#after-creating-a-pr)
7. [Merging Strategy](#-merging-strategy)
   - [Before Merging](#before-merging)
   - [Merge Options](#merge-options)
   - [Post-Merge Cleanup](#post-merge-cleanup)
8. [Optional Tools](#-optional-tools)

---

### 🚀 Purpose

This doc describes a clean and scalable Git + Graphite (`gt`) workflow for managing commits and pull requests in a collaborative team environment. Ideal for fast-moving feature development.

It supports two modes:

* **Standard Git** (no Graphite): for simple one-branch features or hotfixes
* **Graphite CLI (`gt`)**: for stacked PR workflows and cleaner organization (recommended)

---

### 🔹 Setup (One-Time)

1. **Install Graphite CLI (optional but recommended)**:

   ```bash
   brew install withgraphite/tap/graphite
   # or
   npm install -g @withgraphite/graphite-cli@stable
   ```

2. **Authenticate with GitHub**:

   ```bash
   gt auth --token <your_token>  # get token from https://app.graphite.dev/activate
   ```

3. **Ensure GitHub is connected.**

---

### 🔄 Daily Workflow Options

#### Option A: ✨ Using Graphite (Stacked PR Workflow)

**Recommended for multi-step features.**

1. **Start a Stack**

   ```bash
   git checkout main
   git pull origin main
   gt create -m "feat: set up login UI #123"
   ```

2. **Stack New Changes**

   ```bash
   gt create -m "feat: hook up login API #124"
   ```

3. **Commit Normally**

   ```bash
   git add .
   git commit -m "refactor: improve login error handling #124"
   ```

4. **Submit Stack**

   ```bash
   gt submit
   gt stack  # to view
   ```

> For full guide, see: [Stacked PR Workflow](Stacked-PR-Workflow)

---

#### Option B: 💡 Standard Git Flow (Single PR)

1. **Start from Main**

   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/login-ui
   ```

2. **Commit Code**

   ```bash
   git add .
   git commit -m "feat: add login form layout #201"
   ```

3. **Push & Create PR**

   ```bash
   git push origin feature/login-ui
   ```

---

### 📃 Commit Message Rules

Use this format for all commits and PR titles:

```
<type>(optional-scope): <description> #<issue-number>
```

#### ✨ Examples:

```bash
feat(login): add email input validation #145
fix(auth): prevent token expiration crash #151
chore: update dependencies #159
refactor: extract auth logic to helper #142
docs(readme): add Graphite usage guide #168
```

#### 💡 Common types:

* `feat`: new feature
* `fix`: bug fix
* `chore`: tooling/config changes
* `refactor`: internal code change (no user-facing effect)
* `docs`: documentation change
* `test`: add or fix tests

> ✨ Always end your commit message with the related issue number using `#<number>` (e.g. `#123`)

---

### 🚧 Rules of Thumb (Team Guidelines)

| Guideline       | Description                                                   |
| --------------- | ------------------------------------------------------------- |
| Small PRs       | Keep each PR focused and under ~300 lines for easy review    |
| Logical Layers  | Each PR should represent a meaningful and reviewable step     |
| Commit Often    | Make clear, incremental commits within each PR                |
| Clean Rebase    | Always rebase before submitting to keep history clean         |
| Squash on Merge | Either squash or keep linear history based on team preference |

---

### 🔄 Handling PR Reviews and Updates

#### After Creating a PR

1. **Making Changes Based on Feedback**
   ```bash
   # Switch to your feature branch
   git checkout feature/your-branch
   
   # Make the requested changes
   git add .
   
   # Option 1: Amend to previous commit (recommended for small fixes)
   git commit --amend --no-edit  # keeps the same commit message
   # or
   git commit --amend -m "feat: updated commit message #123"
   
   # Option 2: New commit (for substantial changes or new features)
   git commit -m "fix: address review comments #123"
   
   # Push updates to the PR (use --force-with-lease if amended)
   git push --force-with-lease origin feature/your-branch
   # or for new commits
   git push origin feature/your-branch
   ```

   **When to use each approach:**
   - **Amend**: Small fixes, typos, minor adjustments to existing functionality
   - **New commit**: Substantial changes, new features, or when you want to preserve review history

2. **Keeping Your Branch Updated with Main**
   ```bash
   # Option 1: Rebase (recommended for cleaner history)
   git checkout main
   git pull origin main
   git checkout feature/your-branch
   git rebase main
   
   # Option 2: Merge (if rebase is too complex)
   git checkout feature/your-branch
   git merge main
   ```

3. **Force Push After Rebase (if needed)**
   ```bash
   # Only if you rebased and need to update the PR
   git push --force-with-lease origin feature/your-branch
   ```

### 🚀 Merging Strategy

#### Before Merging

1. **Final Rebase on Main**
   ```bash
   git checkout main
   git pull origin main
   git checkout feature/your-branch
   git rebase main
   git push --force-with-lease origin feature/your-branch
   ```

2. **Ensure All Checks Pass**
   - ✅ All CI/CD checks green
   - ✅ All required reviews approved
   - ✅ No merge conflicts
   - ✅ Branch is up-to-date with main

#### Merge Options

1. **Squash and Merge (Recommended)**
   - Combines all commits into one clean commit
   - Use this for feature branches with multiple commits
   - Keeps main history clean and linear

2. **Merge Commit**
   - Preserves commit history from feature branch
   - Use for important feature milestones
   - Creates a merge commit in main

3. **Rebase and Merge**
   - Replays commits individually onto main
   - Use when commit history is already clean
   - No merge commit created

#### Post-Merge Cleanup

```bash
# Switch to main and pull latest
git checkout main
git pull origin main

# Delete the merged branch
git branch -d feature/your-branch
git push origin --delete feature/your-branch
```

### 🚜 Optional Tools

* **GitHub CLI (`gh`)**: Still useful for comments and merging.
  ```bash
  # Create PR from command line
  gh pr create --title "feat: add login form" --body "Description"
  
  # Merge PR
  gh pr merge --squash
  ```
* **Graphite Web UI**: [https://app.graphite.dev/](https://app.graphite.dev) — visual stack management.

---

**Related Documents**:
- [Stacked PR Workflow](Stacked-PR-Workflow) - Advanced workflow for complex features
- [Testing Strategy](Testing-Strategy) - Ensuring code quality before merge

Let me know if you'd like to tweak this for frontend/backend flow, testing integration, or CI/CD rules. 💕