---
id: "53c96b19-05ec-455d-b8bb-e6477d00b767"
entity_type: "task"
entity_id: "f33dfc51-05fc-4ec0-945d-59d67e56952f"
title: "Implement user registration endpoint with email and password - Notes"
status: "todo"
priority: "urgent"
display_id: "MOH-8"
parent_task_id: "1324dedc-52b5-488e-9b37-06accb0ff47f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:43:52.965788+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement the POST /auth/register endpoint that creates a new user account with a hashed password and issues JWT tokens.

## Implementation Approach

1. Define the request schema: `{ email: string, password: string }` with validation rules (valid email format, min password length/complexity)
2. Normalise email (lowercase, trim) and check uniqueness against the users table — return 409 if taken
3. Hash the password using bcrypt with cost factor ≥ 12
4. Insert the new user record (id, email, password_hash, display_name, created_at)
5. Sign a short-lived JWT access token (15 min) containing `{ sub: userId, email }`
6. Generate a long-lived refresh token, persist a hashed version to a `refresh_tokens` table
7. Set the refresh token in an HttpOnly, Secure, SameSite=Strict cookie
8. Return `{ accessToken, user: { id, email, displayName } }` with HTTP 201

## Acceptance Criteria

- POST /auth/register with valid email and password creates a user record and returns a signed JWT access token
- Password is stored as a bcrypt hash — plain text is never persisted
- Duplicate email returns 409 Conflict with a clear error message
- Invalid email or weak password returns 422 with field-level error details
- HttpOnly cookie containing a refresh token is set on successful registration
- Access token expiry is ≤ 15 minutes

## Technical Constraints

- Passwords hashed with bcrypt (cost factor ≥ 12)
- JWT access tokens max 15 min lifetime
- Refresh token stored in HttpOnly cookie only
- Email normalised before uniqueness check

## Files to Create

- `server/src/routes/auth.ts` — Auth router with register route
- `server/src/controllers/auth.controller.ts` — Registration handler logic
- `server/src/services/auth.service.ts` — Business logic: hash, token issuance
- `server/src/validators/auth.validator.ts` — Input schema and validation rules
- `server/src/db/migrations/001_create_users.sql` — Users table migration
- `server/src/db/migrations/002_create_refresh_tokens.sql` — Refresh tokens table## Details

**Scope**: POST /auth/register endpoint: input validation, password hashing (bcrypt), user persistence, JWT access token issuance, HttpOnly refresh token cookie setting

**Out of Scope**: Login, profile update, password reset, social auth, email verification flows — those are separate subtasks

**Constraints**: Passwords must be hashed with bcrypt (minimum cost factor 12), JWT access tokens must be short-lived (15 min max) per brief security requirements, Refresh token must be stored in an HttpOnly cookie to prevent XSS token leakage, Email must be normalised (lowercased, trimmed) before uniqueness check and storage

## Acceptance Criteria

- [ ] POST /auth/register with valid email and password creates a new user record and returns a signed JWT access token
- [ ] Password is stored as a bcrypt hash — plain text is never persisted
- [ ] Duplicate email registration returns a 409 Conflict response with a clear error message
- [ ] Invalid email format or password below minimum strength returns a 422 Unprocessable Entity with field-level error details
- [ ] HttpOnly cookie containing a refresh token is set on successful registration
- [ ] Access token has a short expiry (≤15 minutes) as specified in the brief's security requirements

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 5 |

