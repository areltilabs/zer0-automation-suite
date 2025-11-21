# Project Requirements Document (PRD): Zer0 Automation Suite & Safety Scanner

## 1. Project Overview

The **Zer0 Automation Suite & Safety Scanner** is a Solana-focused, full-stack web application starter template built on Next.js 15. It serves as a plug-and-play foundation—complete with authentication, database setup, API routes, theming, and a collection of UI components—so you can quickly build a production-grade “Zapier for Solana.” At its core, it solves the overhead of wiring up common SaaS concerns (login, data models, UI layout) and lets your team focus on the unique business logic: scoring tokens, triggering alerts, and defining automations.

This repository is being built to accelerate time-to-market and ensure consistency and reliability from day one. Key objectives for the first version include a secure user flow (via Whop JWT), a token scanning interface that computes and displays a `Zer0Score`, a CRUD system for user-defined alert rules, and a visual automation builder. Success will be measured by delivering a working Scan page, an Alerts management section, and a save/loadable Automations workspace—each backed by type-safe database interactions and ready for real-world deployment.

## 2. In-Scope vs. Out-of-Scope

**In-Scope (Version 1)**
- Next.js 15 project scaffold with App Router
- User authentication & authorization using Better Auth plus custom Whop JWT validation middleware
- Protected dashboard with navigation to 4 main pages: `/scan`, `/alerts`, `/automations`, `/builder-marketplace`
- Scan page: token address input → Next.js API route → Zer0Score computation → UI gauge & details
- Alerts CRUD: list, create, update, delete alert rules stored in PostgreSQL via Drizzle ORM
- Automation Builder: drag-and-drop node interface, save/load workflows to the database
- UI components: Shadcn/ui + Tailwind CSS v4, including theme toggle (light/dark)
- API Routes for core services: scoring, alerts, automations
- Database schema setup: users, alert_rules, automation_rules, user_usage
- Docker Compose local environment: Next.js app, PostgreSQL, Redis

**Out-of-Scope (Phase 2 and beyond)**
- Background worker process for running scheduled alerts (Alerts Engine)
- Real-time WebSocket or push notifications
- Advanced state management beyond React Context (e.g., full Zustand integration)
- End-to-end testing suite (Cypress or Playwright) and high coverage unit tests
- Marketplace templates (beyond a placeholder page)
- Mobile-specific UI or native app support
- Analytics dashboard, production monitoring (Sentry), or advanced logging

## 3. User Flow

When a new user arrives at the site, they see a landing page prompting them to sign up or log in. After creating an account or signing in via Whop, the custom middleware validates the JWT, checks the subscription tier, and redirects the user to the protected dashboard. The dashboard displays a top navigation bar and side menu linking to the Scan, Alerts, Automations, and Builder Marketplace sections.

On the **Scan** page, the user enters a Solana token address into an input field and clicks “Scan.” The frontend calls the `/api/score` endpoint, which orchestrates data fetching and scoring services before returning a `Zer0Score` and detailed metrics. Next, the user can navigate to **Alerts**, click “Add Alert,” define conditions (e.g., score < threshold), and save. Finally, under **Automations**, they open a visual canvas, drag trigger and action nodes, connect them, and hit “Save”—this posts to `/api/automations`, persists the workflow, and readies it for execution.

## 4. Core Features

- **Authentication & Authorization**: Secure signup/login using Better Auth; custom Next.js middleware to validate Whop JWT and enforce subscription tiers.
- **Protected Dashboard**: Central hub with navigation and summary widgets for recent scans and alerts.
- **Scan Interface**: Input token address → server-side scoring → gauge component + detailed analytics.
- **Alert Management**: Full CRUD UI to define, edit, and delete alert rules; persisted with Drizzle ORM.
- **Automation Builder**: Visual drag-and-drop workflow editor; save/load via API; nodes represent triggers (alerts) and actions (API calls).
- **API Routes**: Next.js API handlers for `/api/score`, `/api/alerts`, `/api/automations`.
- **Type-Safe Database Layer**: Drizzle ORM schemas for users, alert_rules, automation_rules, user_usage.
- **UI Component Library**: Shadcn/ui primitives + Tailwind CSS for consistent, accessible, Apple-grade styling; theme switcher built-in.
- **Local Dev Environment**: Docker Compose setup with PostgreSQL and Redis; environment parity for all developers.

## 5. Tech Stack & Tools

- Frontend: Next.js 15 (App Router), React 19, TypeScript
- Styling & Components: Tailwind CSS v4, Shadcn/ui
- Authentication: Better Auth template + custom Whop JWT middleware in `middleware.ts`
- Backend: Next.js API Routes (Node.js), modular services in `/lib` (DataFetcherService, ScoringService, WalletService)
- Database: PostgreSQL accessed via Drizzle ORM in `/db/schema`
- Caching & Queueing: Redis (for future background worker and caching layer)
- Containerization: Docker & Docker Compose
- Deployment: Vercel (app & API), Fly.io (background worker)
- Background Jobs: Node-cron or BullMQ (future)
- State Management: React Context (simple flows); recommend Zustand for complex builder state
- IDE & Plugins: VSCode with Tailwind Intellisense, Drizzle VSCode extension
- AI Models: N/A

## 6. Non-Functional Requirements

- **Performance**: API response times ≤ 500 ms; Scan page initial render < 2 s; interactive UI events < 100 ms
- **Scalability**: Support 1,000 concurrent users; database indexing for alert/automation lookups
- **Security**: HTTPS everywhere; JWT validation in middleware; OWASP Top 10 mitigations; secure HTTP headers
- **Compliance**: GDPR & CCPA considerations for any personal data; data encryption at rest and in transit
- **Usability**: WCAG 2.1 AA accessibility; mobile-responsive layout; clear error messages
- **Reliability**: 99.9% uptime target; automated health checks
- **Maintainability**: ESLint + Prettier enforced; modular code structure; future testing coverage target of 80%

## 7. Constraints & Assumptions

- Whop’s JWT authentication service is available and stable
- External Solana data sources (Helius, Birdeye) have predictable rate limits
- Developers will use Docker for local setup; Redis can be added via Compose
- Team is proficient in Next.js, React, TypeScript
- Vercel and Fly.io accounts are provisioned for deployment
- No legacy code or monolithic dependencies outside this starter

## 8. Known Issues & Potential Pitfalls

- **API Rate Limits**: External data providers may throttle requests—implement Redis caching and exponential backoff
- **Background Job Isolation**: Next.js serverless isn’t suited for long-running tasks—requires a separate worker container
- **Complex State in Builder**: React Context may not scale for graph-based workflows—plan for Zustand or Jotai integration
- **CORS & Proxy Config**: Local dev calls to API routes must handle CORS or use Next.js rewrites
- **Middleware Ordering**: Custom JWT middleware in Next.js may conflict with edge functions—test route protections thoroughly
- **Database Migrations**: Drizzle migration files must be versioned carefully to avoid schema drift in production
- **Redis Single Point of Failure**: For production, consider a managed/high-availability Redis cluster

---
This PRD provides a clear, unambiguous blueprint for the AI model (and development team) to generate detailed technical documents—ranging from Tech Stack specs to API definitions and file structure guidelines—without any missing information.