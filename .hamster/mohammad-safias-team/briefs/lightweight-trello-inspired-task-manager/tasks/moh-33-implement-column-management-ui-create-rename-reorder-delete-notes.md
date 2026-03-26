---
id: "6d387ba5-f0d4-4f9b-96f3-897c2a0602f5"
entity_type: "task"
entity_id: "92dc81e3-7e2d-4cb9-a05f-e8698302cd99"
title: "Implement column management UI (create, rename, reorder, delete) - Notes"
status: "todo"
priority: "high"
display_id: "MOH-33"
parent_task_id: "82118b63-4314-4f92-9a91-a8b0b80b350f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:45:11.127666+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement column management interactions (create, rename, reorder, delete) on top of the board canvas display layer.

## Implementation Approach

1. **Add column**: "Add column" button at end of columns row → inline input → confirm calls `POST /boards/:id/columns` → append to canvas
2. **Rename**: Click column header → editable input pre-filled with name → blur/Enter calls `PATCH /columns/:id` → update header; Escape cancels
3. **Reorder via drag**: Drag handle on column header → on drag-end compute new order → call `PATCH /boards/:id/columns/reorder`
4. **Reorder via arrows**: Left/Right arrow buttons as keyboard/accessibility fallback
5. **Delete**: Ellipsis menu → Delete option → confirmation dialog → `DELETE /columns/:id` → remove from state
6. Error feedback (toast or inline) if any API call fails

## Acceptance Criteria

- "Add column" inline flow creates the column and it appears in the canvas immediately
- Column title is editable inline; Escape cancels without saving
- Drag reorder persists on page reload
- Arrow button reorder works as an accessible fallback
- Delete requires confirmation before calling the API
- Failed API calls surface an error message without corrupting state

## Technical Constraints

- Rename must support Escape cancellation
- Delete requires a confirmation step
- Reorder API call fires once on drag-end, not per drag event
- Error states must be surfaced to the user## Details

**Scope**: Add column UI (button + name input), inline column rename, column reorder via drag handle or arrow buttons, delete column with confirmation, API calls for each action, UI state updates on success/failure.

**Out of Scope**: Column data model and API (separate subtask). Card creation controls (separate subtask). Drag-and-drop of cards between columns (sibling parent task). Board settings (sibling parent task).

**Implementation**: 1. Add an "Add column" button at the end of the columns row; on click, show an inline input for the column name and a confirm/cancel control; on confirm call POST /boards/:id/columns and prepend the new column. 2. Make the column header title click-to-edit: on click render an input pre-filled with the current name; on blur/enter call PATCH /columns/:id and update the header. 3. Add a drag handle to each column header for reordering; on drag-end compute the new order and call PATCH /boards/:id/columns/reorder with the updated ID array. 4. Add arrow buttons (left/right) as a keyboard/accessibility reorder fallback. 5. Add a column context menu or ellipsis button with a "Delete" option; on confirm call DELETE /columns/:id and remove the column from state. 6. Show inline error feedback if any API call fails.

**Constraints**: Rename must be cancellable without persisting changes (Escape key support), Delete action must include a confirmation step to prevent accidental deletion, Reorder must call the API once on drag-end, not on every drag event, All actions must provide user feedback on failure (error message or toast)

## Acceptance Criteria

- [ ] Clicking 'Add column' shows an inline name input; submitting creates the column and it appears in the canvas
- [ ] Clicking a column title makes it editable inline; confirming saves the new name via API; pressing Escape cancels without saving
- [ ] Columns can be reordered via drag handle; new order persists on page reload
- [ ] Arrow button controls allow reordering a column left or right as a keyboard fallback
- [ ] Clicking Delete on a column shows a confirmation prompt; confirming removes the column from the board
- [ ] Failed API calls surface an error message to the user without corrupting local state

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 6 |

