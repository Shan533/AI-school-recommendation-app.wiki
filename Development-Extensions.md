# Development Extensions and Tools Guide 🛠️

This guide covers recommended extensions and tools that enhance our development workflow for the AI School Recommendation App project.

## Table of Contents 📑

1. [GitHub Pull Request Extension](#github-pull-request-extension)
   - [Installation and Setup](#installation-and-setup)
   - [Key Features](#key-features)
   - [Best Practices](#best-practices)

2. [Essential VS Code Extensions](#essential-vs-code-extensions)
   - [Code Quality and Style](#code-quality-and-style)
   - [TypeScript and React Development](#typescript-and-react-development)
   - [Database and API](#database-and-api)

3. [Git Tools and Extensions](#git-tools-and-extensions)

4. [Recommended VS Code Settings](#recommended-vs-code-settings)

5. [Extension Installation Script](#extension-installation-script)

6. [Troubleshooting Common Issues](#troubleshooting-common-issues)
   - [GitHub PR Extension](#github-pr-extension)
   - [ESLint/Prettier](#eslintprettier)

---

## GitHub Pull Request Extension

### Installation and Setup

1. Install the [GitHub Pull Requests and Issues](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github) extension for VS Code
2. Sign in to your GitHub account in VS Code
3. Access PR features via the GitHub tab in the sidebar

### Key Features

- **Create and Review PRs**: Create, view, and review pull requests directly in VS Code
- **Inline Comments**: Add comments and suggestions within the code
- **Status Checks**: View CI/CD status and merge conflicts
- **Branch Management**: Create branches, sync changes, and resolve conflicts

### Best Practices

1. **Creating PRs**:
   ```bash
   # Create a new branch
   git checkout -b feature/your-feature-name

   # Make your changes and commit
   git add .
   git commit -m "feat: your feature description"

   # Push and create PR
   git push -u origin feature/your-feature-name
   ```
   Then use the GitHub extension to create a PR with a proper description

2. **Reviewing PRs**:
   - Use the "Start Review" feature to batch comments
   - Utilize the "Suggest Changes" feature for code suggestions
   - Check the "Files Changed" tab for a complete diff view

---

## Essential VS Code Extensions

### Code Quality and Style

1. **ESLint** ([dbaeumer.vscode-eslint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint))
   - Integrates ESLint into VS Code
   - Automatically fixes formatting on save
   ```json
   // Recommended settings in .vscode/settings.json
   {
     "editor.codeActionsOnSave": {
       "source.fixAll.eslint": true
     }
   }
   ```

2. **Prettier** ([esbenp.prettier-vscode](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode))
   - Consistent code formatting
   - Works with our ESLint configuration

### TypeScript and React Development

1. **TypeScript React code snippets** ([dsznajder.es7-react-js-snippets](https://marketplace.visualstudio.com/items?itemName=dsznajder.es7-react-js-snippets))
   - Useful snippets for React components and hooks
   - TypeScript-aware completions

2. **Tailwind CSS IntelliSense** ([bradlc.vscode-tailwindcss](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss))
   - Autocomplete for Tailwind classes
   - Hover previews for styles

### Database and API

1. **Supabase** ([supabase.supabase-vscode](https://marketplace.visualstudio.com/items?itemName=supabase.supabase-vscode))
   - Database schema exploration
   - SQL query formatting
   - Type generation for Supabase clients

2. **Thunder Client** ([rangav.vscode-thunder-client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client))
   - API testing within VS Code
   - Save and organize API requests
   - Share collections with team

---

## Git Tools and Extensions

1. **GitLens** ([eamodio.gitlens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens))
   - Enhanced Git capabilities
   - Line-by-line blame information
   - Repository and file history visualization

2. **Git Graph** ([mhutchie.git-graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph))
   - Visual Git history
   - Branch management
   - Commit comparison

---

## Recommended VS Code Settings

Create a `.vscode/settings.json` in the project root:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.updateImportsOnFileMove.enabled": "always",
  "javascript.updateImportsOnFileMove.enabled": "always",
  "files.associations": {
    "*.css": "tailwindcss"
  }
}
```

---

## Extension Installation Script

For quick setup, you can use the following command to install all recommended extensions:

```bash
code --install-extension GitHub.vscode-pull-request-github \
     --install-extension dbaeumer.vscode-eslint \
     --install-extension esbenp.prettier-vscode \
     --install-extension dsznajder.es7-react-js-snippets \
     --install-extension bradlc.vscode-tailwindcss \
     --install-extension supabase.supabase-vscode \
     --install-extension rangav.vscode-thunder-client \
     --install-extension eamodio.gitlens \
     --install-extension mhutchie.git-graph
```

---

## Troubleshooting Common Issues

### GitHub PR Extension

1. **Authentication Issues**
   - Sign out and sign back in to GitHub in VS Code
   - Check your GitHub token permissions

2. **PR Creation Fails**
   - Ensure your branch is pushed to remote
   - Verify you have write access to the repository

### ESLint/Prettier

1. **Formatting Not Working**
   - Check if the file is included in `.prettierignore`
   - Verify the file type is supported
   - Run `npm install` to ensure all dependencies are installed

2. **Conflicting Rules**
   - Review `.eslintrc` and `.prettierrc` configurations
   - Check for conflicting VS Code settings

---

Remember to keep your extensions updated regularly for the best development experience and security patches.
