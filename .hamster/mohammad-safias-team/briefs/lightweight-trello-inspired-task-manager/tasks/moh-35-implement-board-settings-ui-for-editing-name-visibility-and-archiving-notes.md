---
id: "fc8b85f2-5869-4ab1-b028-2a3ceb9547bd"
entity_type: "task"
entity_id: "ee46bf3b-0cc9-4bfd-b4eb-d70366a84d13"
title: "Implement board settings UI for editing name, visibility, and archiving - Notes"
status: "todo"
priority: "medium"
display_id: "MOH-35"
parent_task_id: "a8f7f683-1e0e-4b13-888d-6a6b568afa32"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:45:14.070562+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the board settings panel allowing owners and admins to edit board name, description, visibility, and archive the board.

## Implementation Approach

1. Add a "Board Settings" trigger (gear icon / menu) in the board view, visible to owners/admins only
2. Create `BoardSettingsPanel` pre-populated with current name, description, and visibility
3. Save button calls `PATCH /boards/:id` with changed fields; update local state on success
4. Validate: name field required — prevent saving empty name
5. "Archive Board" section with a clearly labelled button (visually distinct/destructive styling)
6. Archive click opens a confirmation dialog explaining the action (data preserved, board hidden)
7. On confirmation, call the archive endpoint; redirect to dashboard on success
8. Ensure archived board disappears from the dashboard list
9. Surface API errors as readable messages

## Acceptance Criteria

- Settings trigger visible within the board view, only for owners/admins
- Form pre-populated with current board values
- Saving calls `PATCH /boards/:id` and reflects changes in the UI immediately
- Empty board name blocked by inline validation
- Archive requires a confirmation dialog before proceeding
- Successful archive redirects to dashboard; board removed from listing
- Member-role users do not see edit or archive controls
- API errors shown as human-readable messages

## Technical Constraints

- Edit and archive controls conditionally rendered by role (owner/admin only)
- Archive requires explicit confirmation — no single-click destructive action
- Post-archive redirect away from the board view
- Name field required validation on save## Details

**Scope**: Board settings panel/modal UI, edit form for name, description, visibility; save via PATCH /boards/:id; archive action with confirmation dialog; post-archive redirect; permission-based visibility of controls.

**Out of Scope**: Board creation form (separate subtask), member invite/remove UI (sibling task), column or card management (sibling tasks), background change after creation is optional but in scope if simple.

**Implementation**: 1. Add a "Board Settings" entry point (gear icon or menu item) visible within the board view, shown only to owners/admins. 2. Create a BoardSettingsPanel component with a form pre-populated with the current board name, description, and visibility. 3. Wire the Save button to call PATCH /boards/:id with changed fields only. 4. On save success, update the local board state/cache to reflect the new values. 5. Add an "Archive Board" section with a clearly labeled button. 6. On clicking archive, show a confirmation dialog explaining the action (board will be hidden, data preserved). 7. On confirmation, call the archive endpoint (PATCH with archivedAt or DELETE /boards/:id depending on API design). 8. On successful archive, redirect the user to the dashboard and ensure the board is no longer shown in the board list. 9. Show appropriate error messages if save or archive fails.

**Constraints**: Settings controls (edit and archive) must be conditionally rendered or disabled based on the current user's role on the board (owner or admin only)., Archive action must require an explicit confirmation step — no single-click destructive actions., After a successful archive, the user must be redirected away from the board (e.g. to dashboard) since the board is no longer accessible., Name field must retain required validation (cannot save with an empty name).

## Acceptance Criteria

- [ ] A board settings entry point (button/menu) is accessible within the board view and visible only to owners and admins.
- [ ] The settings form is pre-populated with the current board name, description, and visibility.
- [ ] Saving changes to name, description, or visibility calls PATCH /boards/:id and immediately reflects the updates in the UI.
- [ ] Attempting to save with an empty board name shows a validation error and does not submit.
- [ ] An 'Archive Board' option is available in board settings with a confirmation dialog before proceeding.
- [ ] Confirming the archive action archives the board and redirects the user to the dashboard.
- [ ] The archived board no longer appears in the dashboard board list.
- [ ] Users with a 'Member' role (non-owner, non-admin) do not see the edit or archive controls.
- [ ] API errors during save or archive are surfaced as user-readable error messages.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

