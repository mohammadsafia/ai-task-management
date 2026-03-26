---
id: "9dae73e0-eb1d-452d-9cbd-210d2f61c14f"
entity_type: "task"
entity_id: "54f45bc8-da60-42ab-9f5b-d637d23bc9d5"
title: "Activity, notifications, search, and real-time updates are available - Notes"
status: "todo"
priority: "medium"
display_id: "MOH-7"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:42:59.377754+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Activity, notifications, search, and real-time updates are available so the product feels collaborative, transparent, and complete.

This phase elevates the MVP into a polished product. Real-time updates mean teammates always see the current state of the board. Notifications close the loop on assignments and due dates. Activity logs provide accountability. Search prevents information loss. And mobile support ensures the tool works wherever users are.

## Experience

Every change to a card — a move, an edit, an assignment — is logged in a timestamped activity trail visible on the card and at the board level. In-app notification badges alert users when they're assigned or when a due date approaches. A global search bar accessible from anywhere finds boards and cards instantly, scoped to what the user can actually access. Other board members' card moves appear in real-time, without a page reload. The entire app renders cleanly on mobile with touch-friendly drag and drop.

## Interaction

1. **Activity log** — Open any card → scroll activity section → see timestamped log of all changes with actor names
2. **Board activity** — Board-level panel → recent activity across all cards
3. **In-app notifications** — Notification bell badge → click to see assignment, mention, and due-date alerts → mark as read
4. **Email notifications** — Configure in profile: immediate or daily digest → receive emails for assignments and upcoming due dates
5. **Global search** — Search bar in nav → type query → see matching board names and card titles → click to navigate
6. **Real-time updates** — Another user moves a card → it slides to the new column on your screen instantly
7. **Mobile use** — Board scrolls horizontally; cards are touch-draggable; detail modal stacks cleanly on small screens## Details

**User Capability**: Users can view a timestamped activity log for every card (edits, moves, comments, assignments) and a board-level log of recent activity. They receive in-app notifications when assigned to a card, mentioned in a comment, or approaching a due date. They can configure daily or immediate email digests. A global search bar lets them find boards and cards by name or description. Board views update in real-time for all members via WebSocket without requiring a page reload. The product also ships with complete empty states, loading states, error handling, and a mobile-responsive layout.

**Business Value**: This phase transforms the MVP into a polished, collaborative product. Real-time updates eliminate stale views for multi-user boards. Notifications close the loop on assignments. Search prevents information loss as boards grow. Activity logs provide accountability and context. Mobile responsiveness broadens the addressable user base.

**Functional Requirements**:
- Activity log: every card mutation (create, move, edit description/due date/priority, assign, label change, comment) creates an `activity_events` record with actor, timestamp, event type, and diff
- GET /cards/:id/activity — paginated activity log for a card
- GET /boards/:id/activity — paginated board-level activity (recent across all cards)
- Notification engine: create notification records on assignment, mention, or due-date proximity (cron job)
- GET /notifications — list unread/all notifications for authenticated user
- PATCH /notifications/:id — mark as read; PATCH /notifications/read-all
- Email digest: configurable per user (immediate or daily digest); triggered by notification events
- Global search: GET /search?q=... — searches board names, card titles, descriptions; scoped to user's accessible boards; returns ranked results
- WebSocket server: push events on card moves, card creates, column changes; clients subscribe per board_id
- Mobile-responsive layout: board canvas scrolls horizontally on small screens; card detail modal stacks vertically; touch drag support for cards (dnd-kit)
- Empty states for all zero-data screens; loading skeletons; error boundaries with retry

**Data Model & Structure**:
- `activity_events` table: id, board_id, card_id (nullable), actor_id (FK), event_type (enum), payload (JSONB), created_at
- `notifications` table: id, user_id (FK), activity_event_id (FK nullable), type, read_at (nullable), created_at
- `user_notification_preferences` table: user_id (FK), email_digest (enum: none|immediate|daily), created_at

**Technical Approach**:
- Activity log: hook into all card/column mutation service methods to emit activity events (event-driven or direct write)
- WebSocket: per-board subscription channels; broadcast mutations to all connected board members
- Search: full-text search using DB-native capabilities (PostgreSQL tsvector/tsquery) or a simple ILIKE for MVP; scoped by board membership
- Notifications: server-side event listeners or post-mutation hooks; due-date cron checks user's cards hourly
- Email: reuse transactional email provider from Phase 2 (member invitations)

**User Workflows**:
1. User moves a card → activity event logged → board members see the move in real-time via WebSocket
2. User is assigned a card → receives in-app notification badge → clicks to navigate to card
3. User's card due date is within 24 hours → receives in-app + email notification (if configured)
4. User types in global search bar → results show matching boards and cards filtered to their access
5. User opens a card → scrolls activity log to see who changed what and when
6. Board-level activity panel shows recent changes across all cards
7. User on mobile → board scrolls horizontally; touch drag works for card movement; detail modal readable on small screen

**API/Interface Specifications**:
- GET /cards/:id/activity, GET /boards/:id/activity (paginated)
- GET /notifications, PATCH /notifications/:id, PATCH /notifications/read-all
- PATCH /users/me/notification-preferences
- GET /search?q=:query
- WebSocket: ws://... with board subscription messages

**Scope - INCLUDED**: Activity log (card + board level), in-app notifications, email notifications (assignment + due date), notification preferences, global search, WebSocket real-time updates for card/column changes, mobile-responsive layout, loading/empty/error states.
**Scope - EXCLUDED**: Comments (mentioned as a trigger but comment feature itself is not in the PRD feature list — only the activity log reference; implement comment infrastructure only if needed for mention notifications), file attachments (post-launch per PRD appendix), workflow automations (post-launch).

**Success Criteria**:
- Every card mutation creates an activity event visible in the card's activity log
- Board-level activity log shows recent changes across all cards
- User receives an in-app notification when assigned to a card
- Notification badge count updates in real-time
- Email notification sent on assignment (immediate mode)
- Daily digest email batches notifications when configured
- Global search returns relevant boards and cards scoped to user's access
- Card moves by another user appear on the board in real-time without page reload
- Board is usable and readable on a mobile viewport
- Empty states, loading skeletons, and error boundaries present throughout

**Constraints & Considerations**:
- WebSocket: last-write-wins for concurrent card moves (consistent with Phase 4 optimistic UI strategy)
- Search MVP: DB-native full-text or ILIKE; Elasticsearch/Algolia deferred post-launch
- Due-date notifications: hourly cron scanning cards due within 24 hours; avoid duplicate notifications with a sent-at flag
- Email provider reuse from Phase 2 — no new provider needed
- Mobile: horizontal scroll for board canvas; do not collapse columns into a single-column view (preserves Kanban metaphor)

## Context

| Field | Value |
|-------|-------|
| dependencyRationale | Cards can be moved and have rich details, Labels and filtering can be applied to cards, Board members can be invited and managed |
| testStrategy | A tester can mutate a card and see the activity log update, receive an in-app notification on assignment, receive an email on immediate notification setting, search for a card by title and navigate to it, watch another user move a card and see it update in real-time via WebSocket, view the board on a mobile device with working touch drag, and encounter meaningful empty states and loading indicators throughout the app. |

