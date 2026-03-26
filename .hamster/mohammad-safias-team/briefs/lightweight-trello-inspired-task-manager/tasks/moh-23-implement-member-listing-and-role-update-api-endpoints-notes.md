---
id: "6164331c-107f-4a94-8085-0f2aafa15ddd"
entity_type: "task"
entity_id: "fcdfa7ef-4011-423c-83e1-d8450193fb30"
title: "Implement member listing and role update API endpoints - Notes"
status: "todo"
priority: "medium"
display_id: "MOH-23"
parent_task_id: "5eed4fee-2d6a-4cdf-9fd0-c21cec22f651"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:31.650675+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build API endpoints for listing board members and updating a member's role.

## Implementation Approach

1. Define `GET /boards/:boardId/members` — auth + membership check, then query board_members joined with users to return display name, avatar, role, and joinedAt.
2. Define `PATCH /boards/:boardId/members/:userId` — auth + membership check, authorize based on caller role vs. target role, validate new role (not Owner), apply update, return updated record.
3. Implement role-based authorization matrix:

- Owner → can update any member's role (except re-assigning Owner).
- Admin → can only update Members' roles.
- Member → cannot update any roles (403).

## Acceptance Criteria

- GET /boards/:boardId/members returns a list of all active members including their userId, display name, avatar, role, and joinedAt fields.
- GET /boards/:boardId/members returns 403 for users who are not members of the board.
- PATCH /boards/:boardId/members/:userId updates the role of the target member and returns the updated record when called by an Owner or Admin with appropriate scope.
- Attempting to set a role to Owner via PATCH returns 400 Bad Request.
- An Admin attempting to update an Owner or other Admin's role returns 403.
- Updating a non-existent membership returns 404.

## Technical Constraints

- Both endpoints require authentication and active board membership for the caller.
- Owner role cannot be transferred via PATCH.## Details

**Scope**: GET /boards/:boardId/members endpoint returning all active members with their roles; PATCH /boards/:boardId/members/:userId endpoint for role updates; authorization logic for who can update whose role; validation that the Owner role cannot be re-assigned via this endpoint.

**Out of Scope**: Member removal (DELETE endpoint, separate subtask), invite flow (separate subtask), front-end UI (separate subtask).

**Constraints**: Both endpoints must require authentication and active board membership for the caller., The Owner role cannot be transferred via the PATCH endpoint (return 400 if attempted)., Admins cannot update the role of other Admins or the Owner — only Members are within their update scope.

## Acceptance Criteria

- [ ] GET /boards/:boardId/members returns a list of all active members including their userId, display name, avatar, role, and joinedAt fields.
- [ ] GET /boards/:boardId/members returns 403 for users who are not members of the board.
- [ ] PATCH /boards/:boardId/members/:userId updates the role of the target member and returns the updated record when called by an Owner or Admin with appropriate scope.
- [ ] Attempting to set a role to Owner via PATCH returns 400 Bad Request.
- [ ] An Admin attempting to update an Owner or other Admin's role returns 403.
- [ ] Updating a non-existent membership returns 404.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

