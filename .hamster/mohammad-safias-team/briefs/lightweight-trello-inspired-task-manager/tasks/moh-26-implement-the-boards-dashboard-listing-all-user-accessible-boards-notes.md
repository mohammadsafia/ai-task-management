---
id: "d4df7a83-10ed-41bf-87ee-891394d950e3"
entity_type: "task"
entity_id: "66fa0a98-7889-4eb8-b2df-f471eb74cabc"
title: "Implement the boards dashboard listing all user-accessible boards - Notes"
status: "todo"
priority: "high"
display_id: "MOH-26"
parent_task_id: "a8f7f683-1e0e-4b13-888d-6a6b568afa32"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:46.340314+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the authenticated dashboard page that lists all boards accessible to the current user, with loading, empty, and error states.

## Implementation Approach

1. Create a protected `Dashboard` route/page
2. Fetch `GET /boards` on mount for the authenticated user
3. Render a responsive grid of `BoardTile` components — name, background, visibility badge
4. Each tile is a navigable link to `/boards/:id`
5. "Create board" tile/button opens the board creation modal
6. Loading state: skeleton cards or spinner
7. Empty state: illustration + CTA copy guiding user to create their first board
8. Error state: error message + retry option
9. Route guard: redirect to login if unauthenticated

## Acceptance Criteria

- Dashboard shows all boards the user owns or is a member of after login
- Each board tile displays name, background, and visibility indicator
- Clicking a tile navigates to the board detail view
- "Create board" trigger is visible and opens the creation form
- Loading state displayed while fetching boards
- Empty state shown with CTA when user has no boards
- Unauthenticated users are redirected to login
- Layout is responsive across desktop and mobile

## Technical Constraints

- Protected route: redirect to login if not authenticated
- Board tiles reflect the board's background color/gradient
- Empty state must include a clear call-to-action
- Multi-column grid on desktop, single/two-column on mobile## Details

**Scope**: Dashboard page component, board tile/card component, GET /boards API integration, loading/empty/error states, responsive grid layout, navigation to board view, Create board trigger placement.

**Out of Scope**: Board creation form itself (separate subtask), board settings UI (separate subtask), column/card display inside a board (sibling tasks), member management UI (sibling task).

**Implementation**: 1. Create a Dashboard page/route that fetches GET /boards on mount for the authenticated user. 2. Render a responsive grid of BoardTile components — each showing name, background color/gradient, and visibility badge. 3. Make each tile a navigable link to the board detail route (/boards/:id). 4. Add a dedicated "Create board" tile or button that triggers the board creation modal. 5. Handle loading state: skeleton cards or spinner while fetching. 6. Handle empty state: illustration/copy guiding users to create their first board. 7. Handle error state: retry option and error message. 8. Ensure the dashboard is only accessible to authenticated users (redirect to login if not authenticated).

**Constraints**: Dashboard route must be protected — unauthenticated access should redirect to the login page., Board tiles must reflect the board background color/gradient defined at creation., Empty state must include a clear call-to-action to create a board., Layout must be responsive: multi-column grid on desktop, single or two-column on mobile.

## Acceptance Criteria

- [ ] Navigating to the dashboard after login shows all boards the user owns or is a member of, loaded from GET /boards.
- [ ] Each board is displayed as a tile with its name, background, and visibility indicator.
- [ ] Clicking a board tile navigates the user to that board's detail view.
- [ ] A 'Create board' button/tile is visible and functional on the dashboard.
- [ ] While boards are loading, a loading indicator (spinner or skeleton) is shown.
- [ ] When the user has no boards, an empty state is displayed with guidance to create their first board.
- [ ] Unauthenticated users are redirected to the login page instead of seeing the dashboard.
- [ ] The layout is responsive and renders correctly on both desktop and mobile screen sizes.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

