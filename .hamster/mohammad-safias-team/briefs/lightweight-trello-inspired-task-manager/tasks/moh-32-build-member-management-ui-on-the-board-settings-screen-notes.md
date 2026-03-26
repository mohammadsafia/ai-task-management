---
id: "362c5d73-20b3-475e-9ff5-5b583e553fa3"
entity_type: "task"
entity_id: "f252879b-607c-45b2-b3aa-70add7cc7d53"
title: "Build member management UI on the board settings screen - Notes"
status: "todo"
priority: "medium"
display_id: "MOH-32"
parent_task_id: "5eed4fee-2d6a-4cdf-9fd0-c21cec22f651"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:45:08.08663+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the front-end member management UI enabling Owners and Admins to invite users, view members, update roles, and remove members.

## Implementation Approach

1. Create a member management panel/page component within the board settings area.
2. On mount, fetch `GET /boards/:boardId/members` and render the member list.
3. Render each member row with: avatar, display name, role badge, role dropdown (conditional), and remove button (conditional) — all conditioned on the viewer's own role.
4. Implement the invite form: email text input + role select (Admin | Member) + submit button; validate email client-side; call `POST /boards/:boardId/members`; show success/error inline.
5. Wire role dropdown to `PATCH /boards/:boardId/members/:userId` with an optimistic update and error rollback.
6. Wire remove button (with confirmation dialog) to `DELETE /boards/:boardId/members/:userId`; remove row from list on success.
7. Handle loading spinners and error states for all async operations.

## Acceptance Criteria

- The member management panel displays all current board members with avatar, name, and role badge.
- An Owner sees role dropdowns and remove buttons for all non-Owner members.
- An Admin sees role dropdowns and remove buttons only for Member-role users.
- A Member sees the list in read-only mode with no action controls.
- The invite form submits a POST request with email and role, and displays success or error feedback inline.
- Changing a member's role via the dropdown calls PATCH and updates the displayed role without a full page reload.
- Clicking remove calls DELETE and removes the member from the list on success.
- All action buttons are disabled/hidden appropriately based on the caller's role, not just visually but functionally.

## Technical Constraints

- UI actions must be conditionally rendered based on authenticated user's role — not just CSS visibility.
- Email format validated client-side before submission.
- Role changes and removals must show a confirmation prompt before API calls.## Details

**Scope**: Invite form (email input + role selector + submit); member list with avatar, name, role badge; role update dropdown per member row (gated by caller role); remove button per member row (gated by caller role); loading and error states for all actions; connection to GET, POST, PATCH, DELETE /boards/:boardId/members API endpoints.

**Out of Scope**: Email notification UI/logic (notifications sibling task), board settings fields like name and visibility (sibling task 'Boards can be created and managed'), card assignment UI (sibling task 'Cards can be moved and have rich details').

**Constraints**: UI actions must be conditionally rendered based on the authenticated user's role on the board — not just hidden via CSS., Invite form must validate email format client-side before submission., Role changes and removals must prompt user confirmation before calling the API., UI must handle API error responses gracefully and display user-friendly messages.

## Acceptance Criteria

- [ ] The member management panel displays all current board members with avatar, name, and role badge.
- [ ] An Owner sees role dropdowns and remove buttons for all non-Owner members.
- [ ] An Admin sees role dropdowns and remove buttons only for Member-role users.
- [ ] A Member sees the list in read-only mode with no action controls.
- [ ] The invite form submits a POST request with email and role, and displays success or error feedback inline.
- [ ] Changing a member's role via the dropdown calls PATCH and updates the displayed role without a full page reload.
- [ ] Clicking remove calls DELETE and removes the member from the list on success.
- [ ] All action buttons are disabled/hidden appropriately based on the caller's role, not just visually but functionally.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 6 |

