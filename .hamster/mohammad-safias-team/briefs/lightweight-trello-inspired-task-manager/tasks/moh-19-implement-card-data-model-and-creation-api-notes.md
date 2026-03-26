---
id: "a58c31b1-2704-41b5-8905-203528eb765a"
entity_type: "task"
entity_id: "8236e753-8669-4130-b2c4-a698fde4ba08"
title: "Implement card data model and creation API - Notes"
status: "todo"
priority: "high"
display_id: "MOH-19"
parent_task_id: "82118b63-4314-4f92-9a91-a8b0b80b350f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:22.725344+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement the database schema and REST API for creating and retrieving task cards within a column.

## Implementation Approach

1. Add `cards` table migration: `id`, `column_id` (FK), `board_id` (FK, denormalized), `title` (NOT NULL), `description` (text, nullable), `position` (integer), `created_at`, `updated_at`
2. Index on `(column_id, position)` for ordered queries
3. `POST /columns/:id/cards` — validate title, append at max position + 1
4. `GET /columns/:id/cards` — return ordered card list
5. `GET /cards/:id` — return single card
6. Apply auth + board membership middleware

## Acceptance Criteria

- Card can be created with a required title; omitting title returns 422
- Newly created card appears in GET with correct title, description, and position
- GET /columns/:id/cards returns cards sorted by position ascending
- GET /cards/:id returns correct card data
- Unauthorized column access returns appropriate error
- Description field accepts null/empty

## Technical Constraints

- Title is NOT NULL at the database level
- board_id denormalized on card for query efficiency
- Auth middleware required on all card routes## Details

**Scope**: Card DB schema (title, description, position, column_id, board_id, timestamps), migration, and REST endpoints: POST /columns/:id/cards (create), GET /columns/:id/cards (list ordered by position), GET /cards/:id (single card). Auth middleware on all routes.

**Out of Scope**: Card movement between columns (sibling task: Cards can be moved). Rich detail fields: due date, priority, assignees, labels (sibling tasks). Card update/delete (can be added in sibling tasks when needed). Column CRUD (separate subtask).

**Implementation**: 1. Add a `cards` table migration: id, column_id (FK), board_id (FK, denormalized for query performance), title (not null), description (text, nullable), position (integer), created_at, updated_at. 2. Add index on (column_id, position). 3. Implement POST /columns/:id/cards — validate title is present, append at max position + 1. 4. Implement GET /columns/:id/cards — return cards ordered by position. 5. Implement GET /cards/:id — return single card. 6. Apply auth middleware and verify board membership before any card operation.

**Constraints**: Title field is required; API must return a 422 with validation error if omitted, Description is optional and can be null or empty string, board_id can be denormalized on the card for efficient board-level queries, All endpoints require authenticated board membership

## Acceptance Criteria

- [ ] A card can be created in a column with a title; title is required and missing it returns a 422 error
- [ ] Newly created card appears in GET /columns/:id/cards with correct title, description (if provided), and position
- [ ] GET /columns/:id/cards returns all cards in that column sorted by position ascending
- [ ] GET /cards/:id returns the correct card data by ID
- [ ] Creating a card in a non-existent or unauthorized column returns the appropriate error
- [ ] Description field accepts null/empty and does not require a value

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

