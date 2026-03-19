# Research Notes: Cloud Sync / Multi-Device Database

Investigating the transition from local-only synchronization to a cloud-backed architecture for global accessibility.

## Goal
Enable users to access their club data, match history, and real-time statistics from any device, anywhere in the world.

## Current Architecture: Local WebSocket Sync
- **Mechanism**: Hub-and-spoke model where one device acts as the server (via `server/index.js`).
- **Pros**: Zero latency, works without internet.
- **Cons**: Limited to same local network, no persistent cross-session storage beyond `localStorage`.

## Proposed Architecture: Hybrid Cloud Sync
### 1. Persistent Storage (Supabase / Firebase)
- Use a managed PostgreSQL database (Supabase) for long-term storage of:
    - Roster data.
    - Season history.
    - Player career stats.
- **Sync Strategy**: Local-first with background sync. Changes are saved to IndexedDB/LocalStorage first, then pushed to the cloud when online.

### 2. Global Real-Time (Supabase Realtime / Ably)
- Replace or augment the local WebSocket server with a global message broker.
- **Scenario**: A spotter in the arena logs a goal; a coach at home sees it update on their dashboard immediately.

### 3. User Authentication
- Implement Auth (Email, Google, etc.) to gate club data.
- **Roles**: Owner (Club Admin), Editor (Coach/Official), Viewer (Fan/Scout).
- **Private Setup**: User-specific or Club-specific data isolation using RLS (Row Level Security).

### 4. Multiple Match IDs (Concurrent Matches)
- Support multiple "active" matches simultaneously.
- Enable different users (or even the same user) to track multiple games concurrently (e.g. at a tournament).
- Use Socket.io rooms to isolate real-time traffic per `matchId`.

## Pros & Cons

| Feature | Pros | Cons |
|---------|------|------|
| **Supabase** | SQL-based, easy Auth, Postgres power. | Requires internet connection. |
| **Local-First** | Works in poorly-connected sports halls. | Conflict resolution (CRDTs) is complex. |
| **Global Access** | Expands market to remote fans/scouts. | Increased latency compared to local LAN. |

## Implementation Roadmap

### Phase 1: Auth Integration
- Add Supabase Auth to the Login/Home screen.
- Create `User` profile mapping to `Club`.

### Phase 2: Database Migration
- Move `MatchHistory` and `Rosters` from JSON/LocalStorage to Supabase tables.
- Implement `SyncService` to handle offline queuing.

### Phase 3: Global Live-Ticker
- Switch the Public Live-Ticker widget to use Cloud-based real-time events.

## Advanced Workflow: Multi-Tenant Scouting
- Elite clubs can "subscribe" to other clubs' public data.
- Automatically aggregate league-wide stats for advanced scouting.

## New Requirements (Added 2026-03-19)
- **Concurrent Matches**: Refactor server state from a single `currentState` to a collection of active matches.
- **Match Scoping**: Ensure WebSocket events are only sent to clients tracking that specific match.
- **Secure Data Isolation**: Ensure that user-created matches are private by default and only shareable via explict permissions or "Public Ticker" mode.
