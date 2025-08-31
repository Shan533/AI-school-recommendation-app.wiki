# Technical Architecture Overview

This document provides a comprehensive overview of the technical architecture for the AI School Recommendation App. It covers the technology stack, application structure, data flow, authentication system, deployment strategy, testing framework, and development infrastructure.

## Table of Contents 📑

1. [Architecture Overview](#1-architecture-overview)
2. [Guiding Principles](#2-guiding-principles)
3. [Technology Stack](#3-technology-stack)
4. [Application Architecture](#4-application-architecture)
   - [Frontend (Next.js 15)](#a-frontend-nextjs-15)
   - [Backend (Supabase)](#b-backend-supabase)
   - [Web Crawler (Python)](#c-web-crawler-python)
   - [Database Schema](#d-database-schema)
5. [Development Infrastructure](#5-development-infrastructure)
   - [Docker Containerization](#a-docker-containerization)
   - [Testing Framework](#b-testing-framework)
   - [Code Quality Tools](#c-code-quality-tools)
6. [Deployment & CI/CD](#6-deployment--cicd)
   - [Vercel Deployment](#a-vercel-deployment)
   - [Environment Management](#b-environment-management)
7. [Data & Authentication Flow](#7-data--authentication-flow)
   - [Data Flow](#a-data-flow)
   - [Authentication Flow](#b-authentication-flow)
   - [Security & RLS](#c-security--rls)
8. [Performance & Monitoring](#8-performance--monitoring)

---

## 1. Architecture Overview

```mermaid
graph TB
    subgraph "Client Layer"
        Browser[Browser]
        Mobile[Mobile App - Future]
    end

    subgraph "Frontend (Next.js 15)"
        Pages[Pages & Components]
        API[API Routes]
        Middleware[Middleware]
        Actions[Server Actions]
    end

    subgraph "Backend (Supabase)"
        Auth[Authentication]
        DB[(PostgreSQL Database)]
        RLS[Row-Level Security]
        Storage[File Storage - Future]
    end

    subgraph "Development Infrastructure"
        Docker[Docker Containers]
        Jest[Jest Testing]
        Vitest[Vitest Testing]
        ESLint[ESLint]
    end

    subgraph "Deployment & Monitoring"
        Vercel[Vercel Platform]
        Analytics[Vercel Analytics]
        CI[CI/CD Pipeline]
    end

    subgraph "Data Collection"
        Crawler[Python Web Crawler]
        QS[QS Rankings API]
        AI[AI Services - Future]
    end

    %% Client to Frontend
    Browser --> Pages
    Browser --> API
    Mobile --> Pages

    %% Frontend Internal
    Pages --> Actions
    Pages --> Middleware
    API --> Actions

    %% Frontend to Backend
    Actions --> Auth
    Actions --> DB
    Pages --> DB
    API --> DB

    %% Backend Internal
    DB --> RLS
    Auth --> RLS

    %% Development
    Docker --> Pages
    Docker --> API
    Jest --> Pages
    Jest --> API
    Vitest --> Pages
    Vitest --> API
    ESLint --> Pages
    ESLint --> API

    %% Deployment
    Vercel --> Pages
    Vercel --> API
    Vercel --> Analytics
    CI --> Vercel

    %% Data Collection
    Crawler --> DB
    QS --> Crawler
    AI --> Actions

    %% Styling
    classDef frontend fill:#e1f5fe
    classDef backend fill:#f3e5f5
    classDef infra fill:#e8f5e8
    classDef external fill:#fff3e0
    classDef datacollection fill:#e8f5e8

    class Pages,API,Middleware,Actions frontend
    class Auth,DB,RLS,Storage backend
    class Docker,Jest,Vitest,ESLint,Vercel,Analytics,CI infra
    class Browser,Mobile external
    class Crawler,QS,AI datacollection
```

---

## 2. Guiding Principles

The architecture is designed to be:
- **Modern & Scalable**: Leveraging a serverless-first approach with Next.js 15 and Supabase to handle growth
- **Maintainable**: Following a clear and organized file structure based on the Next.js App Router paradigm
- **Performant**: Utilizing Server Components and static generation where possible to ensure a fast user experience
- **Developer-Friendly**: Using popular and well-documented tools to streamline development
- **Secure**: Implementing Row-Level Security (RLS) and proper authentication flows
- **Testable**: Comprehensive dual testing strategy with Jest and Vitest

---

## 3. Technology Stack

The application is built with a modern, TypeScript-first stack:

| Component | Technology | Version | Description |
|-----------|------------|---------|-------------|
| **Framework** | [Next.js](https://nextjs.org/) | 15.4.6 | React framework with App Router, Server Components, and serverless functions |
| **Runtime** | [React](https://react.dev/) | 19.1.0 | Latest React with concurrent features and improved performance |
| **Backend & Database** | [Supabase](https://supabase.io/) | 2.55.0 | PostgreSQL database, authentication, and serverless functions |
| **UI Components** | [shadcn/ui](https://ui.shadcn.com/) & [Radix UI](https://www.radix-ui.com/) | Latest | Accessible and reusable UI components |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) | 4.x | Utility-first CSS framework with PostCSS |
| **Form Handling** | [React Hook Form](https://react-hook-form.com/) | 7.62.0 | Performant forms with validation |
| **Validation** | [Zod](https://zod.dev/) | 4.0.15 | TypeScript-first schema validation |
| **Testing** | [Jest](https://jestjs.io/) & [Vitest](https://vitest.dev/) with [React Testing Library](https://testing-library.com/) | 30.0.5 / Latest | Dual testing strategy: Jest for pure functions, Vitest for Server Components |
| **Containerization** | [Docker](https://www.docker.com/) | 3.8 | Development and deployment containerization |
| **Deployment** | [Vercel](https://vercel.com/) | Latest | Hosting platform with CI/CD |
| **Analytics** | [Vercel Analytics](https://vercel.com/analytics) | 1.5.0 | Performance monitoring and analytics |
| **CSV Processing** | [PapaParse](https://www.papaparse.com/) | 5.5.3 | Client-side CSV parsing for bulk uploads |
| **Web Crawler** | [Python](https://python.org/) with [Requests](https://requests.readthedocs.io/) | 3.x | Automated data collection from university websites |

---

## 4. Application Architecture

The application follows a modern multi-tier architecture: a Next.js frontend that communicates with a Supabase backend, complemented by a Python web crawler for automated data collection.

### a. Frontend (Next.js 15)

The frontend is built using the **Next.js App Router**, which heavily favors **React Server Components (RSC)**.



#### Key Architectural Patterns

- **Server Components**: Most pages and components are rendered on the server to fetch data directly from the database, reducing client-side load and improving performance
- **Client Components (`'use client'`)**: Used only when necessary for interactivity, such as forms, buttons, and components that rely on browser APIs or React hooks
- **Server Actions**: Used for form submissions and data mutations, providing a seamless server-side experience
- **Middleware**: Handles authentication, route protection, and session management

### b. Backend (Supabase)

Supabase serves as the all-in-one backend-as-a-service (BaaS).

#### Core Services
- **PostgreSQL Database**: Single source of truth for all application data
- **Authentication**: Built-in auth system with email/password and social providers
- **Row-Level Security (RLS)**: Database-level security policies
- **Real-time Subscriptions**: Live data updates (future feature)
- **Storage**: File storage for user uploads (future feature)

#### Supabase Client Architecture
```typescript
// Server-side client (for Server Components)
export function createClient(cookieStore: Awaited<ReturnType<typeof cookies>>)

// Admin client (for privileged operations)
export function createAdminClient()

// Client-side client (for Client Components)
export function createClient()
```

### c. Web Crawler (Python)

The Python web crawler automates data collection from university websites and ranking services.

#### Core Components
- **Configuration Management**: `crawler/config/settings.py` manages crawler settings, rate limiting, and target URLs
- **HTTP Client**: `crawler/core/http_client.py` handles requests with error handling and retries
- **Base Crawler**: `crawler/core/base_crawler.py` provides main crawling logic and lifecycle management
- **Supabase Integration**: `crawler/storage/supabase_manager.py` manages database operations

#### Crawling Scripts
```python
# Main university data crawler
python -m crawler.scripts.crawl_universities --limit 200 --qs-main-url "..."

# QS Top-N rankings crawler
python crawler/scripts/crawl_qs_topN.py --qs-main-url "..." --top-n 100

# Website accessibility checker
python crawler/scripts/check_website_accessibility.py
```

#### Data Sources
- **QS World University Rankings**: Direct JSON endpoint access for university data
- **University Websites**: Program-specific information and details
- **Ranking Indicators**: Academic reputation, employer reputation, faculty ratios

#### Data Flow
1. **Configuration** → Load settings and target URLs
2. **HTTP Requests** → Fetch web pages with rate limiting
3. **Data Extraction** → Parse HTML/JSON for university and program data
4. **Data Storage** → Store in Supabase unreviewed tables
5. **Logging** → Track progress and errors for analysis

#### Features
- **Rate Limiting**: Respectful crawling with configurable delays
- **Error Handling**: Robust retry mechanisms and error logging
- **Data Validation**: Schema validation before database insertion
- **Accessibility Checking**: Pre-crawl website availability verification
- **Docker Support**: Containerized execution environment

### d. Database Schema

The database follows a normalized structure with proper relationships:

#### Core Tables
- **profiles**: User profiles linked to Supabase auth.users
- **schools**: University information with rankings and metadata
- **programs**: Academic programs linked to schools
- **program_reviews**: User reviews for programs
- **school_reviews**: User reviews for schools
- **collections**: User-curated collections of schools (future)
- **collection_items**: Items within collections (future)

#### Key Features
- **UUID Primary Keys**: All tables use UUIDs for better distribution
- **Timestamps**: Automatic created_at tracking
- **Foreign Key Constraints**: Proper referential integrity
- **RLS Policies**: Granular access control at the database level

---

## 5. Development Infrastructure

### a. Docker Containerization

The application includes comprehensive Docker support for development and deployment.

#### Docker Services
```yaml
# docker-compose.yml
services:
  web:                    # Next.js development server
    build: Dockerfile.dev
    ports: 3000:3000
    volumes: Hot reloading
    
  crawler:                # Python web crawler
    build: Dockerfile.crawler
    profiles: crawler
    volumes: Data persistence
    environment: Supabase credentials
```

#### Docker Benefits
- **Consistent Development Environment**: All developers use the same setup
- **Isolated Services**: Separate containers for web app and crawler
- **Easy Deployment**: Containerized deployment to any platform
- **Hot Reloading**: Development with live code changes
- **Crawler Isolation**: Python crawler runs independently with its own dependencies

### b. Testing Framework

**Dual testing strategy** with Jest and Vitest for comprehensive coverage.

#### Testing Configuration
```javascript
// jest.config.cjs - Pure functions
const config = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
}

// vitest.config.ts - Server Components & API routes  
export default defineConfig({
  plugins: [react()],
  test: { environment: 'jsdom' },
})
```

### c. Code Quality Tools

- **ESLint**: Code linting with Next.js configuration
- **TypeScript**: Static type checking throughout the application
- **Prettier**: Code formatting (via Tailwind CSS)
- **Git Hooks**: Pre-commit validation (future)

---

## 6. Deployment & CI/CD

### a. Vercel Deployment

The application is optimized for Vercel deployment with the following features:

#### Vercel Configuration
```typescript
// next.config.ts
const nextConfig = {
  webpack: (config, { isServer }) => {
    // Supabase Edge Runtime optimization
    if (!isServer) {
      config.resolve.fallback = {
        fs: false,
        net: false,
        tls: false,
      };
    }
    return config;
  },
  async headers() {
    // Security headers and CORS configuration
  },
};
```

#### Deployment Benefits
- **Automatic Deployments**: Git-based CI/CD
- **Edge Functions**: Global distribution
- **Analytics**: Built-in performance monitoring
- **Preview Deployments**: Automatic staging environments
- **Environment Variables**: Secure configuration management

### b. Environment Management

#### Environment Variables
```bash
# Required for Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Optional for analytics
NEXT_PUBLIC_VERCEL_ANALYTICS_ID=
```

#### Environment Strategy
- **Development**: Local `.env.local` files
- **Staging**: Vercel preview deployments
- **Production**: Vercel production environment
- **Secrets**: Secure storage in Vercel dashboard

---

## 7. Data & Authentication Flow

### a. Data Flow

1. **Request**: User's browser makes a request to a Next.js page
2. **Server-Side Data Fetching**: Server Components directly query Supabase using secure server-side client
3. **RLS Enforcement**: Supabase enforces Row-Level Security policies on every query
4. **Render**: Server Component renders into HTML and sends to client
5. **Client-Side Interaction**: Client Components call Server Actions or API routes for mutations

### b. Authentication Flow

1. **Login/Register**: User submits credentials via client-side form
2. **Supabase Auth**: Server Action authenticates with Supabase Auth
3. **Session Cookie**: Middleware manages secure HTTP-only session cookies
4. **Route Protection**: Middleware checks session and admin status for protected routes
5. **Authenticated Requests**: Server Components access user session for authorized actions

### c. Security & RLS

#### Row-Level Security Policies
```sql
-- Example: Users can only edit their own reviews
CREATE POLICY "Users can update their own reviews." 
ON program_reviews 
FOR UPDATE 
WITH CHECK (auth.uid() = user_id);
```

#### Security Features
- **RLS Policies**: Database-level access control
- **HTTP-Only Cookies**: Secure session management
- **CORS Headers**: Proper cross-origin configuration
- **Input Validation**: Zod schema validation
- **Admin Authorization**: Role-based access control

---

## 8. Performance & Monitoring

### Performance Optimizations
- **Server Components**: Reduced client-side JavaScript
- **Static Generation**: Pre-rendered pages where possible
- **Image Optimization**: Next.js automatic image optimization
- **Code Splitting**: Automatic bundle optimization
- **Database Indexing**: Optimized queries with proper indexes

### Monitoring & Analytics
- **Vercel Analytics**: Performance metrics and user behavior
- **Error Tracking**: Built-in error monitoring
- **Database Monitoring**: Supabase dashboard metrics
- **Custom Metrics**: Application-specific tracking (future)

### Key Architecture Benefits

1. **Scalability**: Serverless architecture automatically scales with demand
2. **Security**: Multi-layer security with RLS, middleware, and validation
3. **Performance**: Server Components and static generation for optimal speed
4. **Developer Experience**: Hot reloading, comprehensive testing, and clear structure
5. **Maintainability**: Clear separation of concerns and modular architecture
6. **Monitoring**: Built-in analytics and error tracking
7. **Deployment**: Automated CI/CD with preview environments

---

## Summary

The AI School Recommendation App follows modern web development best practices with a focus on performance, security, and developer experience. The architecture leverages the latest technologies (Next.js 15, React 19, Supabase) while maintaining simplicity and scalability. The comprehensive dual testing strategy (Jest + Vitest), Docker containerization, and Vercel deployment with automated CI/CD ensure reliable development and production environments.
