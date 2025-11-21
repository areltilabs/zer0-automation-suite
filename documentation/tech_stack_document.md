# Tech Stack Document for zer0-automation-suite

This document explains, in everyday language, the technology choices behind the **zer0-automation-suite** starter template. It shows how each piece fits together to give you a secure, fast, and user-friendly foundation for building your Solana-based automation and safety scanner platform.

## 1. Frontend Technologies

**What we use on the user-facing side and why**

- **Next.js 15 (App Router)**
  - A popular web framework that gives us both pages and backend endpoints in one project. It makes development faster and helps deliver pages more quickly to users.
  - Supports server-side rendering and static site generation, which makes your app load faster and feel more responsive.

- **React 19 & TypeScript**
  - React is the library that builds dynamic user interfaces. TypeScript adds typed checks so we catch mistakes early and maintain a reliable codebase.

- **Tailwind CSS v4**
  - A utility-first styling tool that lets us design interfaces quickly by applying small, reusable CSS classes.
  - Speeds up development and keeps the final styles consistent across the app.

- **Shadcn/ui components**
  - A set of pre-built, accessible UI elements that match Tailwind’s design system.
  - Helps us achieve a clean, "Apple-grade" look without building every button and form from scratch.

- **Built-in Theming (Light/Dark Mode)**
  - Users can switch between light and dark themes effortlessly, giving the app a polished, modern feel.

## 2. Backend Technologies

**How we handle data, logic, and user requests**

- **Next.js API Routes**
  - Lets us create server-side endpoints inside the same codebase as the frontend. We’ll use these endpoints for:
    - **Zer0 Engine** (calculating token scores)  
    - **Alerts Engine** (evaluating alert conditions)  
    - **Automation Engine** (running user-defined workflows)

- **Better Auth + Custom Whop JWT Middleware**
  - The template ships with a ready-to-go authentication flow using Better Auth. We extend this with a custom middleware that:
    - Validates JWT tokens issued by Whop (your subscription and payment provider).  
    - Checks the user’s subscription tier to control access to paid features.

- **Drizzle ORM + PostgreSQL**
  - **Drizzle ORM** offers type-safe database queries, so your code and database stay in sync.  
  - **PostgreSQL** is a reliable, scalable relational database for storing:
    - User profiles and subscription data  
    - Definitions of alert rules and automation rules  
    - Usage logs and quotas

## 3. Infrastructure and Deployment

**Where the app lives and how it gets updated**

- **Version Control: Git & GitHub**
  - Every change is tracked, reviewed, and merged through pull requests for safe collaboration.

- **Continuous Integration/Continuous Deployment (CI/CD)**
  - Set up with GitHub Actions to run tests and build previews automatically whenever you push code.

- **Containerized Development: Docker & Docker Compose**
  - Provides a consistent local environment with:
    - A Postgres database  
    - (Optional) A Redis service for caching and background jobs

- **Hosting**
  - **Vercel** for deploying the frontend and serverless API routes—offering global CDN, automatic SSL, and seamless Next.js support.
  - **Fly.io** (or a similar service) for running background workers that:
    - Process scheduled tasks (e.g., checking alerts)  
    - Handle long-running jobs outside of Vercel’s serverless limits

## 4. Third-Party Integrations

**External services that add key features**

- **Whop**
  - Manages user subscriptions and billing. We use its JWT tokens to protect premium features.

- **Helius & Birdeye**
  - Blockchain data providers for fetching Solana token information and on-chain events used in the scoring engine.

- **Redis (with BullMQ or node-cron)**
  - Acts as a fast in-memory store for:
    - Caching frequently requested data  
    - Running job queues for the Alerts Engine

- **Real-Time Notifications (optional)**
  - **Socket.io**, **Pusher**, or **Ably** can be added if you need live updates or in-app notifications.

- **Error Monitoring & Logging**
  - **Sentry** (or a similar tool) tracks and alerts on runtime errors, helping you fix issues quickly.

## 5. Security and Performance Considerations

**How we keep data safe and the app running smoothly**

- **Authentication & Authorization**
  - Secure login using JWTs and server-side validation in middleware.  
  - Role- and tier-based access control to protect premium features.

- **Secure Data Handling**
  - Environment variables store secrets (API keys, database URLs) outside the code.
  - HTTPS enforced by Vercel ensures encrypted communication.

- **Performance Optimizations**
  - Server-side rendering for initial page loads and client-side navigation for a snappy feel.
  - Caching with Redis reduces repeated external API calls.
  - Image and asset optimization built into Next.js minimizes download sizes.

## 6. Conclusion and Overall Tech Stack Summary

We chose this stack to give you:

- **Speed of development:** Next.js, Tailwind CSS, and Shadcn/ui let you build features fast.
- **Reliability and scalability:** TypeScript, Drizzle ORM, and PostgreSQL ensure data integrity and maintainability.
- **Ease of deployment:** Docker, GitHub Actions, and Vercel/Fly.io make it straightforward to ship updates.
- **Extensibility:** Modular structure (/app, /components, /lib, /db) lets you plug in new services like real-time notifications or additional analytics.

By combining these technologies, the **zer0-automation-suite** starter becomes a solid, end-to-end foundation—letting you focus on your unique business logic (Zer0 Engine, Alerts, Automations) and deliver a polished, production-ready SaaS product.