# Frontend Guidelines for Zer0 Automation Suite

This document outlines the architecture, design principles, styling, component structure, and best practices for building the frontend of the Zer0 Automation Suite using the `zer0-automation-suite` starter template. It is written in clear, everyday language to help any team member understand how things fit together and why we made certain choices.

## 1. Frontend Architecture

### Frameworks and Libraries
- **Next.js 15 (App Router)**: Provides a unified place for pages, layouts, and API routes. It handles both client and server rendering seamlessly, which is great for real-time data displays.
- **React 19 & TypeScript**: Combines React’s component model with TypeScript’s static types for more predictable, maintainable code.
- **Tailwind CSS v4 & Shadcn/ui**: A utility-first CSS framework plus a library of accessible, pre-built UI components. This pair lets us build pixel-perfect UIs quickly, with consistent spacing and typography.
- **Better Auth**: A template for auth flows (to be extended with Whop JWT validation).
- **Next.js API Routes**: For backend logic (scoring engine, alerts engine, automation engine) living alongside the frontend.

### Scalability, Maintainability, and Performance
- **File-based routing & modular structure**: New pages and API endpoints go into `app/` and `app/api/`. Everything stays in logical folders, so the app grows without becoming a maze.
- **Component-based**: Isolating UI pieces in `/components` makes it easy to update or reuse them in different parts of the app.
- **Type safety**: TypeScript + Drizzle ORM on the backend reduces runtime errors and keeps contracts between front and back tight.
- **Server & client components**: Offloading data fetching to server components when possible keeps bundles small and pages fast.

## 2. Design Principles

1. **Usability**: Make interactions obvious—buttons use clear labels, forms show helpful validation messages, and feedback (loading spinners, toasts) keeps users informed.
2. **Accessibility**: Follow WCAG guidelines:
   - Use semantic HTML (e.g., `<button>`, `<nav>`, `<header>`).
   - Ensure keyboard navigability and focus states.
   - Maintain color contrast ratios of at least 4.5:1 for text.
3. **Responsiveness**: Layouts adapt from mobile to desktop via Tailwind’s breakpoint utilities (e.g., `sm:`, `md:`, `lg:`).
4. **Consistency**: A unified look and feel—same spacing scale, typography, and component behaviors across all pages.
5. **Simplicity**: Strive for an “Apple-grade” minimal aesthetic: remove clutter, show only necessary controls, and guide users clearly through workflows.

## 3. Styling and Theming

### Styling Approach
- **Utility-first CSS**: Tailwind CSS v4 drives most styling through class names (e.g., `px-4 py-2 bg-blue-600 text-white rounded`).
- **Component-scoped files**: If a component needs custom CSS, we use CSS Modules (`.module.css`) alongside Tailwind.
- **No global overrides**: Avoid scattering custom CSS; keep styles close to where they’re used.

### CSS Methodology
We lean on Tailwind but organize component styles in folders using a light BEM-like structure for naming any custom classes:
```
/components/Button/
  ├─ Button.tsx
  ├─ Button.module.css   // custom styles, .btn--primary, .btn--disabled
  └─ index.ts            // re-exports
```

### Theming
- **Light & dark mode** supported out of the box via Tailwind’s `dark:` variants.
- **Theme switch** toggles `class="dark"` on `<html>`.
- **CSS variables** for colors are defined in `tailwind.config.js` under `theme.extend.colors`.

### Visual Style
- **Style**: Modern flat design with subtle glassmorphic cards for key panels (semi-transparent backgrounds, gentle blur).
- **Color palette**:
  - Primary: #005FCC (deep blue)
  - Secondary: #FFFFFF (white)
  - Accent: #8A2BE2 (purple)
  - Success: #22C55E (green)
  - Warning: #FBBF24 (yellow)
  - Danger: #EF4444 (red)
  - Background Light: #F9FAFB
  - Background Dark: #1F2937
  - Surface Light (cards): #FFFFFF
  - Surface Dark (cards): #111827
  - Border: #E5E7EB (light) / #374151 (dark)
  - Text Light: #111827
  - Text Dark: #F3F4F6

