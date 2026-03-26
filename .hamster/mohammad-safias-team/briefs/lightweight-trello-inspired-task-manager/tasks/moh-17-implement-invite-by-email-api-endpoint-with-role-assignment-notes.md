---
id: "4e5fd94d-1f62-4a10-8d6e-01c8439559e4"
entity_type: "task"
entity_id: "5486237d-efbf-456e-bcbd-53aad91bba02"
title: "Implement invite-by-email API endpoint with role assignment - Notes"
status: "todo"
priority: "high"
display_id: "MOH-17"
parent_task_id: "5eed4fee-2d6a-4cdf-9fd0-c21cec22f651"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:14.832485+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the API endpoint for inviting a user to a board by email and assigning them a role (Admin or Member).

## Implementation Approach

1. Define route `POST /boards/:boardId/members` protected by auth middleware.
2. Authorize the caller — verify they are an Owner or Admin on the board; return 403 otherwise.
3. Validate request body: `email` (required, valid format) and `role` (must be Admin or Member).
4. Look up the user by email.

- If found: create a board_members record immediately with the given role; return 201.
- If not found: create a pending invitation record keyed by email + boardId; return 202.

1. Reject if the target is already an active member (409 Conflict).
2. Reject Owner role assignment (400 Bad Request).

## Acceptance Criteria

- POST /boards/:boardId/members returns 201 and creates a membership record when an Owner or Admin invites a valid existing user with a permitted role.
- If the invited email does not match an existing user, a pending invitation record is created and a 202 response is returned.
- Requests from non-Owner/Admin members return 403 Forbidden.
- Attempting to assign the Owner role via this endpoint returns 400 Bad Request.
- Inviting a user who is already an active board member returns 409 Conflict with a descriptive error message.
- Attempting to invite to a board the caller is not a member of returns 403 or 404.

## Technical Constraints

- Auth middleware must be applied; unauthenticated requests return 401.
- Role assignment restricted to Admin or Member only through this endpoint.## Details

**Scope**: POST /boards/:boardId/members endpoint accepting email and role; authorization check (caller must be Owner or Admin); user lookup by email; immediate membership creation if user exists; pending invitation record if user does not exist; duplicate membership rejection; role restriction (Admins cannot assign Owner role).

**Out of Scope**: Email sending to the invitee (notifications sibling task), front-end invite UI (separate subtask), member listing endpoint (separate subtask), board CRUD (sibling parent task).

**Constraints**: Endpoint must be protected by auth middleware — unauthenticated requests return 401., Authorization must verify the caller is an Owner or Admin on the specified board before proceeding., Role assignment is limited to Admin or Member via invite; Owner cannot be assigned through this endpoint., Returns 409 Conflict if the target user is already an active member.

## Acceptance Criteria

- [ ] POST /boards/:boardId/members returns 201 and creates a membership record when an Owner or Admin invites a valid existing user with a permitted role.
- [ ] If the invited email does not match an existing user, a pending invitation record is created and a 202 response is returned.
- [ ] Requests from non-Owner/Admin members return 403 Forbidden.
- [ ] Attempting to assign the Owner role via this endpoint returns 400 Bad Request.
- [ ] Inviting a user who is already an active board member returns 409 Conflict with a descriptive error message.
- [ ] Attempting to invite to a board the caller is not a member of returns 403 or 404.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 5 |

