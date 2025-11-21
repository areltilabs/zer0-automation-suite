# Security Guidelines for `zer0-automation-suite`

This document outlines the security best practices and implementation guidance for the **Zer0 Automation Suite & Safety Scanner**, built as a Next.js 15 full-stack starter template. It is intended to ensure that security is integrated by design, from development through deployment.

---

## 1. Core Security Principles

1. **Security by Design**: Embed security requirements at every phase—design, implementation, testing, and deployment.  
2. **Least Privilege**: Grant only the minimum permissions needed to each component, service, and user.  
3. **Defense in Depth**: Apply layered controls (network, application, data) so one failure does not compromise the system.  
4. **Input Validation & Output Encoding**: Treat all inputs as untrusted. Validate strictly and encode outputs to prevent XSS, injection, and other attacks.  
5. **Fail Securely**: Handle all errors without revealing sensitive information; default to safe behavior on failure.  
6. **Secure Defaults**: Ensure all new features and configs ship with the most restrictive, secure settings.  
7. **Keep Security Simple**: Use clear, maintainable controls and avoid unnecessary complexity.

---

## 2. Project Architecture & Technology Overview

- **Frontend**: Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Shadcn/ui.  
- **Backend**: Next.js API Routes, custom Whop JWT middleware, Drizzle ORM for PostgreSQL.  
- **Authentication**: Better Auth template extended with Whop JWT validation, RBAC by subscription tier.  
- **Data Stores**: PostgreSQL (primary), Redis (caching & job queue).  
- **Worker**: Separate process (e.g., Fly.io or Docker Compose) for Alerts Engine using BullMQ or node-cron.  
- **Hosting**: Vercel for frontend/API, Fly.io (or similar) for background workers.  
- **Dev Environment**: Docker Compose with Postgres, Redis, application services.  

---

## 3. Authentication & Access Control

### 3.1 Whop JWT Middleware
- Implement a **central `middleware.ts`** to:
  - Validate JWT signature (avoid `none` algorithm).  
  - Check token `exp`, `iat`, and custom claims (e.g., subscription tier).  
  - Deny expired or tampered tokens—return HTTP 401/403 responses without stack traces.  
  - Attach minimal user context (`userId`, `roles`, `tier`) to the request object.

### 3.2 Role-Based Access Control (RBAC)
- Define roles and tiers (`free`, `pro`, `enterprise`) with explicit permission sets.  
- Enforce authorization server-side on every API route and server component.  
- Avoid privilege escalation by never trusting client-side flags.

### 3.3 Session & Cookie Management
- If issuing cookies, set `HttpOnly`, `Secure`, and `SameSite=Strict`/`Lax`.  
- For JWT in cookies, rotate tokens periodically and implement logout/blacklisting.  
- Enforce short idle timeouts and absolute session durations.

### 3.4 Multi-Factor Authentication (MFA)
- Offer TOTP or SMS-based MFA for sensitive actions (account settings, subscription changes).

---

## 4. Input Handling & Processing

### 4.1 Validation & Sanitization
- Use a schema validation library (e.g., Zod) in API routes and server components.  
- Reject or sanitize unexpected fields—fail early with clear, non-verbose errors.  

### 4.2 Prevent Injection
- Use **Drizzle ORM** prepared statements to prevent SQL injection.  
- Sanitize any OS commands or shell invocations if introduced in workers.

### 4.3 XSS & Template Injection
- Encode all dynamic content in React (`dangerouslySetInnerHTML` only with sanitized HTML).  
- Implement a strict Content Security Policy (CSP) to limit script sources.

### 4.4 File Uploads (Future Extensions)
- Validate MIME types and file signatures.  
- Restrict file size.  
- Store outside webroot with randomized filenames.  
- Scan uploaded files for malware.

---

## 5. Data Protection & Privacy

### 5.1 Encryption in Transit & At Rest
- Enforce HTTPS (TLS 1.2+).  
- Configure HSTS with a long max-age in production.  
- Use database-level encryption or rely on managed cloud providers offering encryption at rest.

