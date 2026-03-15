# Research Notes: Advanced Analytics - Lineup Impact (+/- per 4-pack)

Investigating the technical requirements for tracking and analyzing the impact of specific player combinations (4-packs) on match outcomes in Korfball.

## Goal
Track the performance of specific 4-player lineups (packs) to identify the most effective combinations for each zone (Attack/Defense).

## 🛡️ Korfball Context
Korfball is unique because:
1. **8 Players on Field**: 4 per zone (2 Male, 2 Female usually).
2. **Zone Switching**: Every 2 goals scored (total), teams switch zones. Attackers become Defenders and vice versa.
3. **Substitutions**: Up to 8 subs per match. A sub changes a single player in a pack.

## 📊 The "+/-" Metric for Lineups
The Lineup Impact tracks the score difference while a specific group of 4 players is on the court together.

### Metrics to Track
- **Net Score**: (Goals For) - (Goals Against).
- **Time on Court**: Seconds/Minutes the pack was active.
- **Efficiency**: Net Score normalized per 40 minutes (standard match duration).
- **Points Per Possessions (PPP)**: Efficiency of the lineup in converting possessions.

## 🛠️ Technical Implementation

### Phase 1: Pack Identification
Currently, `MatchEvent` tracks substitutions. We can derive the active 4-player set by:
1. Starting with the starting lineup.
2. Applying `SUBSTITUTION` events in chronological order.
3. Grouping players by their current role (derived from `initialPosition` and the number of total goals scored, which determines zone switches).

> [!NOTE]
> Since players switch zones every 2 goals, we must track the "Global Goal Count" to know if a player is currently in the Attack or Defense pack.

### Phase 2: Possession & Goal Mapping
We need to map every `SHOT` (with `result: GOAL`) and `POSSESSION` change to the active packs.
- When a goal is scored, +1 is added to the Attack pack of the scoring team and -1 to the Defense pack of the conceding team.

### Phase 3: Data Structure Expansion
We might need to add a `LineupService` that processes the `events` array to generate:
```typescript
interface LineupStats {
  players: string[]; // 4 Player IDs
  minutes: number;
  goalsFor: number;
  goalsAgainst: number;
  plusMinus: number;
  plusMinusPer40: number;
}
```

## ⚖️ Comparison of Approaches

| Approach | implementation Complexity | Accuracy | Performance Impact |
|---------|-------------------------|----------|-------------------|
| **Real-time Engine** | High | High | Low (Calculated on event) |
| **Post-Match Processor** | Low | High | Medium (Calculated on view) |
| **Zone-Aware Tracking** | Very High | Maximum | Low |

### Recommended Approach: Post-Match Processor
Leverage the existing `events` log to "replay" the match and calculate lineup durations and scores. This avoids complex state management during the live tracking phase.

## 🚀 Implementation Roadmap

### Phase 1: Logic Engine
- Develop a utility function `calculateLineupStats(events: MatchEvent[])`.
- Correctly account for the "2-goal zone switch" rule.

### Phase 2: UI View
- Add a "Lineups" tab to the `StatisticsView`.
- Show a table of top-performing 4-packs.
- Visual indicator of player compatibility (who plays best with whom).

### Phase 3: Live Insights
- Show the "+/-" of the current lineup on the `MatchTracker` for the coach.
- Show "Suggested Subs" based on historical compatibility.
