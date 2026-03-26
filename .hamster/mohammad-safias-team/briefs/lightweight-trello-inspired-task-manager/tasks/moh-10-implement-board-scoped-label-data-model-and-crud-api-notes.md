---
id: "9428f074-15b8-4052-974f-c643d35f1747"
entity_type: "task"
entity_id: "a9079042-a773-49ae-9e52-e455daea366c"
title: "Implement board-scoped label data model and CRUD API - Notes"
status: "todo"
priority: "high"
display_id: "MOH-10"
parent_task_id: "e5b8027c-e68f-4537-bebd-4e24b8ba2864"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:43:56.400128+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement the database schema and REST API endpoints for creating, reading, updating, and deleting color-coded labels scoped to a board.

## Implementation Approach

1. Create a `labels` table/model with fields: `id`, `boardId` (FK → boards), `name`, `color`, `createdAt`, `updatedAt`.
2. Create a `card_labels` join table/model with fields: `cardId` (FK → cards), `labelId` (FK → labels).
3. Write and run database migrations for both tables.
4. Implement route handlers:

- `POST /boards/:boardId/labels` — create label (auth + board membership required)
- `GET /boards/:boardId/labels` — list all labels for a board
- `PATCH /boards/:boardId/labels/:labelId` — update name/color
- `DELETE /boards/:boardId/labels/:labelId` — delete label and cascade remove from cards

1. Add input validation for `name` (non-empty string) and `color` (hex or allowed enum).
2. Add auth middleware and board-membership guard to all endpoints.

## Acceptance Criteria

- A label entity exists in the database with fields: id, boardId, name, color, createdAt, updatedAt.
- POST /boards/:boardId/labels creates a label and returns 201 with the created label; requires board membership.
- GET /boards/:boardId/labels returns all labels for the board as an array.
- PATCH /boards/:boardId/labels/:labelId updates name and/or color; returns 200 with updated label.
- DELETE /boards/:boardId/labels/:labelId removes the label and cascades removal from all card associations; returns 204.
- All endpoints return 401 for unauthenticated requests and 403 for non-board-members.

## Technical Constraints

- Labels are scoped per board — a label created on board A is not visible on board B.
- Deleting a label must not orphan card-label join records; cascade delete or explicit cleanup required.
- Color value should be validated (e.g. hex pattern or an enumerated set of allowed colors).## Details

**Scope**: Label database schema, migrations, and CRUD REST API endpoints scoped to a board.

**Out of Scope**: Applying labels to cards (separate subtask), label UI components (separate subtask), filtering logic (separate subtask).

**Constraints**: Labels are scoped per board — a label created on board A is not visible on board B., Deleting a label must not orphan card-label join records; cascade delete or explicit cleanup required., Color value should be validated (e.g. hex pattern or an enumerated set of allowed colors).

## Acceptance Criteria

- [ ] A label entity exists in the database with fields: id, boardId, name, color, createdAt, updatedAt.
- [ ] POST /boards/:boardId/labels creates a label and returns 201 with the created label; requires board membership.
- [ ] GET /boards/:boardId/labels returns all labels for the board as an array.
- [ ] PATCH /boards/:boardId/labels/:labelId updates name and/or color; returns 200 with updated label.
- [ ] DELETE /boards/:boardId/labels/:labelId removes the label and cascades removal from all card associations; returns 204.
- [ ] All endpoints return 401 for unauthenticated requests and 403 for non-board-members.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

