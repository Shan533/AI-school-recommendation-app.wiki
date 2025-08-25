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
6. [Optional Tools](#-optional-tools)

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

### 🚜 Optional Tools

* **GitHub CLI (`gh`)**: Still useful for comments and merging.
* **Graphite Web UI**: [https://app.graphite.dev/](https://app.graphite.dev) — visual stack management.

---

Let me know if you'd like to tweak this for frontend/backend flow, testing integration, or CI/CD rules. 💕