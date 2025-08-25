# Developer Setup Guide

This guide provides step-by-step instructions to set up the development environment for the AI School Recommendation App.

## Table of Contents 📑

1. [Prerequisites](#-prerequisites)
2. [Step-by-Step Setup](#️-step-by-step-setup)
   - [Clone the Repository](#1-clone-the-repository)
   - [Install Dependencies](#2-install-dependencies)
   - [Set Up Supabase Backend](#3-set-up-the-supabase-backend)
     - [Create Supabase Project](#a-create-a-supabase-project)
     - [Run Database Migration](#b-run-the-database-migration)
   - [Configure Environment Variables](#4-configure-environment-variables)
   - [Run Development Server](#5-run-the-development-server)
3. [Post-Setup Configuration](#-post-setup-configuration)
   - [Create an Admin User](#1-create-an-admin-user)
   - [Add Test Data](#2-add-test-data-optional)
4. [Quick Commands](#quick-commands)

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/en/) (v18 or later recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [Git](https://git-scm.com/)

---

## ⚙️ Step-by-Step Setup

### 1. Clone the Repository

First, clone the project repository from GitHub to your local machine:
```bash
git clone https://github.com/Shan533/AI-school-recommendation-app.git
cd AI-school-recommendation-app
```

### 2. Install Dependencies

Install the project dependencies using npm:
```bash
npm install
```

### 3. Set Up the Supabase Backend

The application uses Supabase for its backend and database.

#### a. Create a Supabase Project
1.  Go to the [Supabase Dashboard](https://app.supabase.com/) and sign in.
2.  Click **"New project"** and set up a new project for this application.

#### b. Run the Database Migration
1.  In your Supabase project dashboard, navigate to the **SQL Editor**.
2.  Open the `supabase/migrations/0000_init.sql` file from the project repository.
3.  Copy the entire content of the SQL file and paste it into the SQL Editor.
4.  Click **Run** to execute the script. This will create all the necessary tables, policies, and relationships.

### 4. Configure Environment Variables

The application requires Supabase API keys to connect to the backend.

#### a. Get Supabase Credentials
1.  In your Supabase project dashboard, go to **Settings** > **API**.
2.  Find your **Project URL** and **anon (public) key**.

#### b. Create `.env.local` file
1.  In the root of the project directory, create a new file named `.env.local`.
2.  Copy the contents of `env.local.example` and paste them into `.env.local`.
3.  Replace the placeholder values with your actual Supabase URL and anon key:
    ```bash
    NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
    NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
    ```

### 5. Run the Development Server

Start the Next.js development server:
```bash
npm run dev
```

Open your browser and navigate to `http://localhost:3000`. You should see the application's home page.

---

## 🎉 Post-Setup Configuration

### 1. Create an Admin User

To access the admin dashboard, you need to create a user and grant them admin privileges.

1.  **Register a New User**: Navigate to `/register` in the application and create a new account.
2.  **Grant Admin Privileges**:
    *   Go to your Supabase project's **Table Editor**.
    *   Select the `profiles` table.
    *   Find the record for the user you just created.
    *   Set the `is_admin` column to `true`.
3.  **Verify Admin Access**: Log in with the new user and navigate to `/admin/dashboard`. You should now have access to the admin panel.

### 2. Add Test Data (Optional)

To populate the application with data for testing, you can either add it manually or via CSV upload in the admin dashboard.

-   **Manual Entry**: Go to `/admin/schools` and `/admin/programs` to add new entries.
-   **CSV Upload**: Navigate to `/admin/csv-upload` and use the sample CSV files from the `docs/testing-guide.md` to bulk upload data.

---

## ✅ You're All Set!

Your local development environment is now fully configured. You can start exploring the codebase and contributing to the project.

### Quick Commands

```bash
# Start the development server
npm run dev

# Create a production build
npm run build

# Start the production server
npm run start

# Run linter
npm run lint
```