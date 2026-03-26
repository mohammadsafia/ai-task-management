---
id: "1bb9d7ab-bc25-447d-bf18-22531bf333bd"
entity_type: "task"
entity_id: "3e8c2577-365d-4d8a-a3ef-09892fccd321"
title: "Implement in-app notification system for assignments and mentions - Notes"
status: "todo"
priority: "high"
display_id: "MOH-18"
parent_task_id: "54f45bc8-da60-42ab-9f5b-d637d23bc9d5"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:20.981024+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the in-app notification data model, creation service, REST API, and frontend inbox UI for assignment and @mention events.

## Implementation Approach

1. Define `notifications` schema: `id`, `recipient_id`, `type` (assigned | mentioned), `entity_type`, `entity_id`, `actor_id`, `read` (bool), `created_at`.
2. Implement `createNotification(recipientId, type, entityType, entityId, actorId)` service function.
3. Hook notification creation into card assignment handler (notify assignee) and comment mention parser (notify mentioned users).
4. Expose `GET /notifications` — current user's notifications, paginated, newest-first.
5. Expose `PATCH /notifications/:id/read` — mark single notification read.
6. Expose `PATCH /notifications/read-all` — mark all read.
7. Build frontend nav-bar notification badge (unread count).
8. Build notification dropdown/panel with action description, entity link, and timestamp.

## Acceptance Criteria

- Assignment to a card creates a notification for the assignee.
- @mention in a comment creates a notification for the mentioned user.
- `GET /notifications` returns paginated, user-scoped notifications with read/unread state.
- Individual and bulk read-marking endpoints work correctly.
- Nav bar badge reflects live unread count.
- Notification inbox dropdown renders correctly with links to relevant cards.
- Notifications are never visible to users other than the intended recipient.

## Technical Constraints

- Recipient-scoped — strict access control on all notification endpoints.
- Unread count query must use a DB index on (recipient_id, read).
- All list endpoints must be paginated.

## Files to Create

- `notifications` schema migration
- `notifications.service` - creation and query functions
- `notifications.routes` - GET, PATCH read, PATCH read-all endpoints
- `NotificationBadge` UI component - nav bar unread count
- `NotificationInbox` UI component - dropdown notification list## Details

**Scope**: Notifications data model, notification creation service (triggered by assignment and @mention events), GET /notifications endpoint (paginated, for current user), PATCH /notifications/:id/read and PATCH /notifications/read-all endpoints, and frontend notification inbox UI (nav badge + dropdown list).

**Out of Scope**: Email notification dispatch (covered in the email notifications subtask), due-date reminder notifications (requires background scheduler, deferred), WebSocket push of new notifications to the client (covered in the real-time subtask), comment/mention data model itself (owned by the cards sibling task).

**Constraints**: Notifications are user-scoped — only the recipient can read or mark them., Unread count must be efficiently queryable (indexed on recipient + read status)., Notification list should be paginated to avoid unbounded queries.

## Acceptance Criteria

- [ ] A notification is created for a user whenever they are assigned to a card.
- [ ] A notification is created for a user whenever they are @mentioned in a comment on a card they have access to.
- [ ] GET /notifications returns the authenticated user's notifications, paginated, newest-first, with a read/unread flag.
- [ ] PATCH /notifications/:id/read marks a single notification as read.
- [ ] PATCH /notifications/read-all marks all of the user's notifications as read.
- [ ] The global nav bar shows a badge with the count of unread notifications.
- [ ] The notification inbox dropdown lists recent notifications with the triggering action description, a link to the relevant card, and the timestamp.
- [ ] Notifications are scoped correctly — a user never sees notifications intended for another user.

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 5 |

