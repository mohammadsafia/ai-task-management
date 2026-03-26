---
id: "a171b2ce-829a-40ee-8fc1-f7d5d42b9344"
entity_type: "task"
entity_id: "0b29401c-21fb-482f-b132-649746b071bc"
title: "Implement card member assignment within the detail view - Notes"
status: "todo"
priority: "high"
display_id: "MOH-36"
parent_task_id: "e5eb451e-55e6-4649-b114-fd44b737a80c"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:45:15.038335+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement the card member assignment feature — including the assignee picker in the detail modal, the card-assignees data model, API endpoints, and avatar display on the card tile.

## Implementation Approach

1. Add a `card_assignees` join table (`card_id`, `user_id`, `assigned_at`) to the database schema
2. Implement `POST /cards/:id/assignees` with `{ userId }` to add an assignee
3. Implement `DELETE /cards/:id/assignees/:userId` to remove an assignee
4. Both endpoints verify the target user is a board member before assigning
5. Update card/board fetch responses to include the assignees list (id, name, avatar URL)
6. Add an "Assignees" section to the card detail modal with current assignees shown as avatars
7. Add a member picker — lists all board members with text search to filter; clicking toggles assignment
8. On the board canvas card tile, render up to 3 assigned member avatars with a `+N` overflow indicator

## Acceptance Criteria

- The card detail modal contains an Assignees section listing current assignees with avatars and names
- A member picker within the modal lists all board members and supports text search/filtering
- Clicking a member in the picker adds them as an assignee; clicking again removes them — persisted immediately
- Only current board members can be assigned to a card
- Removing an assignee from a card is immediately reflected in the modal and board view
- Assigned member avatars (up to 3, with +N overflow) are visible on the card tile on the board canvas
- POST /cards/:id/assignees and DELETE /cards/:id/assignees/:userId endpoints exist and enforce board-membership authorisation
- Card detail and board fetch responses include the assignees list

## Technical Constraints

- A user must be a board member to be assignable to any card on that board
- Card assignee data must be included in board/card fetch responses to avoid extra round-trips
- Avatar display on card tile should stack up to 3 avatars with +N overflow for more## Details

**Scope**: Assignee section in card detail modal, member picker with search, add/remove assignee API endpoints, card-assignees data model, assigned member avatars on card tile in board view

**Out of Scope**: Notification triggered on assignment (sibling parent task: Activity and notifications), member management and roles (sibling parent task: Board members can be invited and managed), labels (sibling parent task: Labels and filtering), filtering board by assignee (sibling parent task: Labels and filtering)

**Implementation**: 1. Add a card_assignees join table (card_id, user_id, assigned_at) to the database schema. 2. Implement POST /cards/:id/assignees with { userId } payload to add an assignee. 3. Implement DELETE /cards/:id/assignees/:userId to remove an assignee. 4. Both endpoints must verify the user is a board member before assigning. 5. Update GET /cards/:id (or board fetch) to return the list of assignees (id, display name, avatar URL). 6. In the card detail modal, add an "Assignees" section showing current assignees' avatars and a member picker. 7. The member picker lists all board members; typing filters the list. Clicking a member toggles their assignment. 8. On the board canvas, render up to 3 assigned member avatars (with +N overflow) on the card tile.

**Constraints**: A user must be a board member to be assignable to any card on that board, Card assignee data must be included in board/card fetch responses to avoid extra round-trips, Avatar display on card tile should stack up to 3 avatars with +N overflow for more

## Acceptance Criteria

- [ ] The card detail modal contains an Assignees section listing current assignees with avatars and names
- [ ] A member picker within the modal lists all board members and supports text search/filtering
- [ ] Clicking a member in the picker adds them as an assignee; clicking again removes them — persisted immediately
- [ ] Only current board members can be assigned to a card
- [ ] Removing an assignee from a card is immediately reflected in the modal and board view
- [ ] Assigned member avatars (up to 3, with +N overflow) are visible on the card tile on the board canvas
- [ ] POST /cards/:id/assignees and DELETE /cards/:id/assignees/:userId endpoints exist and enforce board-membership authorisation
- [ ] Card detail and board fetch responses include the assignees list

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 5 |

