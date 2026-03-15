# Research Notes: AI Scouting Report Generator

Investigating the expansion of Gemini-powered analysis to provide "Smart Scout" opponent reports based on historical match data.

## Goal
Automatically generate a comprehensive "Scouting Report" PDF that identifies an opponent's patterns, top threats, and tactical weaknesses.

## 🤖 Current AI Capabilities
KorfStat Pro already uses Gemini 2.0 Flash for:
1. **Match Reports**: Post-match analysis of a single game.
2. **Strategy Reports**: Historical comparison between two teams.
3. **Live Commentary**: Real-time event descriptions.

## 🔍 The "Smart Scout" Concept
Unlike the current strategy report, the **Smart Scout** focuses on a deep dive into a *single opponent team* by analyzing their last N matches (regardless of who they played).

### Data Inputs for the AI
- **Shooting Heatmaps**: Where do they shoot from? (Near/Medium/Far/Penalty).
- **Player Efficiency**: Who are their high-volume scorers?
- **Foul Patterns**: Do they concede many penalties? Do they have "clumsy" defenders?
- **Momentum Analysis**: Do they start strong? Do they struggle in the second half?

## 🛠️ Technical Implementation

### Phase 1: Data Aggregation
We need a service to collect and summarize the last 3-5 matches for a specific team:
1. Fetch all matches where `Team X` participated.
2. Aggregate player-level stats (Total Goals, Shooting %, Fouls).
3. Aggregate team-level patterns (Goal distribution per half).
4. Summarize shot locations into a textual representation for the AI (e.g., "70% of goals from Near Post").

### Phase 2: Enhanced Prompt Engineering
The prompt for the AI Scouting Report should be more structured than the current strategy prompt:
```text
Analyze the following data for [Team Name] across their last 5 matches.
[Summary Data]

Provide a report containing:
1. EXECUTIVE SUMMARY: One paragraph on their style of play.
2. PERSONNEL ALERT: Top 3 players to mark closely.
3. SHOT MAP ANALYSIS: Their favorite scoring zones.
4. TACTICAL VULNERABILITY: How to exploit their weaknesses.
5. PREDICTED SCORE: Based on their current form.
```

### Phase 3: Export Capabilities
The Scouting Report should be exportable as a professional PDF, potentially including:
- AI-generated text.
- Visual charts (Shooting distribution).
- Roster list with "Scout Notes".

## 🚀 Comparison of Approaches

| Feature | Current Strategy Report | AI Scouting Report |
|---------|-------------------------|--------------------|
| **Scope** | Head-to-Head (Team A vs B) | Opponent Focus (Team B only) |
| **Data Source** | Direct Encounters | Last N Games (Any opponent) |
| **Visuals** | None (Text only) | Integrated Charts & Heatmap Summaries |
| **Output** | UI Display | PDF Export |

## 🚀 Implementation Roadmap

### Phase 1: Scouting Service
- Create `services/scoutingService.ts` to query indexing and normalization of multi-match data.

### Phase 2: Scout UI
- Add a "Scout Opponent" button in the `Club Manager` or `Match Setup`.
- Create a dedicated "Scouting Dashboard" to view the generated AI content.

### Phase 3: PDF Generation
- Integrate with `jspdf` or similar to generate the final report for coaching staff.
