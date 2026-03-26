---
id: "232db97b-e4e4-43c8-91aa-a8f3fe92695f"
entity_type: "task"
entity_id: "902f2d71-8a14-40fa-ba74-83d912d7e506"
title: "Implement board view filtering by label, assignee, and priority - Notes"
status: "todo"
priority: "high"
display_id: "MOH-31"
parent_task_id: "e5b8027c-e68f-4537-bebd-4e24b8ba2864"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:45:04.646449+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Implement a client-side filter panel on the board view enabling users to filter visible cards by label, assignee, and/or priority.

## Implementation Approach

1. **Filter Panel Component:** Create a `BoardFilterPanel` component triggered by a "Filter" button in the board header. It renders three collapsible sections: Labels (list of board labels as toggleable chips), Assignees (list of board members with avatars), and Priority (predefined priority values: Low, Medium, High, Urgent or similar).
2. **Filter State:** Manage filter state (selected labels, assignees, priorities) in a shared board state slice (context, store, or URL-derived state). Sync to URL query params on every change (e.g. `?labels=id1,id2&assignees=userId&priority=high`).
3. **Restore from URL:** On board mount, parse query params and pre-populate filter state so shared links work correctly.
4. **Card Visibility Logic:** In the board canvas rendering, apply a filter function over each column's cards. A card passes if:

- No label filters active, OR card has at least one of the selected labels.
- No assignee filters active, OR card has at least one of the selected assignees.
- No priority filters active, OR card's priority matches one of the selected priority values.
  Cards failing any dimension are hidden (CSS display:none or not rendered).

1. **Active Filter Indicator:** Show a badge on the Filter button when any filter is active; include a "Clear all" shortcut.
2. **Column behavior:** Columns always render their shell/header regardless of how many cards are visible after filtering.

## Acceptance Criteria

- A 'Filter' button in the board header opens a filter panel showing three dimensions: Label, Assignee, and Priority.
- Selecting one or more labels hides cards that do not carry at least one of the selected labels.
- Selecting one or more assignees hides cards not assigned to at least one of the selected users.
- Selecting one or more priority values hides cards that don't match any selected priority.
- Combining filters across dimensions (e.g. label + priority) hides cards that don't satisfy ALL dimensions.
- An active filter indicator (e.g. badge or tinted button) is shown when filters are active.
- A 'Clear filters' action resets all filters and restores full board card visibility.
- Active filter selections are reflected in the URL query string and are restored when the URL is loaded directly.

## Technical Constraints

- Filtering must be purely client-side — no additional API calls when applying or changing filters.
- Filter state must be synced to URL query parameters so the filtered view can be bookmarked or shared.
- Multiple values within the same filter dimension (e.g. two labels selected) must be treated as OR; across dimensions it is AND.
- Columns remain visible when all their cards are filtered out — the column shell and header stay rendered.## Details

**Scope**: Filter panel UI component, filter state management, client-side card visibility logic, URL query string sync for filter state.

**Out of Scope**: Server-side filtering (client-side is sufficient for MVP), label/assignee/priority data model and APIs (other subtasks), card detail modal (sibling task).

**Constraints**: Filtering must be purely client-side — no additional API calls when applying or changing filters., Filter state must be synced to URL query parameters so the filtered view can be bookmarked or shared., Multiple values within the same filter dimension (e.g. two labels selected) must be treated as OR; across dimensions it is AND., Columns remain visible when all their cards are filtered out — the column shell and header stay rendered.

## Acceptance Criteria

- [ ] A 'Filter' button in the board header opens a filter panel showing three dimensions: Label, Assignee, and Priority.
- [ ] Selecting one or more labels hides cards that do not carry at least one of the selected labels.
- [ ] Selecting one or more assignees hides cards not assigned to at least one of the selected users.
- [ ] Selecting one or more priority values hides cards that don't match any selected priority.
- [ ] Combining filters across dimensions (e.g. label + priority) hides cards that don't satisfy ALL dimensions.
- [ ] An active filter indicator (e.g. badge or tinted button) is shown when filters are active.
- [ ] A 'Clear filters' action resets all filters and restores full board card visibility.
- [ ] Active filter selections are reflected in the URL query string and are restored when the URL is loaded directly.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 5 |

