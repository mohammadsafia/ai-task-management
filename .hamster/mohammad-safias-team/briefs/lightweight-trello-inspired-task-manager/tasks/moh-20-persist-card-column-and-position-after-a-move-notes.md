---
id: "0c9f5ea4-c41c-4027-a0af-a802f7c1099b"
entity_type: "task"
entity_id: "b56e01ea-c24d-4340-bb9b-5a2d30674858"
title: "Persist card column and position after a move - Notes"
status: "todo"
priority: "high"
display_id: "MOH-20"
parent_task_id: "e5eb451e-55e6-4649-b114-fd44b737a80c"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:22.902783+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement the server-side API endpoint and data logic that persists a card's new column and position after it is moved.

## Implementation Approach

1. Design move request payload: `{ targetColumnId, position }` (integer index or fractional)
2. Add `PATCH /cards/:id/move` (or equivalent) endpoint to the API router
3. Validate requesting user is a member of the board that owns the card
4. In a database transaction: update `column_id` and `position` on the moved card, renormalise positions in the source column (close gap), renormalise positions in the destination column (open slot)
5. Return the updated card with its new `column_id` and `position`
6. Confirm card list queries return cards ordered by `position` within each column

## Acceptance Criteria

- A PATCH endpoint exists that accepts a target column ID and position for a card
- The moved card's column_id and position are updated in the database atomically
- Positions of all remaining cards in the source column are renormalised after the move
- Positions of cards in the destination column are renormalised to accommodate the inserted card
- Cards are returned in position order when the board/column is fetched
- Requests from non-members return a 403 Forbidden response
- Concurrent last-write-wins behaviour is documented or handled predictably

## Technical Constraints

- Database update must be atomic (transaction) to prevent position desync
- Only board members may move cards — return 403 for unauthorised callers
- Card list queries must honour position ordering
- Position strategy must handle concurrent moves gracefully for MVP (last-write-wins is acceptable)## Details

**Scope**: PATCH/PUT API endpoint for card move (column + position), position normalisation for source and destination columns, authorisation check, database update logic

**Out of Scope**: Frontend drag-and-drop interaction (separate subtask), card detail fields (separate subtask), column reordering (sibling parent task)

**Implementation**: 1. Design the move request payload: { targetColumnId, position } (integer index or fractional). 2. Add a PATCH /cards/:id/move (or PATCH /cards/:id) endpoint to the API router. 3. Validate that the requesting user is a member of the board the card belongs to. 4. In a database transaction: update the card's column_id and position, re-index positions in the source column (fill gap), re-index positions in the destination column (open slot). 5. Return the updated card object with its new column_id and position. 6. Ensure card list queries return cards ordered by position within their column.

**Constraints**: Database update must be atomic (transaction) to prevent position desync, Only board members may move cards — return 403 for unauthorised callers, Card list queries must honour position ordering, Position strategy must handle concurrent moves gracefully for MVP (last-write-wins is acceptable)

## Acceptance Criteria

- [ ] A PATCH endpoint exists that accepts a target column ID and position for a card
- [ ] The moved card's column_id and position are updated in the database atomically
- [ ] Positions of all remaining cards in the source column are renormalised after the move
- [ ] Positions of cards in the destination column are renormalised to accommodate the inserted card
- [ ] Cards are returned in position order when the board/column is fetched
- [ ] Requests from non-members return a 403 Forbidden response
- [ ] Concurrent last-write-wins behaviour is documented or handled predictably

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 5 |

