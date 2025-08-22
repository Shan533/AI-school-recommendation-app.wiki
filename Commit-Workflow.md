<html><head></head><body><p><strong>Graphite + Git Commit Workflow (for Team Collaboration) ✨</strong></p>
<hr>
<h3>🚀 Purpose</h3>
<p>This doc describes a clean and scalable Git + Graphite (<code inline="">gt</code>) workflow for managing stacked pull requests in a collaborative team environment. Ideal for fast-moving feature development.</p>
<hr>
<h3>🔹 Setup (One-Time)</h3>
<ol>
<li>
<p><strong>Install Graphite CLI</strong>:</p>
<pre><code class="language-bash">brew install withgraphite/tap/graphite
# or
npm install -g @withgraphite/graphite-cli@stable
</code></pre>
</li>
<li>
<p><strong>Authenticate with GitHub</strong>:</p>
<pre><code class="language-bash">gt auth --token &lt;your_token&gt;  # get token from https://app.graphite.dev/activate
</code></pre>
</li>
<li>
<p><strong>Ensure GitHub is connected.</strong></p>
</li>
</ol>
<hr>
<h3>🔄 Daily Workflow</h3>
<h4>1. <strong>Start a Stack</strong></h4>
<pre><code class="language-bash"># Make sure you're on main and up to date
git checkout main
git pull origin main

# Start the base of your stack
gt create -m "feat: set up login UI #123"
</code></pre>
<h4>2. <strong>Add Another Layer (New Feature)</strong></h4>
<pre><code class="language-bash"># Add a stacked change
# This automatically creates a branch on top of the last one

gt create -m "feat: hook up login API #124"
</code></pre>
<h4>3. <strong>Make Changes and Commit</strong></h4>
<pre><code class="language-bash"># Make code changes
# Stage and commit as usual

git add .
git commit -m "refactor: improve login error handling #124"
</code></pre>
<blockquote>
<p>👉 Tip: Use small, atomic commits inside each PR.</p>
</blockquote>
<hr>
<h3>📃 Commit Message Rules</h3>
<p>Use this format for all commits and PR titles:</p>
<pre><code>&lt;type&gt;(optional-scope): &lt;description&gt; #&lt;issue-number&gt;
</code></pre>
<h4>✨ Examples:</h4>
<pre><code class="language-bash">feat(login): add email input validation #145
fix(auth): prevent token expiration crash #151
chore: update dependencies #159
refactor: extract auth logic to helper #142
docs(readme): add Graphite usage guide #168
</code></pre>
<h4>💡 Common types:</h4>
<ul>
<li>
<p><code inline="">feat</code>: new feature</p>
</li>
<li>
<p><code inline="">fix</code>: bug fix</p>
</li>
<li>
<p><code inline="">chore</code>: tooling/config changes</p>
</li>
<li>
<p><code inline="">refactor</code>: internal code change (no user-facing effect)</p>
</li>
<li>
<p><code inline="">docs</code>: documentation change</p>
</li>
<li>
<p><code inline="">test</code>: add or fix tests</p>
</li>
</ul>
<blockquote>
<p>✨ Always end your commit message with the related issue number using <code inline="">#&lt;number&gt;</code> (e.g. <code inline="">#123</code>)</p>
</blockquote>
<hr>
<h3>🔧 Syncing with Team</h3>
<h4>4. <strong>Rebase Stack on Latest Main</strong></h4>
<pre><code class="language-bash">gt rebase
</code></pre>
<p>This updates your entire stack on top of the latest <code inline="">main</code>.</p>
<h4>5. <strong>Submit PR(s)</strong></h4>
<pre><code class="language-bash">gt submit  # opens PRs for each branch in the stack
</code></pre>
<h4>6. <strong>View and Manage Stack</strong></h4>
<pre><code class="language-bash">gt stack
</code></pre>
<p>Shows a pretty graph of your local stack and status.</p>
<hr>
<h3>🔄 Keeping It Clean</h3>
<ul>
<li>
<p>Use <code inline="">gt move</code> to rearrange stack order.</p>
</li>
<li>
<p>Use <code inline="">gt restack</code> if you manually reorder or change base commits.</p>
</li>
<li>
<p>Delete local branches with <code inline="">gt delete</code> after merge.</p>
</li>
</ul>
<hr>
<h3>🚧 Rules of Thumb (Team Guidelines)</h3>

Guideline | Description
-- | --
Small PRs | Keep each PR focused and under ~300 lines for easy review
Logical Layers | Each PR should represent a meaningful and reviewable step
Commit Often | Make clear, incremental commits within each PR
Clean Rebase | Always rebase before submitting to keep history clean
Squash on Merge | Either squash or keep linear history based on team preference


<hr>
<h3>🚜 Optional Tools</h3>
<ul>
<li>
<p><strong>GitHub CLI (<code inline="">gh</code>)</strong>: Still useful for comments and merging.</p>
</li>
<li>
<p><strong>Graphite Web UI</strong>: <a href="https://app.graphite.dev/">https://app.graphite.dev</a> — visual stack management.</p>
</li>
</ul>
<hr>
<p>Let me know if you'd like to tweak this for frontend/backend flow, testing integration, or CI/CD rules. 💕</p></body></html>**Graphite + Git Commit Workflow (for Team Collaboration) ✨**

---

### 🚀 Purpose

This doc describes a clean and scalable Git + Graphite (`gt`) workflow for managing stacked pull requests in a collaborative team environment. Ideal for fast-moving feature development.

---

### 🔹 Setup (One-Time)

1. **Install Graphite CLI**:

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

### 🔄 Daily Workflow

#### 1. **Start a Stack**

```bash
# Make sure you're on main and up to date
git checkout main
git pull origin main

# Start the base of your stack
gt create -m "feat: set up login UI #123"
```

#### 2. **Add Another Layer (New Feature)**

```bash
# Add a stacked change
# This automatically creates a branch on top of the last one

gt create -m "feat: hook up login API #124"
```

#### 3. **Make Changes and Commit**

```bash
# Make code changes
# Stage and commit as usual

git add .
git commit -m "refactor: improve login error handling #124"
```

> 👉 Tip: Use small, atomic commits inside each PR.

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

### 🔧 Syncing with Team

#### 4. **Rebase Stack on Latest Main**

```bash
gt rebase
```

This updates your entire stack on top of the latest `main`.

#### 5. **Submit PR(s)**

```bash
gt submit  # opens PRs for each branch in the stack
```

#### 6. **View and Manage Stack**

```bash
gt stack
```

Shows a pretty graph of your local stack and status.

---

### 🔄 Keeping It Clean

* Use `gt move` to rearrange stack order.
* Use `gt restack` if you manually reorder or change base commits.
* Delete local branches with `gt delete` after merge.

---

### 🚧 Rules of Thumb (Team Guidelines)

| Guideline       | Description                                                   |
| --------------- | ------------------------------------------------------------- |
| Small PRs       | Keep each PR focused and under \~300 lines for easy review    |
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