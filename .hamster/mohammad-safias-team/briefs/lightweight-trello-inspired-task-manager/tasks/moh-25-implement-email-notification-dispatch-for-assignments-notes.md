---
id: "f9e017db-3abd-4144-89a6-891f1ea50da6"
entity_type: "task"
entity_id: "bb9c64cc-23e3-4e8f-a07d-3ebea6d8c8e3"
title: "Implement email notification dispatch for assignments - Notes"
status: "todo"
priority: "medium"
display_id: "MOH-25"
parent_task_id: "54f45bc8-da60-42ab-9f5b-d637d23bc9d5"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:44:45.15471+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Integrate a transactional email provider and implement assignment notification email dispatch with a per-user opt-out preference.

## Implementation Approach

1. Install and configure the chosen transactional email provider SDK (e.g. Resend, Postmark, or SendGrid) via environment variables.
2. Create an `email.service` with a `sendAssignmentNotification(recipientEmail, payload)` function that renders and dispatches the email template.
3. Build the assignment email template: card title, board name, actor name, and deep-link CTA button.
4. Add an `email_notifications_enabled` boolean field (default true) to the user profile/preferences.
5. Expose a PATCH endpoint (or extend the existing profile update endpoint) to toggle this preference.
6. Hook `sendAssignmentNotification` into the card assignment handler, wrapped in a preference check and dispatched asynchronously.
7. Add a plain-text fallback to the email template for compatibility.

## Acceptance Criteria

- Assignment to a card triggers a transactional email to the assignee (if preference is enabled).
- Email includes card title, board name, assigning user's name, and a deep link to the card.
- Users can toggle email notifications on/off via their profile preferences.
- Dispatch is asynchronous and does not block the assignment response.
- Credentials are stored in environment variables.
- No self-assignment email is sent.
- Email has a plain-text fallback.

## Technical Constraints

- Asynchronous dispatch — must not block the API response.
- Preference flag checked before every dispatch.
- Credentials in environment variables only.

## Files to Create

- `email.service` - provider integration and sendAssignmentNotification function
- Assignment email HTML + plain-text template
- `email_notifications_enabled` migration - add preference field to users table## Details

**Scope**: Transactional email provider integration, email dispatch service, assignment notification email template (card title, board name, actor, deep link to card), per-user email notification preference flag (on/off), and the hook into the card assignment handler.

**Out of Scope**: Board invite emails (owned by the member management sibling task), daily digest emails (deferred post-launch), due-date reminder emails (deferred), in-app notification creation (covered in the in-app notifications subtask), email provider account setup or DNS/SPF/DKIM configuration (infrastructure concern).

**Constraints**: Email dispatch must be non-blocking — send asynchronously so it does not delay the API response., Must respect the user's email notification preference before sending., Email must contain a functional deep link to the relevant card., Sensitive credentials (API keys) must be stored in environment variables, never hardcoded.

## Acceptance Criteria

- [ ] When a user is assigned to a card and has email notifications enabled, a transactional email is sent to their registered address containing the card title, board name, assigning user's name, and a direct link to the card.
- [ ] Users have a toggleable email notification preference (enabled by default); when disabled, no assignment emails are sent to that user.
- [ ] Email dispatch is performed asynchronously and does not block the assignment API response.
- [ ] Email credentials are configured via environment variables.
- [ ] No email is sent when the user assigning and the user being assigned are the same person.
- [ ] The email template renders correctly across major email clients (plain-text fallback included).

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

