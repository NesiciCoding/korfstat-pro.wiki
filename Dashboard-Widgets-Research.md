# Research Notes: Customizable Home Dashboard Widgets

Investigating the transition from a static Home screen to a modular, widget-based dashboard.

## Goal
Allow users (Coaches, Referees, Streamers) to customize their KorfStat Pro entry point based on their primary role.

## Widget Types

### 1. Active Match Widget
- Shows current clock and score if a match is running.
- One-click "Jump to Tracker".

### 2. Next Fixture Countdown
- Pulls data from the Season Manager.
- Displays roster readiness status.

### 3. Statistical Snapshots
- Mini-radar chart of the current season performance.
- "Top 5 Scorers" leaderboard.

### 4. Integration Status
- Quick toggles for OBS/vMix, Companion, and Wear OS sync.
- Real-time connectivity indicators.

### 5. AI Daily Insight
- A "Gemini Quote" or tactical tip based on recent team performance.

## Technical Approach

### 1. Grid Layout (React-Grid-Layout)
- Implement a draggable/resizable grid system.
- Save layout configuration to `localStorage`.

### 2. Widget API
- Create a standard `WidgetContainer` component.
- Each widget is a miniature React component that subscribes to specific `Context` providers (e.g., `MatchContext`, `SettingsContext`).

### 3. Default Layouts (Personas)
- **Coach**: Macros for analysis and roster management.
- **Official**: Focus on timer, rules, and match setup.
- **Streamer**: Focus on overlays and director controls.

## Pros & Cons

| Feature | Pros | Cons |
|---------|------|------|
| **Personalization** | Improves workflow efficiency. | UI can become cluttered if not managed. |
| **Pre-sets** | Low friction for new users. | Development overhead for the grid system. |
| **Real-time Data** | Dashboard stays "alive". | Potential performance impact from multiple subscriptions. |

## Implementation Roadmap

### Phase 1: Layout Engine
- Switch `HomeDashboard` to use a CSS Grid or Masonry layout.
- Implement "Edit Mode" (Move/Remove widgets).

### Phase 2: Widget Library (V1)
- Build the first 5 core widgets (Match, Stats, Setup, Quick-Start, Shortcuts).

### Phase 3: External Widgets
- Allow embedding of external data (e.g., Club Website RSS, Weather for match day).

## Advanced Workflow: The "Command Center"
- Sync the Dashboard layout between devices.
- A coach's dashboard on the laptop can trigger layout changes on the spotter's iPad automatically.
