---
id: "8376bf46-b499-477b-95ef-0e0fbd93540d"
entity_type: "task"
entity_id: "945048da-3f55-425e-ab4e-77a4651774b5"
title: "Implement member removal API endpoint - Notes"
status: "todo"
priority: "medium"
display_id: "MOH-28"
parent_task_id: "5eed4fee-2d6a-4cdf-9fd0-c21cec22f651"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:46.874605+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the API endpoint for an Owner or Admin to remove a member from a board.

## Implementation Approach

1. Define `DELETE /boards/:boardId/members/:userId` protected by auth middleware.
2. Verify the caller is an active Owner or Admin on the board.
3. Apply authorization matrix:

- Owner → can remove any non-Owner member.
- Admin → can remove Members only (not other Admins or Owner).
- Member → 403.

1. Prevent removal of the board Owner (400 Bad Request).
2. Delete the board_members record and return 204 No Content.
3. Return 404 if the target membership does not exist.

## Acceptance Criteria

- DELETE /boards/:boardId/members/:userId returns 204 when an Owner removes a non-Owner member.
- DELETE /boards/:boardId/members/:userId returns 204 when an Admin removes a Member.
- Attempting to remove the board Owner returns 400 Bad Request.
- An Admin attempting to remove another Admin returns 403 Forbidden.
- A Member attempting to remove anyone returns 403 Forbidden.
- Attempting to remove a user who is not a member of the board returns 404.
- The board_members record is fully deleted after a successful removal.

## Technical Constraints

- Auth middleware required; caller must be an active Owner or Admin on the board.
- Board must always retain at least one Owner.## Details

**Scope**: DELETE /boards/:boardId/members/:userId endpoint; authorization checks (Owner can remove non-Owners, Admin can remove Members only); prevention of Owner removal; 204 response on success; 403/404 error cases.

**Out of Scope**: Self-removal / leaving a board, cascading updates to card assignments (sibling tasks), front-end UI for removal (separate subtask), activity log entries for removal (notifications sibling task).

**Constraints**: Auth middleware required; caller must be an active Owner or Admin on the board., Cannot remove the board Owner — return 400 if attempted., Admins cannot remove other Admins or the Owner — return 403., Returns 204 No Content on successful removal.

## Acceptance Criteria

- [ ] DELETE /boards/:boardId/members/:userId returns 204 when an Owner removes a non-Owner member.
- [ ] DELETE /boards/:boardId/members/:userId returns 204 when an Admin removes a Member.
- [ ] Attempting to remove the board Owner returns 400 Bad Request.
- [ ] An Admin attempting to remove another Admin returns 403 Forbidden.
- [ ] A Member attempting to remove anyone returns 403 Forbidden.
- [ ] Attempting to remove a user who is not a member of the board returns 404.
- [ ] The board_members record is fully deleted after a successful removal.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 3 |

