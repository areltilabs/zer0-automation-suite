# Backend Structure Document for zer0-automation-suite

This document outlines the backend setup for the zer0-automation-suite, also known as the Zer0 Automation Suite & Safety Scanner. It details the architecture, database, APIs, hosting, infrastructure, security, monitoring, and maintenance in everyday language, ensuring clarity for any reader.

## 1. Backend Architecture

### Overall Design
- We use a **unified Next.js 15 (App Router)** codebase that houses both frontend pages and backend API routes.  
- Core services (like scoring, alert evaluation, and wallet analysis) are implemented as modular services in a `/lib` folder.  
- We follow a **service-oriented pattern**, where each service is independent, testable, and replaced easily if needed.

### Frameworks and Patterns
- **Next.js API Routes** provide server-side endpoints in the same project.  
- **TypeScript** ensures type safety end to end.  
- **Drizzle ORM** offers a type-safe layer for database interactions.  
- **Docker Compose** for a consistent local environment (PostgreSQL, Redis, app, and worker).

### Scalability, Maintainability, Performance
- **Scalability:** Vercel auto-scales API routes; Fly.io or similar runs background workers that can be scaled independently.  
- **Maintainability:** Clear separation: UI components in `/components`, business logic in `/lib`, API endpoints in `/app/api`, schema in `/db`.  
- **Performance:** Caching via Redis, server components for faster data fetching, and global CDN for static assets.

## 2. Database Management

### Technology and Type
- We use **PostgreSQL**, a relational SQL database.  
- **Drizzle ORM** manages schema definitions, migrations, and queries with TypeScript.

### Data Structure and Access
- Data is organized into tables for users, alerts, automations, usage quotas, and marketplace templates.  
- We run migrations via Drizzle to evolve the schema as features grow.  
- A connection pool (e.g., `pg-pool`) ensures efficient database connections.

### Data Practices
- Regular **backups** and **read replicas** (if needed) protect against data loss and distribute read load.  
- **Indexing** on frequently queried columns (e.g., user ID, token address) for faster lookups.

## 3. Database Schema

Below is a human-readable overview followed by SQL for PostgreSQL.

### Human-Readable Schema
- **User**: Stores login credentials, Whop subscription tier, and profile info.  
- **AlertRule**: User-defined conditions (e.g., token price drop).  
- **AutomationRule**: Configurations for workflows and actions.  
- **UserUsage**: Tracks API calls, alerts triggered, and automation runs against subscription limits.  
- **MarketplaceTemplate**: Prebuilt automation blueprints users can import.

### PostgreSQL Schema (SQL)
```sql
CREATE TABLE "User" (
  id SERIAL PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  whop_subscription_tier TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE AlertRule (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES "User"(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  condition JSONB NOT NULL,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE AutomationRule (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES "User"(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  workflow JSONB NOT NULL,
  version INT DEFAULT 1,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE UserUsage (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES "User"(id) ON DELETE CASCADE,
  month_year TEXT NOT NULL,
  api_calls INT DEFAULT 0,
  alerts_triggered INT DEFAULT 0,
  automations_run INT DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE MarketplaceTemplate (
  id SERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  workflow JSONB NOT NULL,
  created_by INT REFERENCES "User"(id),
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

## 4. API Design and Endpoints

### Approach
- We follow a **RESTful** style within Next.js API Routes.  
- Each route lives under `/app/api` and serves JSON responses.  
- Custom middleware validates Whop JWT on protected routes.

### Key Endpoints
- **POST /api/auth/login**: Handle login, issue session cookie or JWT.  
- **GET /api/score**: Accepts a token address, orchestrates data fetch from external services, returns Zer0Score.  
- **POST /api/alerts**: Create a new alert rule.  
- **GET /api/alerts**: List users existing alerts.  
- **PUT /api/alerts/:id**: Update an alert rule.  
- **DELETE /api/alerts/:id**: Deactivate an alert rule.  
- **POST /api/automations**: Save a new automation workflow.  
- **GET /api/automations**: List automations.  
- **POST /api/marketplace/import**: Import a template into users automations.  
- **WebSocket /realtime** (optional): Push real-time notifications.

## 5. Hosting Solutions

### Cloud Providers
- **Vercel** hosts the Next.js frontend and API routes.  
- A **Fly.io** (or similar) service runs background workers for the Alerts Engine.  
- **Docker Compose** is used locally.

### Benefits
- **Reliability:** Vercel’s global network and automatic failover.  
- **Scalability:** Automatic scaling of serverless functions and isolated workers.  
- **Cost-effectiveness:** Pay-per-use on Vercel, predictable pricing for workers.

## 6. Infrastructure Components

- **Load Balancer:** Handled by Vercel’s edge network.  
- **Caching:** Redis stores intermediate data (e.g., recent scores, alert matches) and powers BullMQ queues.  
- **Message Queue:** BullMQ (built on Redis) manages scheduled alert checks.  
- **Content Delivery Network (CDN):** Vercel’s global CDN for static assets and Next.js pages.  
- **Worker Process:** A container running a cron or BullMQ worker handles background tasks (alerts evaluation, workflow execution).  
- **WebSockets:** Optional real-time layer via Socket.io or a managed service (Pusher, Ably) for in-app notifications.

## 7. Security Measures

- **Authentication:** Custom middleware validates Whop JWT; fallback to Better Auth session for local dev.  
- **Authorization:** Middleware enforces subscription tier limits (API quotas, alert count).  
- **Data Encryption:** TLS for data in transit; PostgreSQL encryption at rest (cloud provider default).  
- **Secure Headers:** Helmet-like headers via custom Next.js middleware.  
- **Environment Variables:** Secrets stored in Vercel and worker service dashboards, not in code.  
- **Rate Limiting:** Throttle requests per user to protect against abuse.

## 8. Monitoring and Maintenance

### Monitoring Tools
- **Sentry:** Captures errors and performance issues in API routes and worker processes.  
- **Vercel Analytics:** Tracks overall traffic, latency, and HTTP error rates.  
- **Redis Monitoring:** Built-in Redis dashboards or external tools (e.g., RedisInsight) for cache health.

### Maintenance Strategies
- **Automated Backups:** Scheduled nightly dumps of PostgreSQL.  
- **Schema Migrations:** Managed via Drizzle migration scripts.  
- **Dependency Updates:** Regular audits and upgrade cycles.  
- **CI/CD Pipeline:** Vercel deploys on push to main; pull requests trigger tests.  
- **Health Checks:** Worker endpoint or cron job pings to ensure the background service is running.

## 9. Conclusion and Overall Backend Summary

The zer0-automation-suite backend uses Next.js API Routes, TypeScript, Drizzle ORM, and PostgreSQL to deliver a scalable, maintainable, and high-performance foundation. Redis and BullMQ power real-time alerting and background jobs. Hosting on Vercel and Fly.io ensures reliability and cost effectiveness. Security measures like JWT validation, TLS encryption, and rate limiting protect user data. Monitoring tools (Sentry, Vercel Analytics) and maintenance processes (automated backups, migrations) keep the system healthy. Together, these components align perfectly with the projects goals: a production-grade "Zapier for Solana" that is robust, extensible, and easy to maintain.