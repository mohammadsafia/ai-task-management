---
id: "ad11efff-8396-4966-a556-ca6174aff074"
entity_type: "task"
entity_id: "1324dedc-52b5-488e-9b37-06accb0ff47f"
title: "Users can register and authenticate securely - Notes"
status: "todo"
priority: "urgent"
display_id: "MOH-1"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:39:58.2568+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Users can register and authenticate securely so they can access a personalized, collaborative workspace.

Authentication is the foundation of the entire product. Without it, no board, task, or collaboration feature can exist. This establishes secure identity, session management, and user profile capabilities from day one.

## Experience

New users land on a registration screen and create an account with email and password. On success, they're dropped straight into their Dashboard. Returning users log in and their session is silently renewed via a refresh token — no interruption to their workflow. Users can visit their Profile at any time to update their display name, avatar, or password.

## Interaction

1. **Register** — Enter email + password → confirm → land on Dashboard
2. **Login** — Enter credentials → receive JWT → access all authenticated routes
3. **Stay logged in** — Refresh token (HttpOnly cookie) silently renews access without prompting re-login
4. **Update profile** — Navigate to Profile → edit display name, avatar URL, or password → save
5. **Logout** — Session cleared, redirected to login screen## Details

**User Capability**: Users can register with email/password, log in to receive a JWT, stay authenticated across page reloads, log out, and update their display name, avatar, and password via a profile page.

**Business Value**: Authentication is the prerequisite for every personalized and collaborative feature in the product. Without it, no other phase can proceed. It also establishes security posture (JWT, HttpOnly cookies, short-lived tokens) from day one.

**Functional Requirements**:
- POST /auth/register — accept email + password, hash password (bcrypt), create user record, return JWT access token
- POST /auth/login — validate credentials, return short-lived JWT (15 min) + set HttpOnly refresh token cookie
- POST /auth/refresh — issue new access token using refresh token cookie
- POST /auth/logout — invalidate refresh token
- GET /users/me — return current authenticated user's profile
- PATCH /users/me — update display name, avatar URL, password (with current password confirmation)
- Secure route middleware to validate JWT on all protected endpoints

**Data Model & Structure**:
- `users` table: id (UUID PK), email (unique, not null), password_hash (not null), display_name, avatar_url, created_at, updated_at
- `refresh_tokens` table (or blacklist strategy): token_hash, user_id (FK), expires_at, revoked_at

**Technical Approach**:
- Monorepo scaffolding: API server + client app setup, database connection, migration tooling
- JWT: short-lived access tokens (15 min), HttpOnly cookie for refresh tokens
- Password hashing: bcrypt (cost factor ≥ 12)
- Secure middleware: extract Bearer token, validate, attach user to request context

**User Workflows**:
1. New user visits app → clicks Register → enters email + password → lands on Dashboard
2. Returning user visits app → clicks Login → authenticates → lands on Dashboard
3. User navigates to Profile → updates display name or avatar → saves
4. User changes password → enters current password + new password → confirmed
5. User logs out → session cleared → redirected to login

**API/Interface Specifications**:
- POST /auth/register, POST /auth/login, POST /auth/refresh, POST /auth/logout
- GET /users/me, PATCH /users/me
- Auth middleware applied to all non-public routes

**Scope - INCLUDED**: Project scaffolding, user registration, login, JWT issuance, refresh token flow, logout, user profile read/update, secure route middleware, registration/login/profile UI screens.
**Scope - EXCLUDED**: Board creation (see "Boards can be created and managed"), member invitations, social/SSO auth (out of scope per PRD).

**Success Criteria**:
- User can register with a unique email and password
- User receives a JWT on login and can make authenticated requests
- Refresh token silently renews the session without re-login
- Profile updates persist and reflect across the app
- Unauthenticated requests to protected routes return 401
- Password is never stored in plaintext

**Constraints & Considerations**:
- Refresh tokens must be HttpOnly cookies to prevent XSS token theft
- Access tokens must expire in ≤ 15 minutes
- Email uniqueness enforced at DB level
- Avatar upload is URL-based for MVP (no file storage needed at this stage)

## Context

| Field | Value |
|-------|-------|
| testStrategy | A tester can register a new account, receive a valid JWT, make authenticated API calls, have their session silently refreshed, update their profile and see changes reflected, and be blocked from protected routes without a valid token. |

