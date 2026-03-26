---
id: "2ea3d9ca-9bd5-42d9-b7e8-b1cea33f2886"
entity_type: "task"
entity_id: "e5eb451e-55e6-4649-b114-fd44b737a80c"
title: "Cards can be moved and have rich details - Notes"
status: "todo"
priority: "high"
display_id: "MOH-5"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:41:41.00808+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Cards can be moved and have rich details so team members can track work status, ownership, and deadlines interactively.

This phase completes the MVP. Drag-and-drop brings the Kanban metaphor to life, while the card detail view turns simple sticky notes into trackable work items with rich descriptions, due dates, priorities, and team ownership.

## Experience

Users drag cards fluidly between columns to reflect work status — the move feels instant via optimistic UI and is persisted to the server. Clicking a card opens a detail modal where users can write a rich description, set a due date, choose a priority level, and assign one or more board members. Assigned members' avatars appear on the card face in the board view. A keyboard-accessible quick-move menu ensures the feature works without a mouse or touch input.

## Interaction

1. **Drag card** — Grab a card, drag it to another column → snaps into place → position persisted
2. **Quick-move menu** — Keyboard/accessibility fallback to move a card between columns
3. **Open detail** — Click card → modal opens with description editor, due date picker, priority selector, assignee picker
4. **Edit description** — Rich text editor in modal → auto-saved
5. **Set due date** — Date picker in modal → due date badge appears on card
6. **Set priority** — Dropdown (None/Low/Medium/High/Urgent) → priority badge on card face
7. **Assign members** — Select board members → their avatars appear on card face; assigned user gets notified## Details

**User Capability**: Users can drag a card from one column to another (with a keyboard/accessibility fallback), open a card detail modal to edit a rich-text description, set a due date, set a priority level, and assign one or more board members. Assigned members see the card appear with their avatar on it and receive a notification.

**Business Value**: This phase completes the MVP. Drag-and-drop is the primary interaction that makes the Kanban metaphor real. Card detail and assignment transform a simple sticky-note into a trackable work item with ownership and deadlines.

**Functional Requirements**:
- PATCH /cards/:id — update column_id and position (card move); update description, due_date, priority, assignees
- POST /cards/:id/assignees — assign a board member to a card
- DELETE /cards/:id/assignees/:userId — remove an assignee
- Card move must persist new column_id and position atomically
- Drag-and-drop: powered by dnd-kit (per PRD risk mitigation); touch/mobile support
- Quick-move menu: keyboard/accessibility fallback for moving cards between columns
- Card detail modal: rich text editor for description, date picker for due date, priority dropdown (None/Low/Medium/High/Urgent), member selector for assignees
- Assigned member avatars rendered on the card face in the board view
- Optimistic UI for card moves; server reconciliation on conflict (last-write-wins for MVP)

**Data Model & Structure**:
- `cards` table additions: description (rich text/HTML), due_date (timestamp nullable), priority (enum: none|low|medium|high|urgent), column_id (FK, updated on move), position (float)
- `card_assignees` table: card_id (FK), user_id (FK), assigned_at — PK (card_id, user_id)

**Technical Approach**:
- dnd-kit for drag-and-drop (well-maintained, touch support, accessibility built-in per PRD)
- Optimistic UI: update local state on drop, PATCH server in background, rollback on error
- Card position: fractional indexing to minimize re-sequencing on move
- Rich text description: lightweight editor (e.g. Tiptap or plain markdown with preview)
- Card detail: modal overlay with auto-save or explicit save button

**User Workflows**:
1. User drags a card across columns → card snaps to new position → server persists the move
2. User presses keyboard shortcut or uses quick-move menu to move card (accessibility fallback)
3. User clicks a card → detail modal opens → edits description in rich text editor → saved
4. User sets due date via date picker → saved to card
5. User sets priority from dropdown → priority badge appears on card face
6. User opens assignee selector → picks one or more board members → avatars appear on card face
7. Assigned user receives an in-app notification

**API/Interface Specifications**:
- PATCH /cards/:id (move: { column_id, position }; details: { description, due_date, priority })
- POST /cards/:id/assignees { user_id }, DELETE /cards/:id/assignees/:userId
- All endpoints require board membership

**Scope - INCLUDED**: Drag-and-drop card movement between columns, card position persistence, quick-move accessibility fallback, card detail modal (description, due date, priority), task assignment (assign/unassign board members), assignee avatars on card face, in-app notification for assignment.
**Scope - EXCLUDED**: File attachments on cards (deferred to post-launch per PRD), labels (see "Labels and filtering can be applied to cards"), activity log per card (Phase 6), real-time WebSocket sync (Phase 6).

**Success Criteria**:
- Cards can be dragged between columns on desktop and touch devices
- Card position is persisted server-side after a move
- Quick-move menu works as a keyboard alternative
- Card detail modal shows and saves description, due date, priority
- Board members can be assigned/unassigned on a card
- Assignee avatars render on the card in board view
- Optimistic UI shows card in new position immediately; rolls back on server error

**Constraints & Considerations**:
- Use dnd-kit as specified in PRD risk register — do not substitute a different DnD library
- Optimistic UI + last-write-wins reconciliation for concurrent moves (MVP acceptable)
- Touch drag support is a hard requirement (mobile users)
- Card detail changes should auto-save or have a clear save indicator to avoid data loss

## Context

| Field | Value |
|-------|-------|
| dependencyRationale | Columns and cards can be created on a board, Board members can be invited and managed |
| testStrategy | A tester can drag a card to a different column on desktop and on a touch device and see the move persist on reload, use the quick-move menu as a keyboard alternative, open a card detail and save changes to description/due date/priority, assign a board member and see their avatar on the card, unassign them, and verify the assigned user receives a notification. |

