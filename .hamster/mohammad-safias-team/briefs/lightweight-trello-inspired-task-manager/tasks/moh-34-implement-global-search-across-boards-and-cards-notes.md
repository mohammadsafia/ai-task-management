---
id: "155abd78-f676-4772-9a09-62abc084aeff"
entity_type: "task"
entity_id: "8eae63bb-d09e-44f5-a98a-382fef7d22ee"
title: "Implement global search across boards and cards - Notes"
status: "todo"
priority: "high"
display_id: "MOH-34"
parent_task_id: "54f45bc8-da60-42ab-9f5b-d637d23bc9d5"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:45:12.499893+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build a backend search endpoint and frontend global search bar that lets authenticated users find boards and cards across all their accessible workspaces.

## Implementation Approach

1. Implement `GET /search?q=:term` — query boards (name) and cards (title, description) joined with a membership check to scope results to the user's accessible boards.
2. Use PostgreSQL `ILIKE` or `tsvector` full-text search for MVP; structure queries to avoid N+1 patterns.
3. Return a unified result list with `type`, `title`, `snippet`, `boardName`, `boardId`, `cardId` (where applicable), and a constructed deep link.
4. Build a `GlobalSearchBar` component in the top nav — debounced input (400ms), triggers `GET /search`.
5. Render results in a dropdown (inline suggestions) or navigate to a `/search?q=` results page for full result sets.
6. Show empty state when query returns no results.
7. Enforce minimum 2-character query length on both client and server.

## Acceptance Criteria

- `GET /search?q=:term` returns scoped, paginated matches across board names, card titles, and card descriptions.
- Results never include content from boards the user is not a member of.
- Global search bar present on all authenticated screens.
- Input is debounced before firing API requests.
- Empty state shown for no results.
- Minimum 2-character query enforced client and server.
- P95 response time acceptable for interactive use.

## Technical Constraints

- Access control: join with board membership on every query.
- Debounce on frontend (300–500ms).
- Minimum 2-char query length enforced at both layers.
- MVP: DB-level search only — no external search service.

## Files to Create

- `search.routes` - GET /search endpoint
- `search.service` - full-text/ILIKE query logic with membership scoping
- `GlobalSearchBar` UI component - top nav search input with debounce
- `SearchResults` UI component - results dropdown or results page## Details

**Scope**: GET /search?q= endpoint (searches board names, card titles, card descriptions, scoped to user-accessible boards), access control enforcement, frontend global search bar component (in top nav), and search results display UI (grouped results with navigation links).

**Out of Scope**: Dedicated search infrastructure (Elasticsearch, Typesense — deferred), label or member search (out of scope per brief), search within archived boards (defer), board filtering UI (owned by the labels & filtering sibling task).

**Constraints**: Results must be strictly scoped to boards the authenticated user is a member of — no cross-boundary leakage., Minimum query length of 2 characters to avoid full-table scans on every keystroke., Debounce search input on the frontend (300–500ms) before firing API requests., Results should include at minimum: result type (board | card), display title, board name, and a navigable deep link.

## Acceptance Criteria

- [ ] GET /search?q=:term returns matching boards and cards visible to the authenticated user, including board name, card title/snippet, and a deep link to each result.
- [ ] Search covers board names, card titles, and card descriptions.
- [ ] Results are strictly scoped — boards or cards from boards the user does not belong to never appear.
- [ ] A global search bar is accessible from the top navigation on every authenticated screen.
- [ ] Typing in the search bar debounces input and displays results in a dropdown or dedicated results page.
- [ ] Empty state is shown when no results match the query.
- [ ] Minimum query length of 2 characters is enforced client-side and server-side.
- [ ] Response time for typical queries is acceptable for interactive use (under 500ms on reasonable dataset sizes).

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 5 |

