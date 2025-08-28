# Developer Onboarding Guide 👋

## Table of Contents 📑

1. [Getting Started](#getting-started)
2. [Project Setup](#project-setup)
3. [Development Workflow](#development-workflow)
4. [Additional Resources](#additional-resources)

---

## Getting Started

### 1. Join the Project
- Request access to the [GitHub repository](https://github.com/Shan533/AI-school-recommendation-app)
- Review our [Architecture Overview](Architecture-Overview) to understand the system

### 2. Set Up Your Development Environment
- Install required tools:
  - Node.js (v18 or later)
  - Git
  - Cursor (recommended)
- Install recommended VS Code extensions from our [Development Extensions Guide](Development-Extensions)
- Set up Git and GitHub authentication

---

## Project Setup

### 1. Clone and Configure Repository
```bash
# Clone the repository
git clone https://github.com/Shan533/AI-school-recommendation-app.git
cd AI-school-recommendation-app

# Install dependencies
npm install
```

### 2. Local Development Setup
Follow our detailed [Developer Setup Guide](Developer-Setup-Guide) for:
- Setting up Supabase backend
- Configuring environment variables
- Running the development server

### 3. Create Development Account
1. Start the local server: `npm run dev`
2. Navigate to `http://localhost:3000/register`
3. Create your development account
4. Request admin access from your team lead
5. Team lead will grant admin privileges in Supabase dashboard

---

## Development Workflow

### 1. Pick Up an Issue
1. Check the [project board](https://github.com/Shan533/AI-school-recommendation-app/projects) for available tasks
2. Assign yourself to an issue
3. Move the issue to "In Progress" on the Kanban board
4. Discuss the implementation approach with the team if needed

### 2. Development Process
1. Create a new branch following our naming convention:
   ```bash
   git checkout -b feature/issue-number-brief-description
   ```
2. Follow our [Commit Workflow](Commit-Workflow) for:
   - Commit message format
   - Code review process
   - PR guidelines

### 3. Create Pull Request
1. Follow our [Stacked PR Workflow](Stacked-PR-Workflow) for complex features
2. Ensure your code passes all checks:
   - Linting (`npm run lint`)
   - Tests (`npm run test`)
   - Type checking (`npm run type-check`)
3. Fill out the PR template completely (see [PR & Review Guidelines](PR-Review-Guidelines))
4. Include required screenshots and testing evidence
5. Request reviews from team members

---

## Additional Resources

### Essential Documentation
- [Architecture Overview](Architecture-Overview) - System design and technical decisions
- [Developer Setup Guide](Developer-Setup-Guide) - Detailed setup instructions
- [Testing Strategy](Testing-Strategy) - Testing guidelines and practices
- [Commit Workflow](Commit-Workflow) - Git and PR processes
- [PR & Review Guidelines](PR-Review-Guidelines) - Pull request standards and code review

### Tools and Extensions
- [Development Extensions](Development-Extensions) - Recommended VS Code extensions
- [Stacked PR Workflow](Stacked-PR-Workflow) - Managing complex feature development

### Getting Help
- Use the `#dev-help` channel in Slack/Discord
- Tag relevant team members in PR comments
- Weekly team sync meetings (Thursdays at 10 AM PST)

---

Remember to:
- Keep our [documentation](Home) open for reference
- Ask questions early and often
- Follow our coding standards and PR review process
- Participate in team discussions and code reviews

Welcome to the team! 🎉

---

**Related Documents**:
- [Architecture Overview](Architecture-Overview)
- [Developer Setup Guide](Developer-Setup-Guide)
- [Commit Workflow](Commit-Workflow)
- [Testing Strategy](Testing-Strategy)