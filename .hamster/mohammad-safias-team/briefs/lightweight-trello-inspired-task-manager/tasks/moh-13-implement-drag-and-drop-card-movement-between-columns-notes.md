---
id: "df3fc6f2-afb2-40ea-9ecf-938a67d5f01f"
entity_type: "task"
entity_id: "67d229e7-3309-4d4b-9939-ece074c80c03"
title: "Implement drag-and-drop card movement between columns - Notes"
status: "todo"
priority: "high"
display_id: "MOH-13"
parent_task_id: "e5eb451e-55e6-4649-b114-fd44b737a80c"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:02.811755+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement the drag-and-drop card movement interaction on the board canvas, including touch support, optimistic UI updates, and an accessible quick-move fallback menu.

## Implementation Approach

1. Install and configure dnd-kit in the frontend project
2. Wrap the board canvas with `DndContext`; define droppable zones per column
3. Make each card a `useDraggable` item carrying its card ID and source column ID
4. Handle `onDragEnd` to resolve source column, destination column, and new position index
5. Optimistically update local board state (splice card between column arrays) before the API call
6. Dispatch the move API call in the background; revert state on error with user feedback
7. Add drag overlay (ghost) component for visual drag feedback and drop placeholder
8. Implement a quick-move dropdown button on each card listing available columns as fallback
9. Validate touch drag on iOS Safari and Android Chrome viewports

## Acceptance Criteria

- A card can be dragged from one column and dropped into any other column on the board canvas
- A card can be reordered within the same column via drag-and-drop
- Visual feedback (drag ghost, drop placeholder, opacity change) is shown throughout the drag interaction
- Touch drag is supported on mobile devices
- A quick-move menu (e.g. dropdown with column options) is available on the card as a keyboard/accessibility fallback
- Optimistic UI update moves the card immediately in local state on drop before server confirmation
- If the server move fails, the card snaps back to its original position with an error indication

## Technical Constraints

- Must use a well-maintained DnD library — dnd-kit is the brief's recommended choice
- Touch drag must work on mobile (iOS Safari, Android Chrome)
- Optimistic updates must revert cleanly on server error
- Keyboard accessibility fallback (quick-move menu) is required## Details

**Scope**: Frontend drag-and-drop interaction using dnd-kit (or equivalent), touch support, optimistic UI state update on drop, quick-move accessibility menu, drag visual feedback

**Out of Scope**: Server-side persistence of card position/column (separate subtask), card detail fields such as due date or priority (separate subtask), column reordering (sibling parent task)

**Implementation**: 1. Install and configure dnd-kit (or chosen library) in the frontend project. 2. Wrap the board canvas columns with DndContext and define droppable zones per column. 3. Make each card a draggable item carrying its card ID and current column ID. 4. Handle onDragEnd to determine source column, destination column, and new position index. 5. Optimistically update local board state (move card in column arrays) immediately. 6. Dispatch the move API call in the background; revert state on error. 7. Add drag overlay (ghost) component for visual feedback. 8. Implement quick-move dropdown button on each card listing available columns. 9. Test touch drag on iOS and Android viewports.

**Constraints**: Must use a well-maintained DnD library — dnd-kit is the brief's recommended choice, Touch drag must work on mobile (iOS Safari, Android Chrome), Optimistic updates must revert cleanly on server error, Keyboard accessibility fallback (quick-move menu) is required

## Acceptance Criteria

- [ ] A card can be dragged from one column and dropped into any other column on the board canvas
- [ ] A card can be reordered within the same column via drag-and-drop
- [ ] Visual feedback (drag ghost, drop placeholder, opacity change) is shown throughout the drag interaction
- [ ] Touch drag is supported on mobile devices
- [ ] A quick-move menu (e.g. dropdown with column options) is available on the card as a keyboard/accessibility fallback
- [ ] Optimistic UI update moves the card immediately in local state on drop before server confirmation
- [ ] If the server move fails, the card snaps back to its original position with an error indication

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 7 |

