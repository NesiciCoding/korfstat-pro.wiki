# Research Notes: Ref-Watch - Advanced Referee Analysis

Investigating the technical requirements for tracking and analyzing referee performance within KorfStat Pro.

## Goal
Provide a data-driven overview of officiating quality, consistency, and positioning during matches.

## Core Metrics to Track

### 1. Decision Accuracy (Observed vs. Actual)
- Compare calls made by the referee (logged by spotter) against "ground truth" (if available) or observer/jury assessments.
- **Data Points**: Call type (Foul, Travel, Restart), time, and location.

### 2. Physical Positioning & Heatmaps
- Track the referee's position on the court throughout the match.
- **Method**: Using the Wear OS watch's accelerometer/GPS (if outdoors) or UWB (Ultra-Wideband) for indoor positioning if future hardware allows.
- **Visual**: A court heatmap showing where the referee spends most of their time and where they were during key calls.

### 3. Decision Latency
- Measure the time between the physical event (e.g., a foul) and the referee's whistle/signal.
- **Accuracy**: Dependent on spotter reaction time or sync with video feeds.

### 4. Foul Consistency
- Analyze if the "threshold" for calling fouls is consistent throughout the match or between different quarters.
- **Trend Line**: Frequency of calls per period vs. match intensity/score.

## Technical Approach

### Wear OS Integration (Ref-Watch Sync)
- Use the existing Wear OS watch app to log the precise moment of a whistle/call.
- Sync these timestamps with the Match Tracker's event log.
- **Pros**: Direct haptic feedback for the ref when a spotter logs an event, allowing for "confirm/deny" signals from the wrist.

### Multi-Referee Support
- Distinct tracking for the primary referee and the assistant (linesman).
- Compare "overlap" areas where both officials had a clear view but only one (or neither) called a violation.

## Pros & Cons

| Feature | Pros | Cons |
|---------|------|------|
| **Position Tracking** | Identifies blind spots or poor positioning. | Requires hardware (Wear OS/sensors) for high accuracy. |
| **Accuracy Analysis** | Critical for professional development. | Subjective without multi-camera "Video Ref" (VAR) style review. |
| **Consistency Tracking** | Helps manage match tempo and fairness. | Requires high data density to be statistically significant. |

## Implementation Roadmap

### Phase 1: Event Log Augmentation
- Update the `MatchEvent` type to include `officialId` and `officialPosition` (x, y).
- Add "Referee Evaluation" fields to the post-match summary.

### Phase 2: Wear OS Telemetry
- Enhance the Wear OS app to stream accelerometer and heart rate data (to measure ref stress/fatigue vs. call quality).
- Implement a "Decision Timestamp" event triggered by the watch's physical buttons.

### Phase 3: Referee Dashboard
- Create a new "Ref-Watch" view in the Analysis section.
- Interactive court map showing decisions vs. positions.

## Advanced Workflow: The "Tally Hub"
- Link Ref-Watch data with the **Broadcaster Integration**.
- Automatically show a "Referee Spotlight" graphic when a contentious call is made, displaying the ref's current heart rate or decision-making stats on stream.
