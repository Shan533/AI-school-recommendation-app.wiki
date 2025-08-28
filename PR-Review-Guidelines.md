# Pull Request and Code Review Guidelines 🔍

## Table of Contents 📑

1. [PR Creation Standards](#-pr-creation-standards)
   - [PR Title and Description](#pr-title-and-description)
   - [Required Content](#required-content)
   - [Testing Evidence](#testing-evidence)
2. [Code Review Guidelines](#-code-review-guidelines)
   - [What to Look For](#what-to-look-for)
   - [Review Checklist](#review-checklist)
   - [Providing Feedback](#providing-feedback)
3. [Review Process](#-review-process)
   - [Before Requesting Review](#before-requesting-review)
   - [Editing/Updating PRs](#editingupdating-prs)
   - [Reviewer Responsibilities](#reviewer-responsibilities)
   - [Handling Feedback](#handling-feedback)
4. [Best Practices](#-best-practices)

---

## 📝 PR Creation Standards

### PR Title and Description

#### Title Format
Follow our [Commit Message Rules](Commit-Workflow#-commit-message-rules):
```
<type>(scope): brief description #<issue-number>
```

**Examples:**
```
feat(auth): add email verification flow #234
fix(ui): resolve mobile navigation overflow #189
refactor(api): extract user validation logic #156
```

#### Description Template
Use this template for all PRs:

```markdown
## 📋 Summary
Brief description of what this PR does and why.

## 🔗 Related Issue
Closes #[issue-number]

## 🧪 Testing
### What was tested:
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

### Test Screenshots/Evidence:
<!-- Add screenshots showing the feature working -->
<!-- Include before/after comparisons if applicable -->
```

### Required Content

#### For Feature PRs
- **Clear problem statement** and solution approach
- **Screenshots or GIFs** showing the new feature in action
- **Edge case testing** evidence
- **Mobile responsiveness** verification

#### For Bug Fix PRs
- **Steps to reproduce** the original bug
- **Root cause analysis** (brief)
- **Before/after screenshots** if UI-related
- **Verification** that the fix works

#### For Refactoring PRs
- **Motivation** for the refactoring
- **Performance impact** analysis
- **Backward compatibility** confirmation
- **Test coverage** maintained or improved

### Testing Evidence

#### Required Screenshots
1. **Desktop view** (primary functionality)
2. **Mobile view** (for UI changes)
3. **Edge cases** (empty states, long text, etc.)
4. **Error states** (if applicable)

#### Test Results
- Include terminal output for test runs
- Show coverage reports if relevant
- Demonstrate performance metrics if applicable

---

## 👥 Code Review Guidelines

### What to Look For

#### 1. Functionality ⚙️
- Does the code do what it's supposed to do?
- Are edge cases handled properly?
- Is error handling adequate?
- Does it follow the requirements?

#### 2. Code Quality 📋
- Is the code readable and well-structured?
- Are functions/components appropriately sized?
- Is naming clear and consistent?
- Are there any code smells or anti-patterns?

#### 3. Security 🔒
- Are user inputs properly validated?
- Are authentication/authorization checks in place?
- Are sensitive data properly handled?
- Are there any potential security vulnerabilities?

#### 4. Performance 🚀
- Are there any obvious performance issues?
- Is database usage efficient?
- Are assets optimized?
- Is caching used appropriately?

#### 5. Testing 🧪
- Are there adequate tests?
- Do tests cover edge cases?
- Are tests clear and maintainable?
- Is test coverage acceptable?

### Review Checklist

Use this checklist for every PR review:

#### Technical Review
- [ ] Code compiles without warnings
- [ ] All tests pass
- [ ] No obvious bugs or logical errors
- [ ] Performance considerations addressed
- [ ] Security best practices followed
- [ ] Error handling is appropriate

#### Design Review
- [ ] UI matches design specifications
- [ ] Responsive design works correctly
- [ ] Accessibility standards met
- [ ] User experience is intuitive
- [ ] Loading states are handled
- [ ] Error states are user-friendly

#### Code Standards
- [ ] Follows our coding conventions
- [ ] TypeScript types are properly defined
- [ ] Comments explain complex logic
- [ ] No unused imports or variables
- [ ] Consistent formatting applied

### Providing Feedback

#### Types of Comments

1. **🚨 Must Fix** - Critical issues that block merge
   ```
   🚨 This creates a security vulnerability. User input needs validation.
   ```

2. **🔧 Should Fix** - Important improvements
   ```
   🔧 Consider extracting this logic into a separate function for reusability.
   ```

3. **💡 Suggestion** - Nice-to-have improvements
   ```
   💡 You might want to add loading state for better UX.
   ```

4. **❓ Question** - Clarifications needed
   ```
   ❓ Why did you choose this approach over using the existing utility?
   ```

5. **👍 Praise** - Positive feedback
   ```
   👍 Great error handling here!
   ```

#### Writing Effective Comments
- Be specific and actionable
- Explain the "why" behind suggestions
- Provide examples when helpful
- Be respectful and constructive
- Focus on the code, not the person

---

## 🔄 Review Process

### Before Requesting Review

#### Author Checklist
- [ ] Self-review completed thoroughly
- [ ] All tests are passing
- [ ] PR description is complete and accurate
- [ ] Screenshots/evidence provided
- [ ] Related documentation updated
- [ ] Code is rebased on latest main

#### Requesting Reviews
1. **Tag appropriate reviewers** (usually 2-3 people)
2. **Add labels** for the type of change
3. **Set appropriate milestone** if applicable
4. **Mention in team chat** if urgent

#### Editing/Updating PRs
For detailed instructions on updating PRs after feedback:
- **Standard workflow**: See [Commit Workflow - Handling PR Reviews](Commit-Workflow#-handling-pr-reviews-and-updates)
- **Stacked PRs**: See [Stacked PR Workflow - Handling PR Feedback](Stacked-PR-Workflow#-handling-pr-feedback-and-updates)

**Quick reference for common updates:**
```bash
# For small fixes - amend to existing commit
git add .
git commit --amend --no-edit
git push --force-with-lease origin your-branch

# For substantial changes - new commit
git add .
git commit -m "fix: address review feedback #123"
git push origin your-branch
```

### Reviewer Responsibilities

#### Response Time Expectations
- **Initial review**: Within 24 hours
- **Follow-up reviews**: Within 12 hours
- **Urgent PRs**: Within 4 hours (if marked as urgent)

#### Review Thoroughness
- **Small PRs (<100 lines)**: Detailed line-by-line review
- **Medium PRs (100-300 lines)**: Focus on logic, architecture, and key areas
- **Large PRs (>300 lines)**: Request breakdown or focus on high-risk areas

### Handling Feedback

#### As the Author
1. **Read all feedback** before making changes
2. **Ask for clarification** if comments are unclear
3. **Respond to each comment** when resolving
4. **Update the PR** with requested changes
5. **Re-request review** when ready

#### Resolving Conversations
- Mark conversations as "Resolved" only after making changes
- Explain your approach in the comment thread
- Thank reviewers for their feedback

---

## 🎯 Best Practices

### For Authors
- **Keep PRs small and focused** (< 400 lines when possible)
- **Write descriptive commit messages** following our conventions
- **Test thoroughly** before requesting review
- **Be responsive** to feedback and questions
- **Update documentation** when needed

### For Reviewers
- **Review promptly** to keep development flowing
- **Be thorough but not nitpicky** on minor style issues
- **Test the changes** locally when possible
- **Consider the bigger picture** and overall architecture
- **Provide constructive feedback** with suggestions

### Team Guidelines
- **At least 2 approvals** required for merge
- **Original author merges** after all approvals
- **Block merge** if any reviewer requests changes
- **Use draft PRs** for work-in-progress feedback
- **Celebrate good code** with positive comments

---

**Related Documents**:
- [Commit Workflow](Commit-Workflow) - Git conventions and PR creation
- [Stacked PR Workflow](Stacked-PR-Workflow) - Advanced PR management
- [Testing Strategy](Testing-Strategy) - Testing requirements and guidelines
- [Onboarding Guide](Onboarding-Doc) - Getting started with the review process
