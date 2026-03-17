# Research Notes: Advanced Player Profiles & Career Statistics

Investigating the depth of player data tracking and career-long performance visualization.

## Goal
Transform the "Player" model from a simple name/number into a rich, historical database of their Korfball journey.

## Core Data Points

### 1. Cumulative Statistics
- Totals across seasons: Goals, Assists, Fouls, Minutes played.
- Efficiently query large datasets to show "Career Highs".

### 2. Performance Trends
- Line graphs showing `Shooting %` and `Points Per Match` over years.
- Correlation between player age and defensive efficiency.

### 3. Achievement Badges
- Gamification: "Century Club" (100 Goals), "Clean Sheet" (No fouls in 5 games), "Clutch King".

### 4. Head-to-Head History
- See how Player X performs specifically against Defender Y from a rival club.

## Technical Approach

### 1. Relational Mapping
- Move to a structured DB (as part of the Cloud Sync project) where `Events` are linked to `PlayerID` rather than just player names.
- This allows for "name change" resilience and accurate historical tracking.

### 2. Data Visualization (Recharts / D3)
- Dedicated `PlayerProfile` view with interactive charts.
- Exportable "Player Resume" PDF for recruitment.

## Pros & Cons

| Feature | Pros | Cons |
|---------|------|------|
| **Gamification** | High engagement for youth players. | Potential distraction from team goals. |
| **Deep Trends** | Invaluable for coaching adjustments. | Requires high quality data over long periods. |
| **Career Export** | Useful for high-level recruitment. | Privacy concerns for under-age players. |

## Implementation Roadmap

### Phase 1: ID-Based Tracking
- Ensure all current match events use unique `UUIDs` for players.
- Retroactively link old match history where possible.

### Phase 2: Profile UI
- Build the "Player Details" page in the Club Manager.
- Add basic bar charts for season-over-season totals.

### Phase 3: AI Career Analysis
- Use Gemini to write a "Player Bio" or "Scouting Report Summary" based on their 3-year performance history.

## Advanced Workflow: Recruiting Portal
- Allow players to "Publicize" their profile.
- Scouts can search the KorfStat Pro network for players meeting specific criteria (e.g., "Shooting % > 25% over the last 10 games").
