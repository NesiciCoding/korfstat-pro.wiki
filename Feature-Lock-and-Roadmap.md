# Feature Lock and Roadmap

This document serves as a reference to lock in the **current mandated feature-set** of KorfStat Pro. These features are considered core to the application and must not be removed or broken during future development. It also outlines a **roadmap** for future features, prioritized by impact and implementation time.

## 🔒 Locked Feature-Set (Do Not Remove)

The following features are currently implemented and are critical to the operation of KorfStat Pro:

### Core Application & Management
- **Home Dashboard**: Central hub for accessing all features.
- **Match Setup & Management**: Ability to create and configure new matches.
- **Season Manager**: Grouping matches and statistics into seasons.
- **Club Manager**: Managing club details, teams, and player rosters.
- **Settings & Configuration**: App-wide configuration, including keyboard shortcuts.
- **Robust Auto-Save Engine**: Global persistence mechanism (10s interval) for settings and match setup drafts, ensuring no data loss on focus-loss or application restart. includes visual "Auto-saved" status indicators.
- **Tournament & Brackets**: Built-in support for double-elimination and group stages, featuring visual generation and PDF bracket exports.
- **Cloud Sync & Multi-Device**: Real-time synchronization across devices via Supabase and private cloud database (RLS secured).
- **Match IDs**: Support for multiple concurrent matches on a single server.
- **Multi-language Support (Dutch/English)**: Full UI localization for the core Korfball demo-graphic (NL/BE), integrated throughout the application and automated tests.
- **Global Navigation Framework**: Robust click-through traceability across all views, supported by a global 'Home' floater and persistent Settings/Shortcuts access. Verified 100% reachable.
- **Customizable Home Dashboard Widgets**: Modular CSS grid-based dashboard allowing users to add, remove, and arrange widgets for core controls, active session monitoring, and quick-access view links. Features native Drag and Drop reordering, multi-size resizing (1x1 to 2x2), and adaptive content display. Full Light/Dark mode support and normalized localization. Persistent across sessions via local storage.
- **Premium Landing Page**: A high-end, visually stunning public entry point featuring hero sections, recent match history discovery, and glassmorphic UI elements.
- **Automated FTP Deployment**: Integrated node-based deployment system (`npm run deploy`) for rapid production shipping.
- **Informational Static Pages**: Unified About, Privacy, Support, and API documentation for platform transparency and developer support.
- **Robust UUID Fallback Engine**: System-wide `generateUUID` utility ensuring 100% ID reliability even in insecure browser contexts (offline/local network IP access).
- **Match Connection Gateway**: Mandatory full-screen connection flow prioritizing active match discovery and preventing fragmented dashboard states.
- **Active Discovery Filtering**: Real-time backend management of the active matches list, automatically pruning finished games to maintain a clean connection UI.
- **Match Setup Presets & Overrides**: Pre-defined templates for standard matches (Standard IKF, etc.) with the ability to natively override durations and rules before kickoff.

### Live Tracking & Officiating
- **Match Tracker**: Real-time input of goals, fouls, substitutions, and timeouts.
- **Jury & Table Official View**: Dedicated view for the jury table.
- **Shot Clock View**: Standalone display for the shot clock.
- **Spotter View**: Simplified interface for spotters calling out events.
- **Undo/Redo System**: Robust system to undo the last recorded event in the Match Tracker.
- **Enhanced Keyboard Shortcuts**: Advanced chorded and buffered input system with a real-time Shortcut Overlay HUD for high-speed match tracking.
- **Voice-Spotting Implementation**: Integrated local speech-to-text allowing spotters to log goals, misses, and turnovers hands-free, featuring specialized Dutch/English keyword parsing.
- **Physical Testing Module (Beep-Test)**: Professional 20m Beep-Test tracker with real-time level monitoring, audio "beeps", voice announcements, and team results management.

### Broadcasting & Display
- **Live Stats View (Big Screen)**: Optimized for in-arena displays and spectators.
- **Livestream Statistics View**: Formatting stats for stream integration.
- **Stream Overlay**: Fully customizable graphics with gradients, team logos, and themes for OBS/Vmix.
- **Director Dashboard**: Control center for toggling stream graphics.
- **Sponsor Management**: Rotating banner system for stream overlays and live stats.
- **Sponsor Overlay & Graphic Rotation**: A management UI to upload sponsor banners that rotate on the Live Stats and Stream Overlay views, allowing clubs to monetize their matches.
- **Public Live-Ticker Widget**: Embeddable real-time match scores and clock for external club websites, featuring automatic Web Socket updates.
- **Match Day Program Generator (PDF)**: Automatically generate professional "Match Day Program" PDFs with rosters, season stats, and match previews for fans to print or download.
- **Spectator "Goal of the Match" Voting**: Interactive fan engagement system allowing spectators to vote for their favorite goal via mobile, with live results displayed on stream and big screens.
- **Match Templates / Quick-Start**: Ability to save and load "Favorite Matchups" with pre-filled rosters, themes, and stream settings to start a match in seconds.

