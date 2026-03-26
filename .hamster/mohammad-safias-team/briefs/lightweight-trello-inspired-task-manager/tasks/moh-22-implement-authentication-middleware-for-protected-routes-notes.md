---
id: "94a34370-cf33-4942-a4f9-0f2e01a91363"
entity_type: "task"
entity_id: "1ef665cc-9b89-4b38-9eb0-475585c166d9"
title: "Implement authentication middleware for protected routes - Notes"
status: "todo"
priority: "urgent"
display_id: "MOH-22"
parent_task_id: "1324dedc-52b5-488e-9b37-06accb0ff47f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:31.637645+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build a reusable, stateless JWT authentication middleware that validates access tokens and attaches user context to protected requests.

## Implementation Approach

1. Create an `authenticate` middleware function
2. Extract the `Authorization` header and parse the `Bearer <token>` value — return 401 if absent or malformed
3. Call `jwt.verify(token, JWT_SECRET)` — catch `TokenExpiredError` and `JsonWebTokenError`, both return 401
4. Cast the decoded payload to a typed `JwtPayload` interface `{ sub: string, email: string }`
5. Attach `{ userId: payload.sub, email: payload.email }` to `req.user`
6. Call `next()` to continue the middleware chain
7. Augment the Express `Request` type with `user?: AuthenticatedUser` via a `.d.ts` declaration

## Acceptance Criteria

- Requests with valid, unexpired JWT are allowed through with req.user populated
- Requests missing the Authorization header return 401 Unauthorized
- Requests with malformed or tampered JWT return 401 Unauthorized
- Requests with expired JWT return 401 Unauthorized
- Middleware is exported as a reusable function applicable to any route or router
- TypeScript types ensure req.user is fully typed with at least userId and email

## Technical Constraints

- Stateless — no database calls on every request
- Returns 401 (not 403) for all token failures
- Token extracted from Authorization: Bearer header
- req.user typed via TypeScript declaration merging

## Files to Create

- `server/src/middleware/authenticate.ts` — JWT verification middleware
- `server/src/types/express.d.ts` — TypeScript Request type augmentation for req.user## Details

**Scope**: JWT verification middleware that validates access tokens and attaches decoded user context to the request; TypeScript type augmentation for request.user

**Out of Scope**: Role-based or board-level permission checks (those belong in the board/member sibling tasks), refresh token handling, route definitions for specific resources

**Constraints**: Middleware must be stateless — no database calls on every request; rely on JWT signature verification only, Must return 401 (not 403) when token is absent or invalid, per HTTP semantics, Token must be extracted from the Authorization: Bearer <token> header, Decoded payload must be typed (TypeScript) and attached as req.user with at minimum userId and email fields

## Acceptance Criteria

- [ ] Requests with a valid, unexpired JWT in the Authorization header are allowed through with req.user populated
- [ ] Requests with a missing Authorization header return 401 Unauthorized
- [ ] Requests with a malformed or tampered JWT return 401 Unauthorized
- [ ] Requests with an expired JWT return 401 Unauthorized (not 403)
- [ ] Middleware is exported as a reusable function that can be applied to any route or router
- [ ] TypeScript types ensure req.user is fully typed with at minimum userId and email fields

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 3 |

