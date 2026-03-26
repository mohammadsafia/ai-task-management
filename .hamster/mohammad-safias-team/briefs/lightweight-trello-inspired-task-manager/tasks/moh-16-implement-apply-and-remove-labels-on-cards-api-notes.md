---
id: "fb849a95-fab8-48f0-9605-2a10604f1e35"
entity_type: "task"
entity_id: "09ba8eec-c15a-431b-8c0f-4d5a87142214"
title: "Implement apply and remove labels on cards API - Notes"
status: "todo"
priority: "high"
display_id: "MOH-16"
parent_task_id: "e5b8027c-e68f-4537-bebd-4e24b8ba2864"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:12.52171+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement API endpoints to apply and remove labels on cards, and include label data in card responses.

## Implementation Approach

1. Implement `POST /cards/:cardId/labels` — looks up the card, validates the labelId belongs to the same board, inserts into `card_labels` (upsert to ensure idempotency), returns the applied label.
2. Implement `DELETE /cards/:cardId/labels/:labelId` — removes the row from `card_labels`, returns 204.
3. Extend the card detail query (used by `GET /cards/:cardId` and board data queries) to eagerly load associated labels (id, name, color).
4. Add cross-board validation: reject label application if `label.boardId !== card.column.boardId`.
5. Apply auth middleware and board-membership guard.

## Acceptance Criteria

- POST /cards/:cardId/labels with a valid labelId applies the label to the card and returns 201 (or 200 if already applied).
- DELETE /cards/:cardId/labels/:labelId removes the label from the card and returns 204.
- Attempting to apply a label from a different board returns 422 Unprocessable Entity.
- Card detail responses include a `labels` array containing id, name, and color for each applied label.
- All endpoints enforce authentication and board membership authorization.

## Technical Constraints

- Label must belong to the same board as the card; reject with 422 if not.
- Applying a duplicate label-card association must be idempotent (no error, no duplicate row).
- Card detail response must include a `labels` array with each label's id, name, and color.## Details

**Scope**: API endpoints to apply and remove labels on a card, and returning label data as part of the card payload.

**Out of Scope**: Label CRUD (previous subtask), UI for label selection on cards (separate subtask), filtering (separate subtask).

**Constraints**: Label must belong to the same board as the card; reject with 422 if not., Applying a duplicate label-card association must be idempotent (no error, no duplicate row)., Card detail response must include a `labels` array with each label's id, name, and color.

## Acceptance Criteria

- [ ] POST /cards/:cardId/labels with a valid labelId applies the label to the card and returns 201 (or 200 if already applied).
- [ ] DELETE /cards/:cardId/labels/:labelId removes the label from the card and returns 204.
- [ ] Attempting to apply a label from a different board returns 422 Unprocessable Entity.
- [ ] Card detail responses include a `labels` array containing id, name, and color for each applied label.
- [ ] All endpoints enforce authentication and board membership authorization.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 3 |

