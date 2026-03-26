---
id: "1e86480f-530b-4478-9522-0a940776c67c"
entity_type: "task"
entity_id: "f09e42dd-3c52-4b07-8136-0af1777be382"
title: "Implement board data model and API endpoints for CRUD operations - Notes"
status: "todo"
priority: "high"
display_id: "MOH-12"
parent_task_id: "a8f7f683-1e0e-4b13-888d-6a6b568afa32"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:00.420922+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement the Board data model and REST API endpoints for creating, listing, fetching, updating, and archiving boards.

## Implementation Approach

1. Define the Board schema: `id`, `name`, `description`, `background`, `visibility` (enum: private|shared), `ownerId` (FK → users), `archivedAt` (nullable), `createdAt`, `updatedAt`
2. Write and run the database migration
3. Implement `POST /boards` — create a new board, associate authenticated user as owner
4. Implement `GET /boards` — list boards where user is owner or member; default excludes archived; `?archived=true` includes them
5. Implement `GET /boards/:id` — return full board; 403 if requester has no access
6. Implement `PATCH /boards/:id` — partial update (name, description, background, visibility); owner/admin only
7. Implement archive action — set `archivedAt`, exclude from default list
8. Wire all routes through auth middleware

## Acceptance Criteria

- `POST /boards` creates a board and returns 201 with the created resource
- `GET /boards` returns only boards the authenticated user owns or belongs to, defaulting to non-archived
- `GET /boards/:id` returns 403 for unauthorized requesters
- `PATCH /boards/:id` enforces owner/admin role, returns 403 otherwise
- Archiving sets `archivedAt` without deleting data; archived boards excluded from default list
- All endpoints return 401 without a valid token
- Missing board name returns a descriptive 400 error

## Technical Constraints

- All endpoints gated behind JWT/session auth middleware
- Archiving is soft-delete only — no hard deletion
- Visibility constrained to `private` | `shared` enum
- Update/archive requires owner or admin role check## Details

**Scope**: Board database schema/model, migration, and REST API endpoints (create, list, get, update, archive). Input validation, ownership authorization, and soft-delete logic.

**Out of Scope**: Member invite/role assignment (sibling task), column/card creation (sibling tasks), authentication middleware itself (auth sibling task), frontend UI.

**Implementation**: 1. Define the Board schema/model: fields for id, name, description, background, visibility (enum: private|shared), ownerId (FK to users), archivedAt (nullable timestamp), createdAt, updatedAt. 2. Write and run the database migration. 3. Implement the POST /boards handler with input validation (name required, visibility defaults to private). 4. Implement GET /boards with a join/query across owned boards and membership associations, filtered by archived status. 5. Implement GET /boards/:id with membership authorization check. 6. Implement PATCH /boards/:id with role-based authorization (owner or admin only) and partial update support. 7. Implement archive logic (set archivedAt, filter from default list). 8. Wire all routes through the auth middleware from the auth sibling task.

**Constraints**: All endpoints must be gated behind JWT/session authentication middleware from the auth layer., Archiving must be a soft-delete (set archivedAt) — no hard deletion of board data., Visibility must be constrained to an enum (private, shared); reject any other value with 400., Authorization for update/archive must check owner or admin role, not just authentication.

## Acceptance Criteria

- [ ] POST /boards creates a new board with name, optional description, background, and visibility, associating it with the authenticated user as owner; returns the created board with a 201 status.
- [ ] GET /boards returns all boards where the authenticated user is owner or member, excluding archived boards by default (archived=true query param shows archived).
- [ ] GET /boards/:id returns the full board details; responds 403 if the requester is not a member or owner.
- [ ] PATCH /boards/:id updates one or more of name, description, background, or visibility; only the owner or an admin role may do so, returning 403 otherwise.
- [ ] PATCH or DELETE /boards/:id with an archive action sets archived=true (soft-delete), preserving all data; the board no longer appears in the default list response.
- [ ] All endpoints return 401 when called without a valid authentication token.
- [ ] Input validation rejects missing board name with a descriptive 400 error.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 5 |

