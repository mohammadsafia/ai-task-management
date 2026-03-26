---
id: "06e19144-3393-41ba-9be3-1174c8046ada"
entity_type: "task"
entity_id: "3629caa3-4250-4a63-985f-a7b7fc028686"
title: "Implement activity log recording and API for cards and boards - Notes"
status: "todo"
priority: "high"
display_id: "MOH-11"
parent_task_id: "54f45bc8-da60-42ab-9f5b-d637d23bc9d5"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:43:58.05802+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the backend activity log data model, recording service, REST API, and frontend feed UI that tracks every meaningful mutation to cards and boards.

## Implementation Approach

1. Define `activity_log` schema: `id`, `entity_type` (card | board), `entity_id`, `actor_id`, `action` (enum: moved, edited, assigned, unassigned, commented, etc.), `metadata` (JSON diff/context), `created_at`.
2. Implement a reusable `createActivityEntry(actorId, entityType, entityId, action, metadata)` service function.
3. Hook `createActivityEntry` calls into existing card mutation handlers: move, edit fields, assign/unassign, due date update.
4. Expose `GET /cards/:id/activity` — paginated, newest-first.
5. Expose `GET /boards/:id/activity` — paginated, aggregates all card activity on the board.
6. Build frontend card detail activity feed (avatar + description + relative timestamp).
7. Build board-level activity panel displaying recent cross-card activity.

## Acceptance Criteria

- Every card mutation produces a persisted, immutable activity entry.
- `GET /cards/:id/activity` returns paginated entries for that card.
- `GET /boards/:id/activity` returns paginated entries across all board cards.
- Card detail modal renders the activity feed with actor, description, and timestamp.
- A board-level activity panel surfaces recent activity.
- Log entries cannot be edited or deleted via the API.

## Technical Constraints

- Log writes must occur within the same DB transaction as the triggering mutation.
- Both endpoints must support pagination — no unbounded queries.
- Metadata must carry enough context to render human-readable descriptions.

## Files to Create

- `activity-log` schema migration - database table definition
- `activityLog.service` - createActivityEntry and query functions
- `activityLog.routes` - GET /cards/:id/activity and GET /boards/:id/activity endpoints
- `ActivityFeed` UI component - renders feed items in card detail modal
- `BoardActivity` UI component - renders board-level activity panel## Details

**Scope**: Activity log data model, log-entry creation service, REST endpoints for card-level and board-level activity feeds (paginated), integration hooks into card mutation handlers, and frontend activity feed UI within the card detail modal and a board activity panel.

**Out of Scope**: Notification dispatch (covered in the notifications subtask), comment system data model (cards/comments are owned by sibling tasks), WebSocket broadcasting of activity events (covered in the real-time subtask).

**Constraints**: Activity entries must be written within the same transaction as the mutation they describe to ensure consistency., Pagination is required on both endpoints — do not return unbounded result sets., Action metadata should store enough context to render a human-readable sentence (e.g. 'Alex moved card from Backlog to In Progress').

## Acceptance Criteria

- [ ] Every card mutation (move between columns, title/description edit, due date change, priority change, assignee add/remove) produces a persisted activity log entry with actor, action type, timestamp, and a human-readable description.
- [ ] GET /cards/:id/activity returns a paginated list of activity entries for that card, ordered newest-first.
- [ ] GET /boards/:id/activity returns a paginated list of activity entries across all cards on the board, ordered newest-first.
- [ ] The card detail modal displays the card's activity feed, showing actor avatar, action description, and relative timestamp.
- [ ] A board-level activity panel (or tab) surfaces recent cross-card activity for the board.
- [ ] Activity entries are immutable — they cannot be edited or deleted via the API.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 6 |

