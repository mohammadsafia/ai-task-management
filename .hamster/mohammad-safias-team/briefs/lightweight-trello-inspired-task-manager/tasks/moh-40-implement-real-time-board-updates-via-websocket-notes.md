---
id: "8a669de0-d474-4b01-b51f-483652c050d0"
entity_type: "task"
entity_id: "b6bcd09e-7210-4289-8266-2d7f19424a62"
title: "Implement real-time board updates via WebSocket - Notes"
status: "todo"
priority: "high"
display_id: "MOH-40"
parent_task_id: "54f45bc8-da60-42ab-9f5b-d637d23bc9d5"
brief_id: "d3ec664a-71b9-43c0-b7ab-6616d660c6af"
updated_at: "2026-03-25T12:45:45.637994+00:00"
synced_at: "2026-03-25T12:54:56Z"
---

## Summary

Set up a WebSocket server with board-scoped rooms and authenticated connections, and wire event emission into existing mutation handlers so all active board clients receive real-time updates.

## Implementation Approach

1. Install and configure a WebSocket library (Socket.IO recommended for room management and reconnection).
2. Attach the WebSocket server to the existing HTTP server instance.
3. Implement connection authentication middleware: validate JWT from handshake headers/query param; reject unauthenticated connections.
4. Define board room lifecycle: client emits `join_board` with `boardId` on opening a board; server validates membership and subscribes the socket to room `board:{boardId}`; client emits `leave_board` on unmount.
5. Emit targeted events from existing mutation handlers (post-persistence): `card:moved`, `card:created`, `card:updated`, `column:renamed`, `card:assigned`.
6. Build frontend WebSocket client (singleton): connect on auth, subscribe to active board room, dispatch incoming events to local state (e.g. update card position in column list).
7. Ensure the originating client's socket is excluded from its own broadcast (or frontend deduplicates) to avoid double-apply of optimistic updates.
8. Implement exponential-backoff reconnection on the frontend; re-fetch board state on reconnect to recover any missed events.

## Acceptance Criteria

- Card moves are broadcast and rendered on all other connected clients within ~1 second.
- New card creation is broadcast and rendered on connected clients in real time.
- Unauthenticated WebSocket connections are rejected at handshake.
- Clients join/leave board rooms correctly.
- Frontend reconnects automatically after disconnection.
- Column renames and card updates are broadcast and applied.
- Originating client does not double-apply its own broadcast.

## Technical Constraints

- JWT-authenticated handshake required.
- Board-scoped rooms — no global broadcast.
- Last-write-wins for MVP; no OT/CRDT.
- Frontend must handle disconnects gracefully.
- Events must carry sufficient payload for state updates without full refetch.

## Files to Create

- `websocket.server` - Socket.IO/ws server setup and auth middleware
- `websocket.rooms` - board room join/leave handlers and membership validation
- `websocket.events` - event emission helpers called from mutation handlers
- `useWebSocket` frontend hook/service - connection management and event dispatch
- `useBoardRealtimeSync` frontend hook - applies incoming WebSocket events to board state## Details

**Scope**: WebSocket server setup, board-scoped room/channel management, JWT-authenticated connection handshake, server-side event emission from card move/create/update and column mutation handlers, and frontend WebSocket client that subscribes to the active board's room and applies incoming events to local state.

**Out of Scope**: WebSocket delivery of notification events to the notification inbox (can be added as a follow-on), presence indicators (who is currently viewing the board), typing indicators, and optimistic UI rollback beyond last-write-wins semantics (all deferred post-launch).

**Constraints**: WebSocket connections must be authenticated — reject connections without a valid JWT., Broadcasts are board-scoped: events are emitted only to clients in the relevant board room., Last-write-wins conflict resolution for MVP — no CRDT or OT required., Frontend must gracefully handle disconnects and attempt reconnection without crashing the UI., WebSocket events should carry enough payload for the client to update state without a full board refetch.

## Acceptance Criteria

- [ ] When User A moves a card on a board, User B viewing the same board sees the card appear in the new column within 1 second without refreshing.
- [ ] When User A creates a new card, User B sees the card appear in the correct column in real time.
- [ ] WebSocket connections that do not present a valid JWT are rejected during the handshake.
- [ ] Clients join a board-scoped room on opening a board and leave the room on navigating away.
- [ ] The frontend reconnects automatically after a WebSocket connection drop and re-syncs board state.
- [ ] Column renames and card field updates (title, assignee, priority) are broadcast and applied on connected clients.
- [ ] Board mutations by the local user are NOT double-applied (the acting user's optimistic update is not overwritten by their own broadcast).

## Context

| Field | Value |
|-------|-------|
| category | development |
| complexity | 7 |

