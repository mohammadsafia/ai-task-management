---
id: "f90d4fdf-92f0-4417-86db-09bb3374740b"
entity_type: "task"
entity_id: "9fb11320-6184-4847-9076-210867466ce2"
title: "Build the card detail modal with rich description, due date, and priority - Notes"
status: "todo"
priority: "high"
display_id: "MOH-29"
parent_task_id: "e5eb451e-55e6-4649-b114-fd44b737a80c"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:50.338589+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the card detail modal UI with a rich-text description editor, due date picker, and priority selector — with all changes auto-saved to the backend.

## Implementation Approach

1. Create a `CardDetailModal` component (or slide-over panel) triggered by clicking a card
2. Integrate a lightweight rich-text editor (e.g. TipTap or Quill) for the description field
3. Add a date picker component for due date selection and clearing
4. Add a priority dropdown or segmented control (None / Low / Medium / High)
5. Implement auto-save (debounced) or on-blur save per field, calling `PATCH /cards/:id`
6. Make the card title editable inline at the top of the modal
7. Extend the backend card PATCH endpoint to accept `description` (rich text as JSON/HTML), `due_date` (ISO date), and `priority` (enum)
8. Ensure the modal traps focus, closes on Escape, and uses `role="dialog"` with an accessible label

## Acceptance Criteria

- Clicking a card on the board opens the card detail modal
- The modal displays the card title (editable inline), rich-text description, due date, and priority
- Rich-text description supports bold, italic, bullet lists, and inline code formatting
- Changes to description, due date, and priority are persisted automatically without a separate Save button
- The due date picker allows selecting and clearing a date in a user-friendly format
- The priority selector shows at least four levels (None, Low, Medium, High) and reflects the saved value on re-open
- The modal is dismissible via Escape key and a close button
- Focus is trapped within the modal while open and returns to the triggering card on close
- PATCH /cards/:id backend endpoint accepts and persists description, due_date, and priority fields

## Technical Constraints

- Rich text must support at minimum: bold, italic, bullet lists, inline code
- Changes must persist without requiring an explicit Save button
- Modal must have focus trap and Escape-to-close keyboard behaviour
- ARIA role="dialog" with accessible label is required
- Backend must validate priority as an enum and due_date as a valid date## Details

**Scope**: Card detail modal/panel UI, rich-text description editor, due date picker, priority selector, inline title editing within modal, auto-save persistence, backend PATCH endpoint for description/due_date/priority fields

**Out of Scope**: Assignee field and assignment UI (separate subtask), labels (sibling parent task: Labels and filtering), file attachments (post-MVP per brief), activity log display in modal (sibling parent task: Activity and notifications), card creation (sibling parent task: Columns and cards)

**Implementation**: 1. Create a CardDetailModal component (or slide-over) triggered by clicking a card on the board. 2. Integrate a lightweight rich-text editor (e.g. TipTap, Quill Lite, or ProseMirror) for the description field. 3. Add a date picker component for due date selection. 4. Add a priority dropdown or segmented control (None, Low, Medium, High). 5. Implement auto-save (debounced) or on-blur save for each field, calling PATCH /cards/:id with the changed fields. 6. Make the card title editable inline at the top of the modal. 7. On the backend, extend the card PATCH endpoint to accept description (rich text, stored as JSON or HTML), due_date (ISO date), and priority (enum) fields. 8. Ensure the modal traps focus, is dismissible via Escape key, and has appropriate ARIA roles (dialog, aria-label).

**Constraints**: Rich text must support at minimum: bold, italic, bullet lists, inline code, Changes must persist without requiring an explicit Save button, Modal must have focus trap and Escape-to-close keyboard behaviour, ARIA role='dialog' with accessible label is required, Backend must validate priority as an enum and due_date as a valid date

## Acceptance Criteria

- [ ] Clicking a card on the board opens the card detail modal
- [ ] The modal displays the card title (editable inline), rich-text description, due date, and priority
- [ ] Rich-text description supports bold, italic, bullet lists, and inline code formatting
- [ ] Changes to description, due date, and priority are persisted automatically (auto-save or on-blur) without a separate Save button
- [ ] The due date picker allows selecting and clearing a date, displayed in a user-friendly format
- [ ] The priority selector shows at least four levels (None, Low, Medium, High) and reflects the saved value on re-open
- [ ] The modal is dismissible via Escape key and a close button
- [ ] Focus is trapped within the modal while open and returns to the triggering card on close
- [ ] PATCH /cards/:id backend endpoint accepts and persists description, due_date, and priority fields

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 6 |

