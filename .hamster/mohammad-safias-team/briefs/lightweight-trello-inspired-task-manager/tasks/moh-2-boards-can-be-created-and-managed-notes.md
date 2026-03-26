---
id: "d32ca1a4-b84f-4120-8cac-ac498ec505df"
entity_type: "task"
entity_id: "a8f7f683-1e0e-4b13-888d-6a6b568afa32"
title: "Boards can be created and managed - Notes"
status: "todo"
priority: "high"
display_id: "MOH-2"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:40:04.510347+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Boards can be created and managed so teams have a dedicated workspace to organize their projects.

Boards are the core data container for everything in the product. This capability delivers the Dashboard landing page and the full board lifecycle — creation, settings, and archiving — giving users a home base for their work.

## Experience

After logging in, users land on a Dashboard showing all boards they own or belong to. An empty state guides first-time users to create their first board. Each board is represented as a card showing its name, background color, and member count. Opening a board's settings lets the owner rename it, update its description, toggle visibility, or archive it.

## Interaction

1. **Dashboard** — Authenticated landing page showing all accessible boards in a grid/list
2. **Create board** — Click "New Board" → enter name, optional description, pick background color → board created
3. **Open board** — Click a board card → navigate to the board canvas
4. **Board settings** — Owner/admin opens settings panel → edits name, description, visibility → saves
5. **Archive board** — Owner triggers archive → board disappears from active Dashboard; data preserved## Details

**User Capability**: Users can create a new board (name, optional description, color/background), see all boards they own or belong to on their Dashboard, open a board, edit its settings (name, description, visibility), and soft-delete/archive a board without losing data.

**Business Value**: Boards are the primary data container for all work. The Dashboard is the authenticated landing page and entry point to all other features. Without boards, no columns, cards, or collaboration can exist.

**Functional Requirements**:
- POST /boards — create a board (name required, description optional, background optional, default visibility: private)
- GET /boards — list all boards the authenticated user owns or is a member of
- GET /boards/:id — get board details (name, description, visibility, owner, members)
- PATCH /boards/:id — update name, description, visibility (owner/admin only)
- DELETE /boards/:id — soft-delete / archive the board (owner only); board data preserved
- Dashboard UI: grid/list of board cards with name, background, member count
- Board creation modal: name field, optional description, color/background picker
- Board settings page: edit form for name, description, visibility; archive action

**Data Model & Structure**:
- `boards` table: id (UUID PK), owner_id (FK → users), name (not null), description, background_color, visibility (enum: private | shared), archived_at (nullable), created_at, updated_at
- `board_members` table: board_id (FK), user_id (FK), role (enum: owner | admin | member), joined_at — PRIMARY KEY (board_id, user_id)

**Technical Approach**:
- REST API with standard CRUD endpoints on /boards
- Authorization: only board owner/admin can modify settings; members can read
- Soft-delete via `archived_at` timestamp rather than hard deletes
- Dashboard queries board_members to show all boards user has access to

**User Workflows**:
1. User logs in → lands on Dashboard → sees empty state ("Create your first board")
2. User clicks "New Board" → fills name + optional fields → board created → redirected to board view
3. User on board → opens Settings → changes name/description/visibility → saves
4. User archives a board → board removed from active Dashboard view but data preserved

**API/Interface Specifications**:
- POST /boards, GET /boards, GET /boards/:id, PATCH /boards/:id, DELETE /boards/:id
- All endpoints require authentication (JWT)
- PATCH/DELETE restricted to owner or admin role

**Scope - INCLUDED**: Board CRUD, board settings, visibility toggle, soft-delete/archive, Dashboard listing all user boards, board creation UI, board settings UI, empty states on Dashboard.
**Scope - EXCLUDED**: Column and card management (see "Columns and cards can be created on a board"), member invitation (see "Board members can be invited and managed"), real-time updates (Phase 6).

**Success Criteria**:
- User can create a board and it appears on their Dashboard
- Board settings (name, description, visibility) can be updated by owner/admin
- Archived boards no longer appear on the active Dashboard
- Non-members cannot access a private board
- Empty state shown when user has no boards

**Constraints & Considerations**:
- Board visibility: "private" means owner+members only; "shared" means accessible by link (MVP: just the enum, no public link feature required)
- Background: color string or enum for MVP; image backgrounds deferred post-launch

## Context

| Field | Value |
|-------|-------|
| dependencyRationale | Users can register and authenticate securely |
| testStrategy | A tester can create a board and see it on the Dashboard, open it, update its settings as the owner, be blocked from editing as a non-admin member, archive it and confirm it leaves the active list, and see a helpful empty state when no boards exist. |

