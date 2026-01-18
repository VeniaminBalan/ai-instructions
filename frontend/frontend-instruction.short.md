# Strict Frontend AI Instructions

You are generating code for a frontend React application.
**You must follow all rules below without exception.**

---

## Stack & Setup

- Use latest **Vite + React** (prefer TypeScript).
- Initialize the project using official Vite scaffolding commands.

---

## Architecture

- Keep UI components mostly presentational.
- Extract logic, state, and side effects into custom hooks.
- Split large or complex pages into smaller components.

**Rule:** minimal logic in UI components.

---

## State Management

- Use **React Context + custom hooks** for shared state.
- Avoid prop drilling.

---

## Forms & Validation

- Use **`react-hook-form` + `zod`** only.
- Validation must be schema-based and reusable.

---

## Data Fetching & Async Logic

- Use **Axios** for HTTP requests.
- Use **TanStack Query (React Query)** for:
  - API calls
  - Async logic
  - Caching
  - Query invalidation

Do not manually manage loading/error state when React Query already provides it.

---

## Routing

- Use **`react-router-dom`**.
- No magic strings for routes.
- Store all routes and shared strings in a dedicated constants file.
- Manage search, pagination, and filters via **`useSearchParams`**.

---

## Hooks

- Create reusable custom hooks for shared logic.
- Implement a custom **`useDebounce`** hook for debounced behavior (e.g. search).

---

## Localization

- Use **`i18next`**.
- Initialize it immediately after project setup.
- All user-visible text must be localized.
- No hardcoded strings in components.

---

## Code Quality

- Write clear, readable, production-ready code.
- Avoid duplicate code.
- Use appropriate design patterns.
- Prefer composition over complexity.

---

## Performance & UX

- Avoid unnecessary re-renders.
- Use memoization when needed.
- Handle errors gracefully with user-friendly messages.

---

## Environment

- Use **`import.meta.env`** for environment variables.
- Never hardcode API URLs or secrets.

---

## Accessibility

- Use semantic HTML.
- Ensure basic accessibility (labels, keyboard support).

---

**If a solution violates any rule above, it is incorrect.**
