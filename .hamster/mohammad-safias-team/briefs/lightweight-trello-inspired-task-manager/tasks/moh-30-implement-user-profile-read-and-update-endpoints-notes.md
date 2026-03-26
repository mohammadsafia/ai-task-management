---
id: "2f090933-69bd-4136-94aa-b22d2a9d440e"
entity_type: "task"
entity_id: "f830ea75-a2a8-40d6-9501-1396a6ceaae6"
title: "Implement user profile read and update endpoints - Notes"
status: "todo"
priority: "high"
display_id: "MOH-30"
parent_task_id: "1324dedc-52b5-488e-9b37-06accb0ff47f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:51.954304+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement profile read and update endpoints so authenticated users can view and modify their display name, avatar URL, and password.

## Implementation Approach

1. **GET /users/me**: Query user by `req.user.userId`, return `{ id, email, displayName, avatarUrl, createdAt }` — exclude password_hash from the SELECT
2. **PATCH /users/me**: Accept optional `{ displayName?, avatarUrl? }`, validate field types, run UPDATE WHERE id = userId, return updated profile
3. **PATCH /users/me/password**: Accept `{ currentPassword, newPassword }`, fetch user record (including hash), run `bcrypt.compare(currentPassword, hash)` — return 400 on mismatch; hash newPassword and UPDATE
4. Mount all routes under `/users` router protected by the `authenticate` middleware

## Acceptance Criteria

- GET /users/me returns id, email, displayName, avatarUrl, createdAt — never the password hash
- PATCH /users/me updates displayName and/or avatarUrl and returns the updated profile
- PATCH /users/me with no recognised fields returns current profile unchanged
- PATCH /users/me/password with correct currentPassword updates the hash and returns 200
- PATCH /users/me/password with incorrect currentPassword returns 400
- All endpoints return 401 without a valid JWT

## Technical Constraints

- Must use the authenticate middleware from the prior subtask
- Password change requires bcrypt verification of current password
- Avatar stored as URL string for MVP (no file upload)
- Password hash never returned in responses

## Files to Create

- `server/src/routes/users.ts` — Users router with /me routes
- `server/src/controllers/users.controller.ts` — Profile read/update handlers
- `server/src/services/users.service.ts` — Profile query and update logic## Details

**Scope**: GET /users/me profile retrieval; PATCH /users/me display name and avatar update; PATCH /users/me/password password change with current password verification

**Out of Scope**: Avatar file upload/storage (out of scope for MVP per brief), account deletion, email change flow, admin user management

**Constraints**: All endpoints must be protected by the authentication middleware from the prior subtask, Password change must verify currentPassword with bcrypt.compare before accepting newPassword, Avatar field should accept a URL string (not file upload) for MVP — file uploads are deferred per the brief, Response must never include the password_hash field

## Acceptance Criteria

- [ ] GET /users/me returns the authenticated user's id, email, displayName, avatarUrl, and createdAt — never the password hash
- [ ] PATCH /users/me with a valid displayName or avatarUrl updates those fields and returns the updated profile
- [ ] PATCH /users/me with no recognised fields returns the current profile unchanged (no error)
- [ ] PATCH /users/me/password with correct currentPassword and valid newPassword updates the hash and returns 200
- [ ] PATCH /users/me/password with an incorrect currentPassword returns 400 with an appropriate error
- [ ] All endpoints return 401 if called without a valid JWT

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

