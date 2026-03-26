---
id: "de144d86-0ce3-40fa-9d09-a227312533f3"
entity_type: "task"
entity_id: "82118b63-4314-4f92-9a91-a8b0b80b350f"
title: "Columns and cards can be created on a board - Notes"
status: "todo"
priority: "high"
display_id: "MOH-4"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:41:05.678657+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Columns and cards can be created on a board so teams have a visual workflow structure populated with their work items.

This is the first milestone where the product becomes genuinely usable. Once columns and cards exist, a user can log in, create a board, build out their workflow stages, and start tracking work — the core Trello-inspired canvas experience.

## Experience

Opening a board reveals columns arranged side by side — three default ones (To Do, In Progress, Done) are created automatically. Users add new columns with a name, rename them inline, reorder them with drag or arrow controls, and delete empty ones. Within each column, clicking "+ Add card" lets users type a title and press Enter to instantly create a card. Cards stack vertically in each column. Empty columns show a friendly nudge: "No tasks yet — create one."

## Interaction

1. **View board canvas** — Columns side by side, cards stacked within each column, default columns pre-created
2. **Add column** — Click "+ Add column" → type name → column appears at the end of the board
3. **Rename column** — Double-click column name or use edit icon → edit inline → confirm
4. **Reorder columns** — Drag (Phase 4) or use arrow buttons → persisted server-side
5. **Delete column** — Remove button → confirmation if cards present → column removed
6. **Add card** — Click "+ Add card" in any column → type title → press Enter → card appears at bottom
7. **Edit card title/description** — Click card → edit inline or in expanded view → saved## Details

**User Capability**: Board members can create columns (workflow stages like Backlog, In Progress, Done), rename and reorder them, delete empty columns, and create task cards within any column with a title (required) and optional description. The board canvas renders columns side by side with cards stacked vertically in each column.

**Business Value**: This is the first fully usable product state — after Phases 1–3, a user can log in, create a board, add columns, and see cards. It's the MVP milestone at which the product becomes demonstrably useful.

**Functional Requirements**:
- POST /boards/:id/columns — create a column with a name and auto-assigned position
- GET /boards/:id/columns — list columns in position order with their cards
- PATCH /columns/:id — rename a column, update its position
- DELETE /columns/:id — delete a column (must be empty, or cascade-delete cards with confirmation)
- POST /columns/:id/cards — create a card with title (required), description (optional)
- GET /cards/:id — fetch a single card's basic data
- PATCH /cards/:id — update title or description
- DELETE /cards/:id — delete a card
- Board canvas UI: columns rendered horizontally, cards stacked vertically within each column
- Default columns created automatically on new board creation (e.g., "To Do", "In Progress", "Done")
- Empty state per column: "No tasks yet — create one"
- "+ Add card" button inline at the bottom of each column (single click, keystroke to confirm)

**Data Model & Structure**:
- `columns` table: id (UUID PK), board_id (FK), name (not null), position (integer, not null), created_at, updated_at
- `cards` table: id (UUID PK), column_id (FK), board_id (FK), title (not null), description (text), position (integer), created_at, updated_at
- Position field uses float/fractional indexing or integer with re-sequencing on reorder

**Technical Approach**:
- Column reorder: PATCH /columns/:id with new position; server re-sequences positions within the board
- Card position within column tracked via `position` field; cards sorted by position on read
- Default columns seeded as part of board creation (POST /boards)
- Board canvas: frontend fetches GET /boards/:id/columns (includes nested cards) on load

**User Workflows**:
1. User opens a new board → sees 3 default columns (To Do, In Progress, Done)
2. User clicks "+ Add column" → types name → column appears at the end
3. User renames a column → double-click or edit icon → updates inline
4. User reorders columns → drag (Phase 4 DnD) or arrow buttons → positions persisted
5. User clicks "+ Add card" in a column → types title → presses Enter → card created at bottom of column
6. User optionally opens card → edits description → saves

**API/Interface Specifications**:
- POST/GET /boards/:id/columns, PATCH/DELETE /columns/:id
- POST /columns/:id/cards, GET/PATCH/DELETE /cards/:id
- All endpoints require board membership

**Scope - INCLUDED**: Column CRUD, column reordering, default column creation on board init, card creation (title + description), card CRUD, board canvas UI rendering columns and cards, per-column empty states.
**Scope - EXCLUDED**: Drag-and-drop card movement between columns (see "Cards can be moved and detailed"), card detail modal with due date/priority/assignees (see "Cards can be moved and detailed"), labels (Phase 5).

**Success Criteria**:
- User can create, rename, reorder, and delete columns on a board
- New boards automatically have 3 default columns
- User can create a card in any column with just a title
- Board canvas renders all columns and their cards correctly
- Empty state shown in columns with no cards
- Card and column data persists across page reloads

**Constraints & Considerations**:
- Deleting a column with cards: warn user; either block deletion or offer cascade-delete with confirmation
- Column reorder must persist position server-side; frontend-only reorder is not acceptable
- Card creation is intentionally minimal friction: single click, single keystroke — no modal required at this stage
- Position field strategy must handle concurrent reorders without collisions (fractional indexing recommended)

## Context

| Field | Value |
|-------|-------|
| dependencyRationale | Boards can be created and managed |
| testStrategy | A tester can open a new board and see three default columns, add and rename columns, reorder them and confirm the order persists on reload, create a card with just a title, edit it, delete it, attempt to delete a column with cards and see a warning, and view the correct empty state in an empty column. |

