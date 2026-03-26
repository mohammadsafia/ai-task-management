---
id: "955a31f7-58dd-47c0-8bb1-76f76954277d"
entity_type: "task"
entity_id: "fceb17dd-56b0-4d4e-866f-07f76c52c9e0"
title: "Build label management UI and label display on cards - Notes"
status: "todo"
priority: "high"
display_id: "MOH-24"
parent_task_id: "e5b8027c-e68f-4537-bebd-4e24b8ba2864"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:37.602186+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the label manager panel, label selector in the card detail modal, and label color chip display on board canvas card tiles.

## Implementation Approach

1. **Label Manager Panel:** Create a `LabelManager` component (modal or side panel) accessible from the board header/settings. It fetches `GET /boards/:boardId/labels` on mount and renders each label with edit/delete controls. A "Create label" form allows picking a color (palette or hex input) and entering a name, submitting to `POST /boards/:boardId/labels`.
2. **Edit/Delete Label:** Inline edit fields call `PATCH /boards/:boardId/labels/:labelId`; delete button calls `DELETE /boards/:boardId/labels/:labelId` with a confirmation step.
3. **Card Detail Label Selector:** Inside the card detail modal (integrated as a new section alongside existing detail fields), render a list of all board labels as toggleable chips. Clicking an unselected label calls `POST /cards/:cardId/labels`; clicking a selected label calls `DELETE /cards/:cardId/labels/:labelId`. Applied labels are visually distinguished.
4. **Card Tile Label Chips:** On the card tile component in the board canvas, render a row of small color-coded chips for each applied label. Keep chips narrow (height ~8–10px) to avoid dominating the tile. Show label name on hover/tap.
5. **State management:** Update local board/card state optimistically on apply/remove so the board canvas reflects changes instantly.

## Acceptance Criteria

- Board members can open a Label Manager and create a new label with a name and color; the label appears immediately in the list.
- Board members can edit a label's name and/or color; updates reflect immediately on all cards that carry the label.
- Board members can delete a label; the label is removed from the manager and from all card tiles.
- Inside the card detail modal, a labels section lists all board labels; clicking a label toggles it on/off for that card.
- Applied labels are rendered as compact color chips on the card tile in the board canvas.
- Label chips show the correct color; hovering or tapping on a chip reveals the label name.

## Technical Constraints

- Label color chips on card tiles must be compact — no more than a few pixels tall — so they don't overwhelm the card tile.
- Label manager should support a reasonable predefined color palette (e.g. 8–12 colors) or a hex color picker.
- Changes to labels (create/edit/delete) must reflect immediately in the board view without requiring a full page reload.## Details

**Scope**: Label manager panel (create/edit/delete labels), label selector inside card detail modal, label color chips displayed on card tiles in the board canvas.

**Out of Scope**: Backend label API (previous subtasks), card detail modal structure (sibling task ‘Cards can be moved and have rich details’), filtering UI (separate subtask).

**Constraints**: Label color chips on card tiles must be compact — no more than a few pixels tall — so they don't overwhelm the card tile., Label manager should support a reasonable predefined color palette (e.g. 8–12 colors) or a hex color picker., Changes to labels (create/edit/delete) must reflect immediately in the board view without requiring a full page reload.

## Acceptance Criteria

- [ ] Board members can open a Label Manager and create a new label with a name and color; the label appears immediately in the list.
- [ ] Board members can edit a label's name and/or color; updates reflect immediately on all cards that carry the label.
- [ ] Board members can delete a label; the label is removed from the manager and from all card tiles.
- [ ] Inside the card detail modal, a labels section lists all board labels; clicking a label toggles it on/off for that card.
- [ ] Applied labels are rendered as compact color chips on the card tile in the board canvas.
- [ ] Label chips show the correct color; hovering or tapping on a chip reveals the label name.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 6 |

