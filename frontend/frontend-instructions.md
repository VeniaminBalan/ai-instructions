# Frontend Application Instructions

This document defines mandatory rules and best practices for building frontend applications in this repository.
AI assistants (Copilot, Claude, etc.) must strictly follow these instructions when generating or modifying code.

---

## 1. Project Setup

The frontend must be built using the latest stable version of:

- **Vite**
- **React**

Use the official Vite scaffolding commands to initialize the project.

Prefer **TypeScript** for all new projects unless explicitly stated otherwise.

Keep the project compatible with modern browsers.

---

## 2. Project Structure & Architecture

Follow a **feature-based folder structure** when possible.

Separate concerns clearly:

- **UI components** → rendering only
- **Hooks** → logic and side effects
- **Services / API** → data fetching and external communication
- **Utils** → pure helper functions

### Component Rules

If a page becomes large or complex, split it into:

- Smaller, reusable components
- One or more custom hooks that extract state and logic

**Rule of thumb:**

> UI components should contain minimal logic and mostly JSX

---

## 3. State Management

Use **React Context + custom hooks** for shared or global state.

Avoid prop drilling when context is more appropriate.

Local component state should remain local whenever possible.

---

## 4. Custom Hooks

Create custom hooks for:

- Frequently used logic
- Complex state handling
- Side effects

Hooks must:

- Be reusable
- Follow the `useXxx` naming convention
- Contain no UI logic

### Required Hooks

Implement a custom **`useDebounce`** hook for debounced execution
(e.g. search inputs, filters, API calls)

---

## 5. Forms & Validation

**Mandatory libraries:**

- **`react-hook-form`** for form handling
- **`zod`** for schema validation

Validation logic must be:

- Centralized
- Strongly typed
- Reusable when possible

---

## 6. API & Async Data Handling

Use **Axios** for all HTTP requests.

Use **TanStack Query (React Query)** for:

- API calls
- Async operations
- Caching
- Background refetching
- Query invalidation

### React Query Rules

Always define:

- Query keys properly
- Cache invalidation rules

Avoid manual loading/error state handling when React Query already provides it.

---

## 7. Routing & Navigation

Use **`react-router-dom`** for routing.

Do **NOT** use magic strings for routes.

Create a dedicated file for:

- Route paths
- Route names
- Other shared string constants

### URL State

Query parameters such as:

- Search
- Pagination
- Filters

Must be stored and managed using:

- **`useSearchParams`** from `react-router-dom`

---

## 8. Localization (i18n)

Use **`i18next`** for localization.

Localization must be:

- Initialized as early as possible after project creation
- Used in all components

Avoid hardcoded user-visible strings.

**All text must go through the translation system.**

---

## 9. Styling

Use a consistent styling approach across the project.

Avoid inline styles unless strictly necessary.

Prefer:

- CSS Modules, or
- Styled solutions agreed upon in the project

Ensure styles are:

- Responsive
- Maintainable
- Scalable

---

## 10. Error Handling

Handle API and async errors gracefully.

Prefer:

- Centralized error handling
- User-friendly error messages

**Never expose raw backend or stack trace errors to users.**

---

## 11. Performance Best Practices

Avoid unnecessary re-renders.

Use:

- `useMemo`
- `useCallback`
- Code splitting and lazy loading when appropriate

Large lists must be optimized (pagination or virtualization).

---

## 12. Code Quality & Patterns

Write clear, readable, and self-documenting code.

Use design patterns where appropriate.

Avoid:

- Duplicate code
- Over-engineering
- Premature optimization

Prefer composition over inheritance.

---

## 13. Accessibility (A11y)

Use semantic HTML.

Ensure:

- Proper labels for inputs
- Keyboard navigation
- Screen reader compatibility

**Accessibility is not optional.**

---

## 14. Environment & Configuration

Use environment variables via:

- **`import.meta.env`**

Never hardcode:

- API URLs
- Secrets
- Environment-specific values

---

## 15. Testing (If Applicable)

Write tests for:

- Critical logic
- Custom hooks
- Key components

Prefer:

- Unit tests for logic
- Integration tests for features

---

## 16. General Rules

- Follow React and TypeScript best practices.
- Keep dependencies minimal and justified.
- Code must be production-ready.
- AI-generated code must comply with all rules above.
