<html><head></head><body><p><strong>Graphite + Git Commit Workflow (for Team Collaboration) ✨</strong></p>
<hr>
<h3>🚀 Purpose</h3>
<p>This doc describes a clean and scalable Git + Graphite (<code inline="">gt</code>) workflow for managing commits and pull requests in a collaborative team environment. Ideal for fast-moving feature development.</p>
<p>It supports two modes:</p>
<ul>
<li>
<p><strong>Standard Git</strong> (no Graphite): for simple one-branch features or hotfixes</p>
</li>
<li>
<p><strong>Graphite CLI (<code inline="">gt</code>)</strong>: for stacked PR workflows and cleaner organization (recommended)</p>
</li>
</ul>
<hr>
<h3>🔹 Setup (One-Time)</h3>
<ol>
<li>
<p><strong>Install Graphite CLI (optional but recommended)</strong>:</p>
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
<h3>🔄 Daily Workflow Options</h3>
<h4>Option A: ✨ Using Graphite (Stacked PR Workflow)</h4>
<p><strong>Recommended for multi-step features.</strong></p>
<ol>
<li>
<p><strong>Start a Stack</strong></p>
<pre><code class="language-bash">git checkout main
git pull origin main
gt create -m "feat: set up login UI #123"
</code></pre>
</li>
<li>
<p><strong>Stack New Changes</strong></p>
<pre><code class="language-bash">gt create -m "feat: hook up login API #124"
</code></pre>
</li>
<li>
<p><strong>Commit Normally</strong></p>
<pre><code class="language-bash">git add .
git commit -m "refactor: improve login error handling #124"
</code></pre>
</li>
<li>
<p><strong>Submit Stack</strong></p>
<pre><code class="language-bash">gt submit
gt stack  # to view
</code></pre>
</li>
</ol>
<blockquote>
<p>For full guide, see: <a href="https://chatgpt.com/g/g-67d353b1190c8191887721bcfb302ce9-your-cs-bf/c/LINK_TO_STACKED_PR_DOC">Stacked PR Workflow</a></p>
</blockquote>
<hr>
<h4>Option B: 💡 Standard Git Flow (Single PR)</h4>
<ol>
<li>
<p><strong>Start from Main</strong></p>
<pre><code class="language-bash">git checkout main
git pull origin main
git checkout -b feature/login-ui
</code></pre>
</li>
<li>
<p><strong>Commit Code</strong></p>
<pre><code class="language-bash">git add .
git commit -m "feat: add login form layout #201"
</code></pre>
</li>
<li>
<p><strong>Push &amp; Create PR</strong></p>
<pre><code class="language-bash">git push origin feature/login-ui
</code></pre>
</li>
</ol>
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

> For full guide, see: [[Stacked PR Workflow](https://github.com/Shan533/AI-school-recommendation-app/wiki/Stacked-PR-Workflow)](LINK_TO_STACKED_PR_DOC)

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