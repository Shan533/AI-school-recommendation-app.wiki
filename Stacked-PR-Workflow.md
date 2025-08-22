<html><head></head><body><p><strong>Stacked PR Workflow (Using Graphite CLI)</strong></p>
<hr>
<h3>🚀 Purpose</h3>
<p>This guide explains how to create and manage stacked pull requests (PRs) using the <code inline="">gt</code> CLI from Graphite. It is designed to extend our <a href="https://chatgpt.com/g/g-67d353b1190c8191887721bcfb302ce9-your-cs-bf/c/LINK_TO_MAIN_DOC">main Git Commit Workflow</a> and help teams build clean, reviewable layers of changes.</p>
<hr>
<h3>🔧 When to Use Stacked PRs</h3>
<ul>
<li>
<p>You are working on a large feature split into steps</p>
</li>
<li>
<p>You want to get early feedback on one part while continuing the next</p>
</li>
<li>
<p>You are building features that depend on an unmerged base branch</p>
</li>
</ul>
<hr>
<h3>📊 Visual Model</h3>
<pre><code>main
  └── PR A (feature-setup)     # gt create -m "feat: setup login UI"
      └── PR B (feature-api)       # gt create -m "feat: hook up login API"
          └── PR C (feature-errors)  # gt create -m "feat: login error UI"
</code></pre>
<p>Each PR builds on the previous one.</p>
<hr>
<h3>🔹 How to Stack PRs</h3>
<h4>1. <strong>Start from Up-to-Date <code inline="">main</code></strong></h4>
<pre><code class="language-bash">git checkout main
git pull origin main
</code></pre>
<h4>2. <strong>Create the First Layer (Base)</strong></h4>
<pre><code class="language-bash">gt create -m "feat: setup login UI #101"
</code></pre>
<blockquote>
<p>This creates a new branch, commits, and submits PR A.</p>
</blockquote>
<h4>3. <strong>Create the Next Layer</strong></h4>
<pre><code class="language-bash">gt create -m "feat: hook up login API #102"
</code></pre>
<blockquote>
<p>This automatically stacks PR B on top of A.</p>
</blockquote>
<h4>4. <strong>Keep Stacking</strong></h4>
<pre><code class="language-bash">gt create -m "feat: add login error UI #103"
</code></pre>
<hr>
<h3>📈 Commit as Usual</h3>
<p>Within each branch, commit your changes normally:</p>
<pre><code class="language-bash">git add .
git commit -m "refactor: extract login logic #102"
</code></pre>
<hr>
<h3>🛠️ Submit and View Stack</h3>
<h4>✉️ Submit All PRs</h4>
<pre><code class="language-bash">gt submit
</code></pre>
<h4>🔍 View Your Stack</h4>
<pre><code class="language-bash">gt stack
</code></pre>
<p>Shows all stacked PRs, their order, and status.</p>
<hr>
<h3>♻️ Keeping the Stack Healthy</h3>

Task | Command
-- | --
Rebase stack on main | gt rebase
Reorder PRs | gt move
Update after edits | gt restack
Delete merged branches | gt delete


<hr>
<h3>🎉 Tips</h3>
<ul>
<li>
<p>Keep each PR small and focused</p>
</li>
<li>
<p>Include the issue number in each commit and PR title</p>
</li>
<li>
<p>Rebase frequently to avoid conflicts</p>
</li>
</ul>
<hr>
<p>Let me know if you want to add code review rules, CI behavior, or Graphite web UI usage in this guide ✨</p></body></html>**Stacked PR Workflow (Using Graphite CLI)**

---

### 🚀 Purpose

This guide explains how to create and manage stacked pull requests (PRs) using the `gt` CLI from Graphite. It is designed to extend our [[main Git Commit Workflow](https://chatgpt.com/g/g-67d353b1190c8191887721bcfb302ce9-your-cs-bf/c/LINK_TO_MAIN_DOC)](LINK_TO_MAIN_DOC) and help teams build clean, reviewable layers of changes.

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

---

### ♻️ Keeping the Stack Healthy

| Task                   | Command      |
| ---------------------- | ------------ |
| Rebase stack on main   | `gt rebase`  |
| Reorder PRs            | `gt move`    |
| Update after edits     | `gt restack` |
| Delete merged branches | `gt delete`  |

---

### 🎉 Tips

* Keep each PR small and focused
* Include the issue number in each commit and PR title
* Rebase frequently to avoid conflicts

---

Let me know if you want to add code review rules, CI behavior, or Graphite web UI usage in this guide ✨