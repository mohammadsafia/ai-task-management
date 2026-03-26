---
id: "0dc309d7-7cc0-4d9f-9a9c-340a7f6654a4"
entity_type: "task"
entity_id: "5eed4fee-2d6a-4cdf-9fd0-c21cec22f651"
title: "Board members can be invited and managed - Notes"
status: "todo"
priority: "high"
display_id: "MOH-3"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:40:32.092739+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Board members can be invited and managed so teams can collaborate within a shared board workspace.

Collaboration is the product's core promise. This capability delivers the full member lifecycle — invitation by email, role assignment, and removal — turning single-user boards into team workspaces.

## Experience

Board owners and admins see a Members panel where they can invite anyone by email, assigning them a role (Owner, Admin, or Member). Invitees receive a transactional email with an accept link. Once they join, their avatar appears throughout the board — in member lists and on cards they're assigned to. Owners and admins can update roles or remove members at any time.

## Interaction

1. **Invite** — Open Members panel → enter email + pick role → send invitation email
2. **Accept invite** — Invitee clicks link in email → (registers if new) → joins board automatically
3. **View members** — Members panel lists all current members with avatar, name, and role
4. **Update role** — Owner/admin changes a member's role from the list
5. **Remove member** — Owner/admin removes a member → access revoked immediately## Details

**User Capability**: Board owners and admins can invite people by email address, assign them a role (Owner, Admin, or Member), and remove them. Invited users receive an email and can join the board. Members see each other's avatars across cards and member lists.

**Business Value**: Collaboration is the core value proposition. Without member management, boards are single-user only and the product cannot serve teams. Invitations also establish the email notification infrastructure needed for later phases.

**Functional Requirements**:
- POST /boards/:id/invitations — send an email invite to an address with a specified role; create a pending invitation record
- GET /boards/:id/members — list all current members with their roles and profile info
- PATCH /boards/:id/members/:userId — update a member's role (owner/admin only)
- DELETE /boards/:id/members/:userId — remove a member from the board (owner/admin only; owner cannot remove themselves)
- GET /invitations/:token — accept an invitation via unique token link; creates board_member record
- Invitation email sent via transactional email provider with accept link
- Member list UI on board showing avatars, names, roles
- Invite modal: email input + role selector + send button

**Data Model & Structure**:
- `board_members` table: board_id, user_id, role (owner|admin|member), joined_at
- `board_invitations` table: id (UUID PK), board_id (FK), invited_email, role, token (unique), status (pending|accepted|expired), created_at, expires_at
- Invitation tokens: cryptographically random, expire after 7 days

**Technical Approach**:
- Invitation flow: generate unique token → store in board_invitations → send email with accept link → on accept, upsert board_members record
- If invitee is already a registered user, they can accept immediately; otherwise prompted to register first
- Role-based authorization middleware checks board_members.role for all board-scoped operations
- Transactional email via provider (Resend, SendGrid, etc.) — SPF/DKIM configured

**User Workflows**:
1. Owner opens board → navigates to Members → clicks "Invite" → enters email + selects role → sends
2. Invitee receives email → clicks accept link → if new user: registers first → lands on board; if existing: directly joins board
3. Owner/admin views member list → changes a member's role → saves
4. Owner/admin removes a member → member loses board access immediately

**API/Interface Specifications**:
- POST /boards/:id/invitations, GET /boards/:id/members, PATCH /boards/:id/members/:userId, DELETE /boards/:id/members/:userId
- GET /invitations/:token (public — validates and accepts invitation)
- All management endpoints require owner or admin role

**Scope - INCLUDED**: Email invitation flow, invitation token generation, member list UI, role assignment, member removal, transactional email sending for invites.
**Scope - EXCLUDED**: In-app notifications for assignment (see "Task assignment and card details"), activity log (Phase 6), real-time member presence.

**Success Criteria**:
- Owner can invite a user by email and they receive an invitation email
- Invitation link adds the user as a board member with the correct role
- Member list displays all current members with roles and avatars
- A member's role can be updated by owner/admin
- Removed members lose access immediately
- Non-owner/admin members cannot manage other members

**Constraints & Considerations**:
- Invitation tokens expire after 7 days — expired links show a clear error
- Inviting an already-active member should show a graceful error (not duplicate record)
- Board owner cannot be removed; role cannot be downgraded without transferring ownership
- Email deliverability: use reputable provider; verify SPF/DKIM early per risk register

## Context

| Field | Value |
|-------|-------|
| dependencyRationale | Boards can be created and managed |
| testStrategy | A tester can invite a new user by email, have them receive and accept the invitation, confirm they appear in the member list with the correct role, update their role, remove them and verify they lose access, and confirm expired invitation links are gracefully rejected. |

