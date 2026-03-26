---
id: "929f7513-6405-49d8-9360-ec2e96668ae5"
entity_type: "task"
entity_id: "bb7dd46f-8fca-4fa3-8c05-7d4d4b7c2fd0"
title: "Implement board membership data model and role system - Notes"
status: "todo"
priority: "high"
display_id: "MOH-9"
parent_task_id: "5eed4fee-2d6a-4cdf-9fd0-c21cec22f651"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:43:55.549905+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Define the database schema and model layer for board membership, including the role hierarchy (Owner, Admin, Member).

## Implementation Approach

1. Write a database migration to create a `board_members` table with `userId`, `boardId`, `role`, `joinedAt`, and relevant foreign keys and indexes.
2. Define a role enum with exactly three values: `owner`, `admin`, `member`.
3. Add a unique constraint on `(boardId, userId)` to prevent duplicate membership records.
4. Implement model-level query functions: list members by board, get a single membership, check role for a user on a board.
5. Document the one-owner-per-board invariant and enforce it at the model layer.

## Acceptance Criteria

- A board_members table (or equivalent) exists with fields for userId, boardId, role, and joinedAt, all properly constrained and indexed.
- The role field accepts exactly three values: Owner, Admin, and Member, enforced at the database/model level.
- Model-level functions exist to: list all members of a board, look up a single membership record by boardId + userId, and verify a user's role on a board.
- A board cannot have more than one Owner at the model level — this constraint is documented and enforced.
- Database migrations run cleanly in a fresh environment without errors.

## Technical Constraints

- Foreign keys must reference the users and boards tables established by sibling tasks.
- Role values must be consistent across the entire application (use a shared enum/constant).## Details

**Scope**: Database migration for board_members table with userId, boardId, role, and joinedAt fields; role enum definition (Owner, Admin, Member); model-level queries for listing members, checking membership, and checking role; enforcing one Owner per board at the model level.

**Out of Scope**: API endpoint definitions, invitation flow, email sending, UI components, board CRUD (handled by sibling task 'Boards can be created and managed').

**Constraints**: Foreign keys must reference the users and boards tables established by sibling tasks., Role values must be a shared enum/constant reused across the application., Unique constraint on (boardId, userId) to prevent duplicate membership records.

## Acceptance Criteria

- [ ] A board_members table (or equivalent) exists with fields for userId, boardId, role, and joinedAt, all properly constrained and indexed.
- [ ] The role field accepts exactly three values: Owner, Admin, and Member, enforced at the database/model level.
- [ ] Model-level functions exist to: list all members of a board, look up a single membership record by boardId + userId, and verify a user's role on a board.
- [ ] A board cannot have more than one Owner at the model level — this constraint is documented and enforced.
- [ ] Database migrations run cleanly in a fresh environment without errors.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

