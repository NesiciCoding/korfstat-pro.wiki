# Research Notes: Training Session & Drill Tracker

Investigating the expansion of KorfStat Pro into training management and athlete performance monitoring.

## Goal
Allow coaches to log attendance, drill results, and long-term athlete development (LTAD) metrics beyond match days.

## Core Modules

### 1. Attendance Manager
- Simplified "Check-in" UI for players at the start of training.
- Historical view of attendance percentages vs. match performance.

### 2. Drill Library & Tracker
- Pre-defined Korfball drills (e.g., Shooting under pressure, 2-2 shuttle, Shuttle run).
- **Data Input**: Success/Failure rates (e.g., "Player A scored 8/10 on the mid-range drill").
- **Visuals**: Progression charts over weeks/months.

### 3. Training Load Monitoring
- Track "Rate of Perceived Exertion" (RPE) for each session.
- Integrate Wear OS data (Heart Rate, Distance Covered) during drills.

### 4. Player Growth Dashboard
- Radar charts for different skills: Shooting, Defending, Rebounding, Passing.
- Comparative view between players on the same roster.

## Technical Approach

### Database Schema Expansion
- New `TrainingSession` and `DrillResult` models.
- Relationship between `Player` and `DrillResult`.

### Match Setup Integration
- Allow "Training Mode" in the Match Tracker for scrimmage games.
- Tag events as "Training" so they don't skew official season statistics.

## Pros & Cons

| Feature | Pros | Cons |
|---------|------|------|
| **Drill Tracking** | Objective performance tracking. | Manual data entry can be tedious for coaches. |
| **Attendance** | Accountability for players. | Needs to be extremely fast/mobile-friendly (QR code check-in?). |
| **Skill Radar** | Visualizes player strengths/weaknesses. | Highly subjective scoring for "Defending" or "Passing". |

## Implementation Roadmap

### Phase 1: Roster Expansion
- Allow players to have "Training Stats" separate from "Match Stats".
- Create the "Training" tab in the Season Manager.

### Phase 2: Drill Input UI
- Build a specialized "Stopwatch & Counter" interface for drills.
- Allow rapid input for multiple players in a "carousel" format.

### Phase 3: Analytics Integration
- Add "Training vs. Match" correlation charts to the AI Scouting Report.
- "Is the shooting percentage from training carrying over to games?"

## Advanced Workflow: QR Code Check-in
- Players scan a QR code shown on the coach's tablet/laptop to mark themselves as "Present".
- Automatically starts a "Health Profile" sync from their mobile devices (HealthKit/Google Fit).