### Typography
- **Font family**: Inter, system-ui, -apple-system, BlinkMacSystemFont, sans-serif.
- **Scale**: Base font size 16px, headings sized via Tailwind’s `text-xl`, `text-2xl`, `text-3xl` presets.

## 4. Component Structure

- **Organized by feature**: Each component lives in its own folder under `/components`:
  - `components/AlertRuleForm/AlertRuleForm.tsx`
  - `components/ScoreGauge/ScoreGauge.tsx`
  - `components/AutomationNode/AutomationNode.tsx`
- **Reusability**: Shared primitives (buttons, inputs, modals) are built on top of Shadcn/ui and stored in `/components/ui`.
- **Index re-export**: Every folder has an `index.ts` for easy imports:
  ```ts
  // components/ui/index.ts
  export { Button } from './Button';
  export { Input } from './Input';
  ```

Benefits:
- Clear discovery of components.
- Easier to refactor or swap implementations.
- Scoped styles avoid naming clashes.

## 5. State Management

### Local Component State
- Use React `useState` for simple toggles, form inputs, and UI state.

### Shared Client State
- **React Context** for global flags (theme, auth status).
- **Zustand** for complex or graph-like state (e.g., automation builder canvas, node connections).

### Server State
- **React Query** (or SWR) for data that comes from Next.js API Routes:
  - Fetch alert lists, automation rules, Zer0Score.
  - Cache, refetch on focus, and show loading states automatically.

## 6. Routing and Navigation

- **File-based routing** with Next.js App Router:
  - `app/layout.tsx`: Base layout with header, footer, and theme provider.
  - `app/page.tsx`: Home or dashboard index.
  - `app/scan/page.tsx`, `app/alerts/page.tsx`, `app/automations/page.tsx`, `app/builder-marketplace/page.tsx`.
- **Dynamic routes**: Use `[id]` or `[...slug]` folders for detail pages.
- **Client-side navigation**: via `next/link` and `next/router`.
- **Protected routes**: Custom middleware in `middleware.ts` intercepts requests, validates Whop JWT, and redirects unauthorized users to login.

## 7. Performance Optimization

- **Dynamic imports**: Use `next/dynamic` to load heavy components (e.g., automation builder) only when needed.
- **Image optimization**: `next/image` automatically resizes and serves WebP when possible.
- **Code splitting**: Next.js splits code per route by default. Keep large libraries out of the initial bundle.
- **Caching & stale-while-revalidate**: React Query with short staleness for near-real-time data.
- **Asset optimization**: Minify CSS/JS through Vercel, and use Brotli/Gzip compression.

## 8. Testing and Quality Assurance

### Unit Testing
- **Jest + React Testing Library**:
  - Test individual components (Button, Form, etc.).
  - Mock Next.js router and React Query where needed.

### Integration Testing
- Write tests that render pages with mock API responses to verify data flows and UI states.

### End-to-End Testing
- **Playwright** (or Cypress):
  - Simulate user flows: signing in, scanning a token, creating an alert, running an automation.
  - Run tests in CI on every pull request.

### Linting & Formatting
- **ESLint** (with TypeScript rules) and **Prettier** ensure consistent code style.
- **Tailwind CSS lint plugin** to catch unused styles.

## 9. Conclusion and Overall Frontend Summary

The Zer0 Automation Suite frontend is built on a modern, scalable stack centered around Next.js 15, React 19, and TypeScript. We use Tailwind CSS and Shadcn/ui for a fast, consistent, and accessible UI. Our architecture—file-based routing, component-driven structure, and clear state management—ensures maintainability as the app grows.

By following these guidelines—focusing on usability, accessibility, performance, and a clean, minimal design—you’ll deliver an Apple-grade experience that meets user needs and aligns with our product goals. Whether you’re extending the template with a custom alerts engine or building out the automation builder, this document should guide you through every step of the frontend journey.