### 5.2 Secrets Management
- Do **not** hardcode secrets in source.  
- Use environment variables injected via Vercel’s Secrets, or a vault solution (AWS Secrets Manager, Vault).  
- Limit access to secret stores by IAM policies.

### 5.3 Sensitive Data Handling
- Hash any stored passwords/credentials with Argon2 or bcrypt (if local auth is used).  
- Mask PII in logs and error messages.  
- Purge logs containing sensitive info; use redaction where needed.

### 5.4 GDPR/CCPA Considerations
- Provide data export and deletion endpoints.  
- Capture and respect user consent for tracking and notifications.

---

## 6. API & Service Security

### 6.1 Rate Limiting & Throttling
- Integrate a rate limiter (e.g., `next-rate-limit`, Redis-backed) to guard against brute force and DDoS.  

### 6.2 CORS Policy
- Configure Next.js custom headers to allow only whitelisted origins.  
- Reject preflight requests from unknown domains.

### 6.3 API Versioning & HTTP Methods
- Prefix stable endpoints (e.g., `/api/v1/score`).  
- Enforce correct verbs (GET for reads, POST for creates, PUT/PATCH for updates, DELETE for removals).

### 6.4 Data Minimization
- Return only required fields in API responses.  
- Avoid leaking internal IDs or sensitive flags.

---

## 7. Web Application Security Hygiene

### 7.1 HTTP Security Headers
In `next.config.js` or middleware, set:
- `Content-Security-Policy`: restrict scripts, styles, fonts, frames.  
- `Strict-Transport-Security`: `max-age=63072000; includeSubDomains; preload`.  
- `X-Content-Type-Options: nosniff`.  
- `X-Frame-Options: DENY`.  
- `Referrer-Policy: no-referrer-when-downgrade` or stricter.

### 7.2 CSRF Protection
- For state-changing forms, implement anti-CSRF tokens (e.g., double submit cookie).  
- Validate tokens on each POST/PUT/DELETE request.

### 7.3 Secure Storage on Client
- Avoid storing JWTs or PII in `localStorage` or `sessionStorage`.  
- Leverage HttpOnly cookies where possible.

### 7.4 Subresource Integrity (SRI)
- When using CDN scripts/styles, include SRI hashes in `<script>`/`<link>` tags.

---

## 8. Infrastructure & Deployment

### 8.1 Docker & Local Development
- Use a `.dockerignore`.  
- Run Postgres and Redis in isolated networks.  
- Bind services to internal addresses (no 0.0.0.0 in production).  

### 8.2 Production Hardening
- Disable debug mode and verbose logging.  
- Rotate application secrets on changes.  
- Automate security updates for OS and runtimes.  

### 8.3 Network Controls
- Expose only necessary ports (e.g., 80/443 externally, 6379 internal).  
- Use security groups or firewalls to isolate worker and database networks.

### 8.4 Monitoring & Alerting
- Integrate Sentry or similar for error monitoring.  
- Centralize logs (e.g., LogDNA, Datadog) and set alert thresholds.

---

## 9. Dependency Management

- Maintain a lockfile (`package-lock.json`) and audit dependencies regularly with `npm audit`.  
- Subscribe to Dependabot or Snyk for CVE alerts.  
- Remove unused packages to minimize attack surface.  
- Vet third-party UI libraries (Shadcn/ui) and ORM tools (Drizzle) for active maintenance.

---

## 10. Testing & CI/CD Security

- Enforce unit and integration tests for all critical logic (scoring, alert triggers).  
- Use end-to-end tests (Playwright/Cypress) to catch regressions and UI injection flaws.  
- Integrate static analysis (ESLint, TypeScript strict mode) and SAST tools in your CI pipeline.  
- Require code reviews and security sign-off for pull requests.

---

By following these guidelines, the **zer0-automation-suite** will adhere to industry-standard security practices, reducing risk and laying a strong foundation for building a trustworthy, production-grade SaaS platform. Regularly revisit and update these controls as the project evolves and new threats emerge.