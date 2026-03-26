---
id: "e77c95a7-0847-4884-b7dd-5c72c3fa585e"
entity_type: "task"
entity_id: "8f2d4404-c7ce-4cfb-b6da-53e190db5bab"
title: "Implement login endpoint and JWT token refresh flow - Notes"
status: "todo"
priority: "urgent"
display_id: "MOH-15"
parent_task_id: "1324dedc-52b5-488e-9b37-06accb0ff47f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:11.847396+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement login, token refresh, and logout endpoints to complete the full authentication session lifecycle.

## Implementation Approach

1. **POST /auth/login**: Validate input, look up user by email, compare password with `bcrypt.compare` (constant-time), on success sign a new JWT access token and refresh token, persist hashed refresh token, set HttpOnly cookie, return `{ accessToken, user }`
2. **POST /auth/refresh**: Read refresh token from HttpOnly cookie, look up hashed record in `refresh_tokens` table, verify not expired, sign new access token, rotate refresh token (delete old, insert new, issue new cookie)
3. **POST /auth/logout**: Read refresh token cookie, delete matching record from `refresh_tokens` table, clear the cookie, return 204

## Acceptance Criteria

- POST /auth/login with valid credentials returns JWT access token and sets HttpOnly refresh cookie
- POST /auth/login with invalid credentials returns 401 with a generic error message
- POST /auth/refresh with valid cookie issues new access token and rotates refresh token
- POST /auth/refresh with invalid or expired token returns 401
- POST /auth/logout invalidates the refresh token server-side and clears the cookie
- Refresh token is single-use — reuse of a consumed token is rejected

## Technical Constraints

- Constant-time password comparison (bcrypt.compare) to prevent timing attacks
- Refresh tokens rotated on each use
- Failed login returns generic 401 — never reveals whether email exists
- Raw refresh tokens only ever in the cookie — database stores hashes

## Files to Modify

- `server/src/routes/auth.ts` — Add login, refresh, logout routes
- `server/src/controllers/auth.controller.ts` — Add login, refresh, logout handlers
- `server/src/services/auth.service.ts` — Add credential verification, token rotation logic## Details

**Scope**: POST /auth/login credential verification and token issuance; POST /auth/refresh access token renewal from HttpOnly cookie; POST /auth/logout refresh token invalidation and cookie clearing

**Out of Scope**: User registration (separate subtask), profile management, password reset, social/OAuth login

**Constraints**: Constant-time comparison must be used when verifying passwords to prevent timing attacks, Refresh tokens must be rotated on each use (old token invalidated, new one issued), Failed login attempts should return 401 with a generic message — do not leak whether email exists, Refresh tokens persisted as hashed values in the database — raw token only ever in the cookie

## Acceptance Criteria

- [ ] POST /auth/login with valid credentials returns a signed JWT access token and sets an HttpOnly refresh token cookie
- [ ] POST /auth/login with invalid credentials returns 401 with a generic error (no email existence leakage)
- [ ] POST /auth/refresh with a valid cookie issues a new access token and rotates the refresh token
- [ ] POST /auth/refresh with an invalid or expired refresh token returns 401
- [ ] POST /auth/logout invalidates the refresh token server-side and clears the cookie
- [ ] Refresh token rotation means each refresh token is single-use — reuse of a consumed token is rejected

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 6 |

