# Research Notes: Interactive Shot Timeline / Replay

Investigating the implementation of a "time-aware" shot map to visualize the flow and momentum of a match.

## Goal
Add a scrubbable timeline to the Statistics View, allowing coaches to see where and when shots were taken throughout the match duration.

## 📍 Current Shot Map Features
- **Precise Mode**: Single dots for every shot.
- **Heatmap Mode**: Density visualization.
- **Zone Efficiency**: Aggregate percentage per field zone (Post, Short, Mid, Long).

## ⏳ The "Temporal" Dimension
Currently, all shots for the entire match are displayed at once. This hides the "flow" of the game (e.g., "We dominated the post in the first 10 minutes, but were forced outside in the second half").

## 🛠️ Technical Implementation

### Phase 1: Range Filtering Logic
The `KorfballField` component needs to accept a `timeRange` prop:
```typescript
interface TimeRange {
  startSeconds: number;
  endSeconds: number;
}
```
The internal filtering logic will then only show events where `e.timestamp >= startSeconds && e.timestamp <= endSeconds`.

### Phase 2: Timeline UI Component
A specialized slider/scrubber component needs to be added to the `StatisticsView`:
- **Dual Range Slider**: Select a specific window (e.g., Minute 10 to Minute 20).
- **Play/Pause Button**: Animate the shots appearing chronologically.
- **Momentum Graph**: A small bar chart showing shot volume per 5-minute block, serving as the "background" for the slider.

### Phase 3: Selection Sync
When a user clicks a pin on the shot map, the timeline should auto-center on that event. Conversely, scrubbing the timeline should highlight the corresponding pins on the map (e.g., using a "glow" or "pulse" effect).

## 📊 Feature Comparison

| Feature | Standard Shot Map | Interactive Timeline |
|---------|-------------------|----------------------|
| **Data Shown** | Aggregate (All-time) | Time-bounded (Filtered) |
| **Analysis Focus** | Outcome (Success %) | Flow & Tactics (Momentum) |
| **Interactivity** | Static | Dynamic / Scrubbable |

## 🚀 Implementation Roadmap

### Phase 1: Component Refactor
- Update `KorfballField.tsx` to handle event filtering based on a passed time range.
- Optimize rendering for rapid updates during scrubbing.

### Phase 2: Scrubber UI
- Build a custom `TimelineScrubber` component with standard `min/max` range controls.
- Integrate with `StatisticsView.tsx`.

### Phase 3: Animation Engine
- Implement a "Replay Match" mode where shots appear on the map in real-time speed or accelerated speed (e.g., 20x).
