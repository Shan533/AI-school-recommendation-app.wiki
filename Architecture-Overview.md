# Technical Architecture Overview

This document provides a high-level overview of the technical architecture for the AI School Recommendation App. It covers the technology stack, application structure, data flow, and authentication system.

## Table of Contents 📑

1. [Guiding Principles](#1-guiding-principles)
2. [Technology Stack](#2-technology-stack)
3. [Application Architecture](#3-application-architecture)
   - [Frontend (Next.js)](#a-frontend-nextjs)
   - [Backend (Supabase)](#b-backend-supabase)
4. [Data & Authentication Flow](#4-data--authentication-flow)
   - [Data Flow](#a-data-flow)
   - [Authentication Flow](#b-authentication-flow)

---

## 1. Guiding Principles

The architecture is designed to be:
-   **Modern & Scalable**: Leveraging a serverless-first approach with Next.js and Supabase to handle growth.
-   **Maintainable**: Following a clear and organized file structure based on the Next.js App Router paradigm.
-   **Performant**: Utilizing Server Components and static generation where possible to ensure a fast user experience.
-   **Developer-Friendly**: Using popular and well-documented tools to streamline development.

---

## 2. Technology Stack

The application is built with a modern, TypeScript-first stack:

| Component            | Technology                                            | Description                                                                 |
| -------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------- |
| **Framework**        | [Next.js 15 (App Router)](https://nextjs.org/)        | The core React framework for building the user interface and server logic.  |
| **Backend & Database** | [Supabase](https://supabase.io/)                      | Provides the PostgreSQL database, authentication, and serverless functions. |
| **UI Components**    | [shadcn/ui](https://ui.shadcn.com/) & [Radix UI](https://www.radix-ui.com/) | A collection of accessible and reusable UI components.                      |
| **Styling**          | [Tailwind CSS](https://tailwindcss.com/)              | A utility-first CSS framework for rapid UI development.                       |
| **Deployment**       | [Vercel](https://vercel.com/)                         | The hosting platform, providing seamless deployment and CI/CD for Next.js.  |

---

## 3. Application Architecture

The application follows a two-tier architecture: a Next.js frontend that communicates directly with a Supabase backend.

### a. Frontend (Next.js)

The frontend is built using the **Next.js App Router**, which heavily favors **React Server Components (RSC)**.

-   **Server Components**: Most pages and components are rendered on the server to fetch data directly from the database, reducing client-side load and improving performance. They are used for all data-fetching pages like school/program lists and details.
-   **Client Components (`'use client'`)**: Used only when necessary for interactivity, such as forms, buttons, and components that rely on browser APIs or React hooks (`useState`, `useEffect`).
-   **Directory Structure**: The code is organized by feature and route within the `src/app/` directory.
    -   `src/app/(public)/`: Routes accessible to all users (e.g., `/login`).
    -   `src/app/admin/`: Protected routes for administrative functions.
    -   `src/app/api/`: API routes for handling server-side actions like CSV uploads.
    -   `src/components/`: Shared, reusable React components.
    -   `src/lib/`: Utility functions, Supabase clients, and helper functions.

### b. Backend (Supabase)

Supabase serves as the all-in-one backend-as-a-service (BaaS).

-   **Database**: A PostgreSQL database is the single source of truth for all application data (schools, programs, users, reviews, etc.).
-   **Authentication**: Supabase Auth handles user sign-up, login, and session management. It integrates seamlessly with the database using the `auth.users` table.
-   **Row-Level Security (RLS)**: PostgreSQL's RLS is used extensively to enforce data access policies directly in the database, ensuring that users can only access data they are permitted to see. For example, users can only edit their own profile, and only admins can access all user data.

---

## 4. Data & Authentication Flow

### a. Data Flow

1.  **Request**: A user's browser makes a request to a Next.js page.
2.  **Server-Side Data Fetching**: If the page is a Server Component, it directly queries the Supabase database using a secure, server-side Supabase client (`src/lib/supabase/server.ts`).
3.  **RLS Enforcement**: Supabase enforces RLS policies on every query to ensure data security.
4.  **Render**: The Server Component is rendered into HTML and sent to the client.
5.  **Client-Side Interaction**: For client-side actions (like submitting a form), a Client Component calls a Server Action or an API route, which then communicates with Supabase.

### b. Authentication Flow

1.  **Login/Register**: A user submits their credentials via a client-side form.
2.  **Supabase Auth**: The form calls a Server Action that uses the Supabase client to authenticate the user with Supabase Auth.
3.  **Session Cookie**: Upon successful authentication, Supabase returns a session, and the Next.js middleware (`src/middleware.ts`) refreshes and stores it in a secure, HTTP-only cookie.
4.  **Authenticated Requests**: For subsequent requests, the `middleware` reads the session cookie to identify the user. Server Components can then securely access the user's session to perform authorized actions or fetch user-specific data.
5.  **Protected Routes**: The `middleware` also checks for the user's session and admin status (`is_admin`) to protect routes like `/admin/*` and `/profile`, redirecting unauthenticated or unauthorized users to the login page.