---
id: "a5b567f3-9697-4880-a887-416e2e559e6b"
entity_type: "task"
entity_id: "fa5d2499-93a3-4e60-992f-4860a8595cce"
title: "Build board canvas UI with columns layout - Notes"
status: "todo"
priority: "high"
display_id: "MOH-27"
parent_task_id: "82118b63-4314-4f92-9a91-a8b0b80b350f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:46.67463+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the board canvas page that renders all columns side-by-side with their cards in a horizontally scrollable layout.

## Implementation Approach

1. Create `BoardCanvas` component/page at the board route
2. On mount, fetch `GET /boards/:id/columns`, then cards per column (or a combined endpoint)
3. Render columns as a `flex-row` container with `overflow-x: auto`; each column is a fixed-width panel
4. Each column panel: header with column name, vertically stacked card tiles (title only)
5. Show loading skeleton/spinner while fetching
6. Empty state: "No columns yet — add your first" when board has no columns
7. Per-column empty state: "No tasks yet — create one" when column has no cards
8. Responsive layout for mobile viewports

## Acceptance Criteria

- Board URL renders all columns in correct order side by side
- Each column shows its name and stacked card titles
- Horizontal scrolling works beyond viewport width
- Loading state shown while API data is fetched
- Board-level empty state shown when no columns exist
- Column-level empty state shown when no cards exist
- Layout is responsive and usable on mobile

## Technical Constraints

- Columns must render in ascending position order
- Horizontal overflow must be scrollable (not hidden)
- Empty states must guide users toward next action
- Touch-friendly tap targets for mobile## Details

**Scope**: Board canvas page/component that fetches and displays columns and cards. Horizontal scrollable column layout. Vertical card list within each column. Empty state for no columns. Mobile-responsive layout. Loading state while data is fetched.

**Out of Scope**: Column management controls (create, rename, reorder, delete) — separate subtask. Card creation UI — separate subtask. Drag-and-drop card movement (sibling parent task). Card detail modal (sibling parent task).

**Implementation**: 1. Create a BoardCanvas component/page at the board route. 2. On mount, call GET /boards/:id/columns and for each column call GET /columns/:id/cards (or a combined board detail endpoint if available). 3. Render columns in a flex-row container with overflow-x: auto, each column as a fixed-width card panel. 4. Within each column panel, render the column name as a header and stack card tiles vertically (each tile shows card title). 5. Show a loading skeleton or spinner while data loads. 6. If no columns exist, show an empty-state prompt ("No columns yet — add your first"). 7. If a column has no cards, show "No tasks yet — create one" within that column. 8. Ensure layout is responsive: columns stack or condense gracefully on mobile viewports.

**Constraints**: Columns must render in position order (ascending), Horizontal overflow must be scrollable, not hidden, Empty states must be user-friendly and guide next action, Mobile layout must be touch-friendly with adequate tap target sizes

## Acceptance Criteria

- [ ] Navigating to a board URL renders all columns in the correct order in a side-by-side horizontal layout
- [ ] Each column displays its name and all cards within it stacked vertically
- [ ] Horizontal scrolling works when the number of columns exceeds the viewport width
- [ ] A loading state is shown while API data is being fetched
- [ ] An empty-state message is shown when a board has no columns
- [ ] An empty-state message is shown within a column that has no cards
- [ ] Layout is responsive and usable on mobile screen sizes

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 5 |

