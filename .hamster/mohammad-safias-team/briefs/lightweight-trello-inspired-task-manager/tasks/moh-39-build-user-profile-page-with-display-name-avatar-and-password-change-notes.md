---
id: "fc1245c6-d6af-4850-a5de-b817a75e767f"
entity_type: "task"
entity_id: "7225bc8e-3ac6-41f2-b6e5-3eb82d0ca40a"
title: "Build user profile page with display name, avatar, and password change - Notes"
status: "todo"
priority: "medium"
display_id: "MOH-39"
parent_task_id: "1324dedc-52b5-488e-9b37-06accb0ff47f"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:45:39.7139+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Build the authenticated profile page where users can update their display name, avatar URL, and password.

## Implementation Approach

1. **ProfilePage component**: Fetch GET /users/me on mount, populate displayName and avatarUrl fields in a controlled form
2. **Profile info form**: Fields for displayName (text) and avatarUrl (URL input with basic format validation); Save button calls PATCH /users/me; show success toast or inline confirmation on 200 response
3. **Password change form**: Fields for currentPassword, newPassword, confirmNewPassword; client-side validation that newPassword === confirmNewPassword; on submit call PATCH /users/me/password; display API 400 error on currentPassword field if wrong
4. **Auth guard**: Wrap route in ProtectedRoute component
5. **Navigation**: Link to profile page from header/nav (e.g., user avatar dropdown)

## Acceptance Criteria

- Profile page loads and pre-populates current displayName and avatarUrl from GET /users/me
- Saving valid displayName or avatarUrl calls PATCH /users/me and shows success confirmation
- Invalid avatar URL shows client-side validation error before submission
- Password change with matching valid passwords calls PATCH /users/me/password and confirms success
- Mismatched new/confirm passwords show client-side error without submitting
- Wrong currentPassword surfaces the API 400 error inline
- Page redirects to /login if accessed without authentication

## Technical Constraints

- Uses ProtectedRoute wrapper from auth UI subtask
- Pre-populated from GET /users/me on mount
- Confirm password field validated client-side before API call
- No file upload — avatar is URL string only (MVP)

## Files to Create

- `client/src/pages/ProfilePage.tsx` — Full profile page with info and password sections
- `client/src/hooks/useProfile.ts` — Hook encapsulating GET and PATCH /users/me calls## Details

**Scope**: Profile page UI showing and editing displayName and avatarUrl via PATCH /users/me; password change section via PATCH /users/me/password; success and error feedback on save actions

**Out of Scope**: Avatar file upload (deferred per brief), account deletion, email change, notification preferences (those are Phase 6 features in sibling task), board/member management UI

**Constraints**: Page must be protected by the ProtectedRoute component from the auth UI subtask, Profile form should be pre-populated with current values from GET /users/me on mount, Password change section must include a confirm new password field with client-side match validation, Success and error states must be communicated clearly (inline message or toast)

## Acceptance Criteria

- [ ] Profile page loads the current user's displayName and avatarUrl from GET /users/me and pre-populates the form fields
- [ ] Saving a new displayName or avatarUrl calls PATCH /users/me and shows a success confirmation on completion
- [ ] Submitting an invalid avatar URL (non-URL string) shows a client-side validation error before submission
- [ ] Password change form with matching currentPassword and valid newPassword calls PATCH /users/me/password and confirms success
- [ ] Password change form with mismatched new/confirm password fields shows a client-side error without submitting
- [ ] Incorrect currentPassword surfaces the API's 400 error inline on the password section
- [ ] Page is inaccessible without authentication and redirects to /login

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 4 |

