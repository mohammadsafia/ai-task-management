---
id: "b657bb54-6830-46b4-91f9-9c201bae893c"
entity_type: "task"
entity_id: "e5b8027c-e68f-4537-bebd-4e24b8ba2864"
title: "Labels and filtering can be applied to cards - Notes"
status: "todo"
priority: "medium"
display_id: "MOH-6"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:42:13.276016+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Labels and filtering can be applied to cards so teams can categorize work and focus on what matters in a busy board.

As boards fill with cards, visual noise becomes a problem. Labels and filtering give users the tools to categorize work and instantly surface just the cards they care about — by topic, by owner, or by urgency.

## Experience

Users create color-coded labels scoped to their board (e.g., "Bug" in red, "Feature" in blue) and apply them to cards. Colored label chips appear on card faces in the board view. A filter bar lets users narrow the board to only cards matching selected labels, assignees, or priorities — non-matching cards are hidden or dimmed. Active filter state is preserved in the URL so filtered views can be bookmarked or shared.

## Interaction

1. **Create label** — Board settings → Labels → add name + pick color → label created for the board
2. **Apply label to card** — Open card detail → label selector → pick labels → chips appear on card face
3. **Filter by label** — Filter bar → select one or more labels → board shows only matching cards
4. **Filter by assignee** — Filter bar → pick a member → see only their cards
5. **Filter by priority** — Filter bar → pick priority level → filtered board view
6. **Combine filters** — Multiple filters active simultaneously (AND logic)
7. **Clear filters** — Reset button → all cards visible again## Details

**User Capability**: Board members can create custom color-coded labels (scoped per board), apply labels to any card, remove labels, and filter the entire board view by one or more labels, by assignee, or by priority level to reduce visual noise.

**Business Value**: Labels and filtering transform the board from a flat list into a navigable workspace. As boards grow with many cards, teams need to quickly isolate what's relevant — their own tasks, blocked items, a specific sprint label — without leaving the board view.

**Functional Requirements**:
- POST /boards/:id/labels — create a label (name, color) scoped to the board
- GET /boards/:id/labels — list all labels for the board
- PATCH /labels/:id — rename or recolor a label
- DELETE /labels/:id — delete a label (removes from all cards on the board)
- POST /cards/:id/labels — apply a label to a card
- DELETE /cards/:id/labels/:labelId — remove a label from a card
- Filter UI: filter bar or panel on board view with multi-select for labels, assignees, and priority
- Filtering is client-side (no server query changes needed for MVP) — filter applied to rendered card set
- Cards matching filter: shown; cards not matching: hidden or dimmed (UX choice)
- Active filters visually indicated in the filter bar
- Labels displayed as colored chips on card face in board view

**Data Model & Structure**:
- `labels` table: id (UUID PK), board_id (FK), name (not null), color (hex string, not null), created_at
- `card_labels` table: card_id (FK), label_id (FK) — PK (card_id, label_id)

**Technical Approach**:
- Label scoping: labels belong to a board; cards from that board can use them
- Client-side filtering: board already loads all cards; filter is a local state operation (no additional API calls)
- Filter state stored in URL query params for shareability (e.g., ?label=abc&assignee=xyz&priority=high)
- Label color picker: predefined palette for MVP (avoid custom hex input complexity)

**User Workflows**:
1. User opens board → navigates to Labels settings → creates a label (e.g., "Bug", red)
2. User opens a card → selects one or more labels → colored chips appear on card
3. User opens board → clicks filter bar → selects "Bug" label → only cards with that label visible
4. User filters by assignee + priority → sees only their high-priority cards
5. User clears filter → all cards shown again
6. Admin renames or deletes a label → cards updated accordingly across board

**API/Interface Specifications**:
- POST/GET /boards/:id/labels, PATCH/DELETE /labels/:id
- POST/DELETE /cards/:id/labels/:labelId
- All endpoints require board membership; label creation/edit/delete requires admin or owner

**Scope - INCLUDED**: Label CRUD per board, applying/removing labels on cards, label chips on card face, filter bar for label/assignee/priority filtering, client-side filter logic, filter state in URL, global search (board names, card titles, descriptions, scoped to user's boards).
**Scope - EXCLUDED**: Server-side search beyond simple filtering (handled by global search feature below), automations triggered by labels (post-launch), activity log entries for label changes (Phase 6).

**Success Criteria**:
- User can create, rename, recolor, and delete labels scoped to a board
- Labels can be applied to and removed from any card
- Label chips appear on card face in board view
- Filter by label shows only matching cards
- Filter by assignee and priority work independently and in combination
- Active filter state is reflected in the URL and persists on page reload
- Deleting a label removes it from all cards on the board

**Constraints & Considerations**:
- Label deletion should be confirmed — it removes the label from all affected cards
- Client-side filtering is acceptable for MVP board sizes; server-side filtering can be added post-launch if boards grow very large
- Color palette: 10–15 predefined colors for MVP; custom hex deferred
- Filter combination: AND logic (card must match all active filters) vs OR (any match) — AND logic recommended for clarity

## Context

| Field | Value |
|-------|-------|
| dependencyRationale | Cards can be moved and have rich details |
| testStrategy | A tester can create labels on a board, apply them to cards and see chips on card faces, filter the board by a label and confirm only matching cards are visible, combine label + assignee filters, confirm filter state persists in the URL, delete a label and confirm it's removed from all cards, and clear filters to restore the full board view. |

