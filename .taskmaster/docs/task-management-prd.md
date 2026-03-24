<context>
# Overview

Task Management is a lightweight, Trello-inspired project management web application that enables teams to organize work visually using boards, columns, and task cards. It solves the problem of scattered task tracking by giving teams a single, intuitive workspace where work can be created, assigned, and moved through defined stages to completion.

**Target users:** Small-to-medium teams, freelancers, and individual power users who need collaborative task tracking without the overhead of enterprise tools.

**Value proposition:** Dead-simple board management with just enough structure — boards, columns, cards, members — and no more.

# Core Features

## 1. User Registration & Login
- Allows new users to create an account with email and password
- Supports session-based or JWT authentication
- Foundation for all personalized and collaborative features

## 2. User Profile
- Users can update their display name, avatar, and password
- Profile data surfaces across boards (assignee avatars, member lists)

## 3. Dashboard / Home
- Authenticated landing page showing all boards a user owns or belongs to
- Entry point for navigating to any board or creating a new one

## 4. Create Board
- Users can create a new board with a name, optional description, and color/background
- Boards represent a project or team workspace

## 5. Board Settings
- Board owner/admin can edit name, description, and visibility (private or shared)
- Soft-delete or archive a board without losing data

## 6. Member Management
- Invite users to a board by email address
- Assign roles: Owner, Admin, or Member
- Remove members from a board

## 7. Column / Status Management
- Create, rename, reorder (drag or arrow), and delete columns within a board
- Columns represent workflow stages (e.g. Backlog, In Progress, Done)
- Default columns provided on board creation

## 8. Create Task (Card)
- Add a card to any column with a title (required) and optional description
- Cards are the primary unit of work

## 9. Task Details
- Expandable detail view for each card including: description (rich text), due date, assignee(s), priority level, labels, and file attachments
- Changes are persisted immediately

## 10. Move Tasks
- Cards can be dragged and dropped between columns to reflect status changes
- Quick-move menu available as keyboard/accessibility fallback

## 11. Task Assignment
- Assign one or more board members to a card
- Assigned users receive a notification and the card displays their avatars

## 12. Labels & Filtering
- Color-coded labels can be created per board and applied to cards
- Board view can be filtered by label, assignee, or priority to reduce noise

## 13. Activity Log
- Every change to a card (status move, edit, comment, assignment) is logged with timestamp and actor
- Board-level log shows recent activity across all cards

## 14. Notifications
- In-app notifications for: being assigned a task, mentioned in a comment, approaching due dates
- Optional email digest (daily or immediate) configurable per user

## 15. Search
- Global search bar accessible from any screen
- Searches across board names, card titles, and descriptions
- Results scoped to boards the user is a member of

# User Experience

## User Personas

**Alex — Team Lead:** Manages 3–5 concurrent projects. Needs to quickly see what's blocked, reassign work, and track overall progress across boards.

**Sam — Individual Contributor:** Works from a single board daily. Needs to pick up the next task, update status, and log notes without interruption.

**Jordan — Stakeholder / Viewer:** Occasionally checks board progress. Needs read-only visibility without needing to learn the full tool.

## Key User Flows

1. **Onboarding:** Register → land on empty Dashboard → create first board → add columns → invite teammates
2. **Daily use:** Login → Dashboard → open board → view cards → move a card → open card detail → add a comment
3. **Task creation:** Open board → click "+ Add card" in a column → enter title → save → optionally open detail to fill in description, due date, assignee
4. **Collaboration:** Invite member → member receives email → member joins board → member gets assigned a card → member moves card to Done

## UI/UX Considerations

- Board view is the primary canvas: columns side by side, cards stacked vertically within each column
- Card creation should be one click, one keystroke to confirm — minimal friction
- Drag-and-drop is the primary interaction for moving cards; must feel responsive
- Mobile-responsive layout; touch drag support for cards
- Empty states guide new users (e.g. "Add your first column", "No tasks yet — create one")
</context>

<PRD>
# Technical Architecture

## System Components

- **Frontend:** Single-page application (React or Vue) with drag-and-drop support (react-beautiful-dnd or similar)
- **Backend API:** RESTful API (Node.js/Express or equivalent) serving JSON; WebSocket layer for real-time card movement and notifications
- **Database:** Relational DB (PostgreSQL) for structured data (users, boards, cards, members); Redis for session management and notification queuing
- **Auth:** JWT tokens with refresh token rotation; bcrypt password hashing
- **File Storage:** Object storage (S3-compatible) for card attachments
- **Email:** Transactional email service (SendGrid or Resend) for invites and notifications

## Data Models

**User:** id, email, password_hash, display_name, avatar_url, created_at

**Board:** id, name, description, color, visibility (private/team), owner_id, created_at, archived_at

**BoardMember:** id, board_id, user_id, role (owner/admin/member), joined_at

**Column:** id, board_id, name, position (order index), created_at

**Card:** id, column_id, board_id, title, description, priority (low/medium/high), due_date, position, created_by, created_at, updated_at

**CardAssignee:** id, card_id, user_id

**Label:** id, board_id, name, color

