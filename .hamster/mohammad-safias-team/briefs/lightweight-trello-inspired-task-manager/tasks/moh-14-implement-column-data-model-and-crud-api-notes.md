---
id: "70ed6db2-4e43-44d4-af25-e137cfd40b53"
entity_type: "task"
entity_id: "61c65e63-dc87-4b4e-8f66-39963cd3a84a"
title: "Implement column data model and CRUD API - Notes"
status: "todo"
priority: "high"
display_id: "MOH-14"
parent_task_id: "82118b63-4314-4f92-9a91-a8b0b80b350f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:05.158125+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement the database schema and REST API for creating, retrieving, renaming, reordering, and deleting board columns.

## Implementation Approach

1. Add a `columns` table migration: `id`, `board_id` (FK), `name`, `position` (integer), `created_at`, `updated_at`
2. Add index on `(board_id, position)` for ordered queries
3. `POST /boards/:id/columns` — append column at max position + 1
4. `GET /boards/:id/columns` — return sorted list by position
5. `PATCH /columns/:id` — rename only
6. `PATCH /boards/:id/columns/reorder` — accept ordered array of column IDs, write new positions in a transaction
7. `DELETE /columns/:id` — remove column
8. Seed default columns ("To Do", "In Progress", "Done") on board creation
9. Apply auth + board membership middleware to all routes

## Acceptance Criteria

- A column can be created with a required name and receives an auto-assigned position
- GET returns all columns for a board sorted by position ascending
- Column name can be updated without affecting other columns
- Reorder endpoint persists new positions atomically
- Deleting a column removes it from subsequent GET responses
- New boards are seeded with default columns automatically
- All endpoints return 401/403 for unauthenticated or non-member requests

## Technical Constraints

- Reorder must execute in a single transaction
- Position values must stay unique per board after any mutation
- Auth middleware required on all column routes## Details

**Scope**: Column DB schema (name, position, board_id, timestamps), migration, and REST endpoints: POST /boards/:id/columns, GET /boards/:id/columns, PATCH /columns/:id (rename), PATCH /boards/:id/columns/reorder (bulk position update), DELETE /columns/:id. Default column seeding on board creation.

**Out of Scope**: Card data model (separate subtask). Drag-and-drop card movement between columns (sibling task). Board creation logic (sibling task).

**Implementation**: 1. Add a `columns` table migration with fields: id, board_id (FK), name, position (integer), created_at, updated_at. 2. Add a unique constraint or index on (board_id, position). 3. Implement POST /boards/:id/columns — appends column at the end (max position + 1). 4. Implement GET /boards/:id/columns — returns ordered list. 5. Implement PATCH /columns/:id — name-only update. 6. Implement PATCH /boards/:id/columns/reorder — accepts an ordered array of column IDs and writes new position values in a transaction. 7. Implement DELETE /columns/:id. 8. Hook into board creation to seed default columns. 9. Apply auth middleware to all routes.

**Constraints**: Reorder operation must be atomic (single transaction) to avoid inconsistent position states, Position values must remain unique per board after any reorder or delete operation, All mutation endpoints require a valid authenticated session and board membership

## Acceptance Criteria

- [ ] A column can be created under a board with a required name and receives an auto-assigned position value
- [ ] GET /boards/:id/columns returns all columns for that board sorted by position ascending
- [ ] A column name can be updated via PATCH without affecting other columns
- [ ] Columns can be reordered by submitting a new ordered list of column IDs; positions are persisted correctly
- [ ] Deleting a column succeeds and the column no longer appears in subsequent GET requests
- [ ] New boards are automatically seeded with default columns (e.g. 'To Do', 'In Progress', 'Done') at creation time
- [ ] All endpoints enforce board membership — unauthenticated or non-member requests receive a 401/403 response

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 5 |

