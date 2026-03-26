---
id: "edd29a0d-6359-4850-9841-af9ab0aa14ce"
entity_type: "task"
entity_id: "ec41bf00-f561-4f71-852b-5b9180ead205"
title: "Implement card creation UI within columns - Notes"
status: "todo"
priority: "high"
display_id: "MOH-38"
parent_task_id: "82118b63-4314-4f92-9a91-a8b0b80b350f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:45:32.664329+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement the inline card creation form within each column, allowing users to add a card with a title in one click.

## Implementation Approach

1. Add "+ Add card" button at the bottom of each column's card list
2. On click: replace button with an inline form (textarea/input for title + Save/Cancel controls); auto-focus input
3. **Save / Enter**: validate non-empty title → call `POST /columns/:id/cards` → append new card to column state → reset form to button
4. **Cancel / Escape**: dismiss form, restore "+ Add card" button
5. Disable Save button while API request is in-flight
6. On API failure: keep form open with entered text + show error message

## Acceptance Criteria

- Each column shows "+ Add card" at the bottom of its card list
- Clicking it opens an inline form with a focused title input
- Valid title creates the card and appends it without a page reload
- Escape dismisses the form without creating a card
- Empty title submission is blocked with an inline validation message
- Save button disabled while API call is in-flight
- API failure keeps form open with entered title and shows error

## Technical Constraints

- Auto-focus title input on form open
- Client-side empty title validation before API call
- Disable Save during in-flight requests to prevent duplicates
- Escape key must dismiss the form## Details

**Scope**: Per-column '+ Add card' button, inline title input form, Enter/Escape keyboard shortcuts, POST /columns/:id/cards API call on confirm, new card appended to column state immediately, empty title validation.

**Out of Scope**: Card description input in this flow (handled in sibling task card detail view). Card editing, deletion, or movement (sibling tasks). Column CRUD UI (separate subtask). Card detail modal (sibling task).

**Implementation**: 1. Add an "+ Add card" button at the bottom of each column's card list. 2. On click, replace the button with an inline form containing a textarea/input for the title and Save/Cancel buttons. 3. Auto-focus the input when the form opens. 4. On Save (or Enter key): validate that title is non-empty; if valid call POST /columns/:id/cards; on success append the new card to the column's card list in state and reset the form back to the button. 5. On Cancel (or Escape key): dismiss the form and restore the "+ Add card" button. 6. If the API call fails, show an error message and keep the form open so the user doesn't lose their input. 7. While the API call is in-flight, disable the Save button to prevent duplicate submissions.

**Constraints**: Title field must be auto-focused when the add-card form opens, Empty title submission must be blocked client-side with an inline validation message, Save button must be disabled while the API request is in-flight, Form must be dismissible via Escape key

## Acceptance Criteria

- [ ] Each column shows an '+ Add card' button at the bottom of its card list
- [ ] Clicking '+ Add card' opens an inline form with a focused title input
- [ ] Submitting a valid title via Save button or Enter key creates the card and appends it to the column without a page reload
- [ ] Pressing Escape dismisses the form and restores the '+ Add card' button
- [ ] Submitting an empty title is blocked and shows an inline validation message
- [ ] While the API call is in-flight the Save button is disabled to prevent duplicate submissions
- [ ] If the API call fails the form remains open with the entered title and an error message is shown

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