**CardLabel:** card_id, label_id

**Attachment:** id, card_id, file_url, file_name, uploaded_by, created_at

**ActivityLog:** id, board_id, card_id (nullable), actor_id, action_type, payload (JSON), created_at

**Notification:** id, user_id, type, reference_id, read, created_at

## APIs and Integrations

- `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `POST /auth/refresh`
- `GET/POST /boards`, `GET/PUT/DELETE /boards/:id`
- `POST /boards/:id/members`, `DELETE /boards/:id/members/:userId`
- `GET/POST /boards/:id/columns`, `PUT/DELETE /columns/:id`, `PUT /columns/:id/reorder`
- `GET/POST /boards/:id/cards`, `GET/PUT/DELETE /cards/:id`, `PUT /cards/:id/move`
- `GET/POST /boards/:id/labels`, `POST/DELETE /cards/:id/labels/:labelId`
- `GET /cards/:id/activity`, `GET /boards/:id/activity`
- `GET/PUT /notifications` (mark read), `GET /users/me`, `PUT /users/me`
- `POST /cards/:id/attachments`, `DELETE /attachments/:id`
- `GET /search?q=&boardId=`
- WebSocket channel: `board:{id}` for real-time column/card updates

## Infrastructure Requirements

- Containerized deployment (Docker + Docker Compose for local; Kubernetes or Railway/Render for prod)
- PostgreSQL with connection pooling (PgBouncer or built-in pool)
- Redis for sessions and WebSocket pub/sub
- CDN for static frontend assets
- S3-compatible bucket for attachments

# Development Roadmap

## Phase 1 — Foundation & Auth (MVP Core)
- Project scaffolding: monorepo structure, API server, database setup, migrations
- User registration and login (email/password, JWT)
- User profile read/update
- Secure route middleware

## Phase 2 — Boards & Members
- Create, list, view, update, archive boards
- Board visibility settings
- Invite members by email, assign roles
- Remove members

## Phase 3 — Columns & Cards (Board Canvas)
- Create, rename, reorder, delete columns
- Create cards within a column (title + description)
- Card list view on board canvas (read-only at this stage)
- Basic board UI with columns side by side

## Phase 4 — Card Interactions
- Drag-and-drop card movement between columns
- Card detail modal: description, due date, priority
- Task assignment (assign board members to a card)
- Card position persistence after move

## Phase 5 — Labels, Filtering & Search
- Create and manage board labels
- Apply/remove labels on cards
- Filter board view by label, assignee, priority
- Global search (board names, card titles, descriptions)

## Phase 6 — Activity, Notifications & Polish
- Activity log per card and per board
- In-app notifications (assignment, mention, due date)
- Email notifications (invite, assignment)
- Real-time updates via WebSocket (card moves, new cards)
- Empty states, loading states, error handling
- Mobile-responsive layout

# Logical Dependency Chain

1. **Auth system** must exist before anything else — every feature is user-scoped
2. **Board CRUD** depends on auth; establishes the primary data container
3. **Member management** depends on boards; unlocks collaboration
4. **Column management** depends on boards; creates the structure for cards
5. **Card creation** depends on columns; this is the first "usable" visible state
6. **Card detail & assignment** depends on cards and members
7. **Drag-and-drop move** depends on card creation and column structure
8. **Labels** depend on boards and cards
9. **Filtering** depends on labels, assignees (members), and card data
10. **Activity log** depends on cards, members, and all mutation operations
11. **Notifications** depend on activity log, assignments, and user preferences
12. **Search** depends on boards and cards being populated
13. **Real-time WebSocket** layered on top of existing REST operations (Phase 6)

**First usable frontend milestone:** Phases 1–3 complete → user can log in, create a board, add columns, and see cards.

# Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Drag-and-drop complexity on mobile | Use a well-maintained library (dnd-kit); test on touch devices early |
| Real-time sync conflicts (two users moving same card) | Optimistic UI with server reconciliation; last-write-wins for MVP |
| File upload storage costs | Limit attachment size (10MB); use lazy loading; defer feature to Phase 6 |
| Email deliverability for invites | Use a reputable transactional provider; verify SPF/DKIM early |
| Scope creep beyond Trello parity | Strictly enforce Phase 1–3 as MVP; defer advanced features (automations, time tracking) post-launch |
| Auth security (token leakage) | HttpOnly cookies for refresh tokens; short-lived access tokens (15 min) |

**MVP Definition:** A user can register, create a board, invite a teammate, add columns, create cards, assign them, and move them across columns. Everything in Phases 1–4 constitutes MVP.

# Appendix

## Out of Scope (Post-Launch)
- Workflow automations (e.g. "when card moves to Done, notify owner")
- Time tracking / story points
- Calendar view
- Gantt / timeline view
- Third-party integrations (Slack, GitHub, Jira)
- Guest (unauthenticated) board access
- Board templates

## Key References
- Trello product as UX baseline
- react-beautiful-dnd / dnd-kit for drag-and-drop implementation
- TaskMaster AI (the dev tool) for task generation from this PRD (`task-master parse-prd .taskmaster/docs/task-management-prd.md`)
</PRD>
