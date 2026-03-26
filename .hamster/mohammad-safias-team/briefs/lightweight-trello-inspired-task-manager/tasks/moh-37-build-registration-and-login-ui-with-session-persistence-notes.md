---
id: "ba002841-ca29-442a-9bce-7ebd8f2526ab"
entity_type: "task"
entity_id: "41064a37-280f-41ea-b0f6-779dcc43cee2"
title: "Build registration and login UI with session persistence - Notes"
status: "todo"
priority: "high"
display_id: "MOH-37"
parent_task_id: "1324dedc-52b5-488e-9b37-06accb0ff47f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:45:17.52752+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the registration and login pages, auth state management, silent token refresh, and protected route logic for the frontend.

## Implementation Approach

1. **AuthContext / store**: Create a React context (or Zustand/Redux slice) holding `{ user, accessToken, setAuth, clearAuth }` — token lives in memory only
2. **Register page** (`/register`): Form with email, password, confirmPassword fields; client-side validation; call POST /auth/register; on success dispatch setAuth and redirect to dashboard
3. **Login page** (`/login`): Form with email, password fields; call POST /auth/login; on success dispatch setAuth and redirect; redirect to /login if already at auth routes while authenticated
4. **Silent refresh on init**: In the root/app component, call POST /auth/refresh on mount — if successful, populate auth context; if it fails, leave user unauthenticated
5. **API client interceptor**: Wrap fetch/axios so 401 responses trigger one silent refresh attempt before retrying the original request; if refresh fails, clear auth and redirect to /login
6. **ProtectedRoute component**: HOC or wrapper that checks auth context; renders children if authenticated, redirects to /login if not

## Acceptance Criteria

- Register page submits to POST /auth/register and redirects on success
- Login page submits to POST /auth/login and redirects on success
- Successful login stores access token in memory, not localStorage
- Unauthenticated users visiting protected routes are redirected to /login
- On app load, silent refresh restores session if refresh cookie is valid
- Field-level validation errors (duplicate email, weak password, wrong credentials) shown inline
- Logout clears in-memory token, calls POST /auth/logout, and redirects to /login

## Technical Constraints

- Access token stored in memory only (React state) — NOT localStorage
- Silent refresh on every app init
- 401 interceptor with single retry after refresh
- Field-level errors matched to API 422 response format

## Files to Create

- `client/src/context/AuthContext.tsx` — Auth state context and provider
- `client/src/pages/RegisterPage.tsx` — Registration form page
- `client/src/pages/LoginPage.tsx` — Login form page
- `client/src/components/ProtectedRoute.tsx` — Auth guard wrapper component
- `client/src/lib/apiClient.ts` — HTTP client with 401 interceptor and silent refresh## Details

**Scope**: Register page UI and form logic; Login page UI and form logic; auth state context/store with access token in memory; silent refresh on app init and 401 responses; protected route wrapper that redirects unauthenticated users

**Out of Scope**: Dashboard and board pages (sibling tasks), profile edit UI (belongs to this parent task's profile concerns but is a separate UI surface), password reset UI, social login buttons

**Constraints**: Access token must be stored in memory (React state or equivalent) — NOT in localStorage or sessionStorage to prevent XSS exposure, Silent token refresh must occur on app startup by calling POST /auth/refresh before rendering protected content, An HTTP interceptor or wrapper must catch 401 responses and attempt a silent refresh before retrying the original request once, Forms must show field-level validation errors matching the API's 422 responses

## Acceptance Criteria

- [ ] Register page renders email, password, and confirm-password fields and submits to POST /auth/register on form submit
- [ ] Login page renders email and password fields and submits to POST /auth/login
- [ ] Successful login stores the access token in memory and redirects the user to the authenticated dashboard route
- [ ] Unauthenticated users visiting any protected route are redirected to /login
- [ ] On app load, a silent refresh call is made and if successful the user is restored to their session without re-entering credentials
- [ ] Form validation errors (duplicate email, invalid format, wrong password) are displayed inline next to the relevant field
- [ ] Logout clears in-memory token, calls POST /auth/logout, and redirects to /login

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 6 |

