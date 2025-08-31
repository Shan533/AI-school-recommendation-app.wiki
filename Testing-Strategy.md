# 🧪 Testing Strategy

This document outlines the testing strategy for the AI School Recommendation App. Our goal is to ensure the application is reliable, maintainable, and provides a high-quality user experience by integrating testing throughout the development lifecycle.

## Table of Contents 📑

1. [Testing Philosophy](#1-testing-philosophy)
2. [Types of Testing](#2-types-of-testing)
   - [Unit Testing](#a-unit-testing)
   - [Integration Testing](#b-integration-testing)
   - [End-to-End (E2E) Testing](#c-end-to-end-e2e-testing)
   - [Manual Testing](#d-manual-testing)
3. [Manual Testing Checklist Summary](#3-manual-testing-checklist-summary)
4. [Running Tests Locally](#-running-tests-locally)
   - Jest Tests (Pure Functions)
   - Vitest Tests (Server Components & API Routes)
   - All Tests
5. [Coverage Maintenance](#-coverage-maintenance)
   - Coverage Goals
   - Coverage Monitoring
   - Local Coverage Reports
   - Best Practices

---

## 1. Testing Philosophy

We follow a multi-layered testing approach, often visualized as a "testing pyramid," to catch bugs early and efficiently. Our strategy combines automated tests for predictable logic with manual testing for exploratory and user experience validation.

-   **Automate Where Possible**: Repetitive and critical paths are covered by automated tests.
-   **Manual for Nuance**: Manual testing is crucial for usability, visual regression, and exploratory checks before releases.
-   **Continuous Integration**: All tests will eventually be run in a CI/CD pipeline to ensure new changes don't break existing functionality.

---

## 2. Types of Testing

We employ several types of testing, each serving a specific purpose.

### a. Unit Testing

-   **Objective**: To test individual components and functions in isolation. This is the fastest and most common type of test.
-   **Tools**: [Jest](https://jestjs.io/) and [Vitest](https://vitest.dev/) with [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/).
-   **Framework Strategy**:
    -   **Jest**: Pure functions, schema validation, simple components
    -   **Vitest**: Server Actions, API routes, Server Components (better ESM support)
-   **What We Test**:
    -   **UI Components**: Rendering correctness, state changes, and event handling (e.g., does a button's `onClick` fire correctly?).
    -   **Utility Functions**: Logic within `src/lib/utils.ts` and other helper files.
    -   **Server Actions**: Mocking database calls to verify the logic within Server Actions.
    -   **API Routes**: HTTP request/response handling with proper authentication and validation.

### b. Integration Testing

-   **Objective**: To verify that different parts of the application work together as expected.
-   **Tools**: Jest and Vitest with React Testing Library.
-   **What We Test**:
    -   **Forms**: The entire flow of filling out a form, submitting it, and verifying the result (e.g., adding a new school).
    -   **Authentication Flow**: How login/register components interact with Server Actions and Supabase Auth.
    -   **Data Display**: Components that fetch and display data, ensuring the parent and child components interact correctly.
    -   **API Integration**: Complete request/response cycles with database operations.

### c. End-to-End (E2E) Testing

-   **Objective**: To simulate real user workflows from start to finish in a browser-like environment.
-   **Tools**: [Cypress](https://www.cypress.io/) or [Playwright](https://playwright.dev/).
-   **Key User Flows to Test**:
    -   User registration, login, and logout.
    -   An admin creating, reading, updating, and deleting a school.
    -   An admin successfully uploading a CSV file of programs.
    -   A public user navigating to the schools page, clicking a school, and viewing its details.
    -   Attempting to access an admin page as a non-admin user and verifying redirection.

### d. Manual Testing

-   **Objective**: To perform exploratory testing, check for visual bugs, and validate the overall user experience before each release.
-   **Process**: A comprehensive manual testing checklist is followed to ensure all core features are working as expected. This guide is located in the main repository.
-   **Reference**: For a detailed, step-by-step guide, see the **[Testing Guide in the main repo](https://github.com/Shan533/AI-school-recommendation-app/blob/main/docs/testing-guide.md)**.

---

## 3. Manual Testing Checklist Summary

The following is a high-level summary of the manual testing checklist.

| Area                       | Key Scenarios to Test                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------- |
| **Authentication**         | - Register a new user.<br>- Log in as an admin and a regular user.<br>- Protect admin routes. |
| **Admin CRUD**             | - Create, view, and update schools and programs.<br>- Ensure form validations work.     |
| **Admin CSV Upload**       | - Upload valid CSV files for schools and programs.<br>- Test with invalid/malformed CSVs. |
| **Public Pages**           | - Verify school and program lists load correctly.<br>- Check detail pages (`/schools/[id]`). |
| **Error Handling**         | - Test invalid URLs (e.g., `/schools/invalid-id`).<br>- Test unauthorized access attempts. |
| **Mobile Responsiveness**  | - Verify layouts on mobile, tablet, and desktop screen sizes.                          |

---

## 🧪 Running Tests Locally

### **Jest Tests** (Pure Functions)
```bash
npm test                    # Run all Jest tests
npm run test:coverage       # Generate Jest coverage report
npm run test:watch          # Watch mode for development
```

### **Vitest Tests** (Server Components & API Routes)
```bash
npm run test:vitest         # Run all Vitest tests
npm run test:vitest:coverage # Generate Vitest coverage report
npm run test:vitest:ui      # Interactive test UI with coverage visualization
npm run test:vitest:watch   # Watch mode for development
```

### **All Tests**
```bash
# Run both Jest and Vitest
npm test && npm run test:vitest
```

---

## 📈 Coverage Maintenance

### **Coverage Goals**
- **Critical Business Logic**: Maintain 95%+ coverage (auth, validation, API routes)
- **Utility Functions**: Maintain 100% coverage
- **Database Helpers**: Maintain 95%+ coverage

### **Coverage Monitoring**
- **CI Integration**: Automated coverage reports on every PR
- **Trend Tracking**: Coverage changes are highlighted in PR comments
- **Quality Gates**: Prevent coverage regression in critical modules

### **Local Coverage Reports**
```bash
# View HTML coverage reports
npm run test:coverage && open coverage/lcov-report/index.html
npm run test:vitest:coverage && open coverage/index.html
```

### **Best Practices**
- **Write tests first** for new features (TDD approach)
- **Review coverage reports** before committing changes
- **Focus on edge cases** and error scenarios
- **Mock external dependencies** properly (Supabase, Next.js APIs)
- **Test both success and failure paths** for all critical functions