### Analysis & Statistics
- **Statistics View**: Detailed breakdown of match statistics, including **Interactive Court Heatmaps** (Precise vs. Heatmap vs. Zone Efficiency).
- **Match Analysis (AI)**: Automated insights and match narratives using Google Gemini.
- **AI Scouting Report Generator**: Link Gemini to opponent match history to generate a structured "Smart Scout" PDF report with tactical personnel alerts.
- **Interactive Shot Timeline / Replay**: A scrubbable timeline on the Statistics View to visualize momentum, game flow, and animate chronological match replays.
- **Lineup Impact & +/- Analysis**: Automated tracking of 4-player combinations, featuring **2-Goal Zone Switching** and accurate +/- impact metrics.
- **Overall Statistics**: Aggregated stats across multiple seasons and matches.
- **Match History**: Log of past games with searchable events.
- **Strategy Planner (Interactive Tactical Playbook)**: Full-featured whiteboard for tactical planning, including saveable/animatable plays, frame-by-frame editing, and integrated Korfball field backgrounds. Center-post optimized for realistic drill planning.
- **Export/Share Match Reports**: Export finished match statistics to PDF, Excel, and JSON formats for external analysis.
- **Social Media Graphic Generator**: Rapid export tool to create 1080x1080 / 1080x1920 PNG graphics for sharing Final and Halftime scores online, featuring dynamic team logo branding.

### Integrations
- **Bitfocus Companion Integration**: Comprehensive multi-page (7-page) configuration export (v9) featuring **Zero-Config Slot-Based Tagging** (16 slots per team). Player names and IDs are dynamically synced via Companion variables, enabling match-persistent remote control without re-configuration.
- **Wear OS Integration**: Companion watch app for referees and officials. Supports direct Wi-Fi connection (configurable IP/port on the watch), bidirectional sync in write mode, and enhanced haptic comm signals — distinct patterns for timeouts, substitutions, shot clock, and game clock buzzes.
- **Live API Webhooks**: Push-to-Companion webhook system for real-time match state publishing.
- **Cross-Platform Build & Auto-Updater**: Automated release process for Windows, macOS, and Linux with integrated version checking and background updates.

### Quality Assurance & Testing
- **Comprehensive Test Suite**: Over 170+ automated Vitest cases covering core utilities, hooks, and UI components.
- **Mocked Ecosystem**: Robust service mocking for Supabase, fetch, and SyncService to allow high-fidelity UI testing.
- **Async Compliance**: 100% of tests are compliant with React 18 async rendering patterns (`async/await` and `findBy`), with zero `act()` warnings in the CI/CD pipeline.
- **Phase 13: Test Coverage Expansion (Finalized)**: Achieved >50% line coverage for core components and utilities.

---

## 🚀 Future Feature Roadmap

The following features have been drafted for future implementation, ordered by their potential **impact** and estimated **time to implement**.

### High Impact, Low/Medium Time to Implement (The "Quick Wins" - Completed)
- [x] **Match Setup Presets**
- [x] **Halftime/Post-Match Social Highlights**
- [x] **Interactive Tactical Playbook**
- [x] **Physical Testing Module**

### High Impact, High Time to Implement (Future Big Features)
These are game-changing features that require significant architectural work.

1. [x] **Cloud Sync / Multi-Device Database**: Implement a hybrid model (Local SQLite + Cloud Supabase) for cross-session/cross-device persistence. (Completed 2026-03-19)
2. **Automated Video Clipping (Highlight Generation)**
   - **Video Clipping & Broadcaster Integration**: Full-scale integration with OBS and vMix to automate highlight generation, scene changes, and broadcast graphics.
    - **Drafted Research**: [Video Clipping Integration](Video-Clipping-Integration.md)
    - **Impact**: Very High (Enables TV-quality automated production).
    - **Time**: High (Requires multi-protocol support and robust event-triggering logic).

3. **Advanced Player Profiles & Career Statistics**
   - **Description**: A dedicated section to see cumulative statistics across seasons, line graphs of shooting percentages, and personal bests.
   - **Drafted Research**: [Player Profiles Integration](Player-Profiles-Research.md)
   - **Impact**: High (Engaging for players and deep analysis for coaches).
   - **Time**: High (Complex database queries and new UI charts).

4. **Ref-Watch - Advanced Referee Analysis**
   - **Description**: Dedicated module for refereeing performance (Accuracy, Heatmaps, Consistency).
   - **Drafted Research**: [Referee Analysis](Referee-Analysis-Research.md)
   - **Impact**: High (Critical for league-level officiating improvement).
   - **Time**: High (Requires complex data modeling and heatmapping).

5. **Training Session & Drill Tracker**
   - **Description**: Logging training attendance, drill percentages, and fitness tests for comprehensive athlete monitoring.
   - **Drafted Research**: [Training & Drill Tracker](Training-Drill-Tracker-Research.md)
   - **Impact**: High (Extends KorfStat Pro into training management).
   - **Time**: High (Requires extensive database schema changes and UI).

6. **Real-Time "Ghost" Team Simulation**
   - **Description**: AI-driven "What-If" engine to simulate match outcomes based on current momentum and historic player performance.
   - **Drafted Research**: [Ghost Team Simulation](Ghost-Sim-Research.md)
   - **Impact**: Very High (Advanced coaching tool).
   - **Time**: Very High (Advanced LLM and statistical modeling required).