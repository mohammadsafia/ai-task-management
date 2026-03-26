---
id: "5b3d7c63-2e45-4659-bbd7-583a03efebef"
entity_type: "task"
entity_id: "2c34b118-995c-45cc-b6d7-c6d95abcc49c"
title: "Build the board creation form with name, description, and background selection - Notes"
status: "todo"
priority: "high"
display_id: "MOH-21"
parent_task_id: "a8f7f683-1e0e-4b13-888d-6a6b568afa32"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:25.461385+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the frontend create-board form (modal or page) with name, description, and background selection, wired to the board creation API.

## Implementation Approach

1. Create a `CreateBoardModal` component with a controlled form
2. Name input: required, character limit, inline validation feedback
3. Optional description textarea
4. Background selector: row of selectable color/gradient swatches (predefined set), default pre-selected
5. Submit handler calls `POST /boards`; shows loading state to prevent double-submit
6. Success: close modal, navigate to new board or refetch dashboard data
7. Error: display API error messages without clearing form fields
8. Trigger button prominently placed on dashboard and in empty state

## Acceptance Criteria

- "Create board" trigger accessible from the dashboard
- Board name is required; inline error shown on empty submission
- Background defaults are pre-selected; user can change selection
- Submission shows a loading state and calls `POST /boards`
- Success navigates to the new board or refreshes the dashboard list
- API errors surfaced as human-readable messages without losing form state
- Dismissing the modal causes no side effects

## Technical Constraints

- Client-side validation before API call (name required)
- Predefined background options only — no file upload at this stage
- Loading state to prevent double-submission
- Accessible: label associations, keyboard navigation, focus management## Details

**Scope**: Create board form/modal UI, field validation, background color picker, API call to POST /boards, success navigation, error display.

**Out of Scope**: Dashboard listing UI (separate subtask), board settings editing (separate subtask), member invite flow (sibling task), column/card creation UI (sibling tasks).

**Implementation**: 1. Create a CreateBoardModal (or page) component with a controlled form. 2. Add a name input field with required validation and character limit feedback. 3. Add an optional description textarea. 4. Add a background selector — a row of swatchable color/gradient tiles, storing the selected identifier. 5. Wire the form submit handler to call POST /boards with the collected data. 6. On success: close the modal, navigate the user to the new board view, or trigger a dashboard data refetch. 7. On error: display field-level or form-level error messages returned by the API. 8. Ensure the "Create board" trigger button is prominently placed on the dashboard empty state and header.

**Constraints**: Form must enforce board name as required with client-side validation before submission., Background options should be a predefined set (not free-form image upload at this stage)., UI must provide clear loading state during the API call to prevent double-submission., Component should be accessible: proper label associations, keyboard navigation, focus management on modal open/close.

## Acceptance Criteria

- [ ] A 'Create board' button/trigger is accessible from the dashboard view.
- [ ] The form requires a board name and prevents submission when the field is empty, showing an inline error.
- [ ] A background option (color/gradient) can be selected; a default is pre-selected so the field is never empty.
- [ ] Submitting the form calls POST /boards with the correct payload and shows a loading indicator.
- [ ] On successful creation, the user is navigated to the new board or the dashboard refreshes to show it.
- [ ] If the API returns an error, the form displays a human-readable error message without losing the entered data.
- [ ] The form/modal can be dismissed without creating a board, leaving no side effects.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

