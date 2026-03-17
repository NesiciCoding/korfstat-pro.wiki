# Research Notes: Physical Testing Module

Investigating the integration of standardized fitness and agility testing within KorfStat Pro.

## Goal
Provide a centralized platform for logging and analyzing physical testing results (Beep-test, shuttle runs, sprints) to track player conditioning.

## Supported Tests

### 1. Beep-Test (Multi-Stage Fitness Test)
- Integrated audio sync within KorfStat Pro.
- Automated level/shuttle counting.
- Real-time VO2 Max estimation.

### 2. Shuttle Sprints (5-10-5)
- Multi-timer interface for split times.
- Integration with Wear OS for precise start/stop triggers.

### 3. Shooting under Fatigue
- Hybrid test: Perform a physical task (e.g., 20m sprint) followed immediately by 5 shots.
- Correlation tracking between heart rate (from watch) and shooting accuracy.

### 4. Vertical Jump & Reach
- Basic data entry for explosive power.

## Technical Approach

### 1. Precise Audio Engine
- Use the Web Audio API for latency-free "Beep" signals.
- Support for background playback on mobile devices.

### 2. Multi-Player Input
- "Grid View" for coaches to mark "Fails" (Player missed the line) for up to 30 players simultaneously.

### 3. History & Baselines
- Track "Personal Bests" (PB).
- Automatic ranking within the team for each test category.

## Pros & Cons

| Feature | Pros | Cons |
|---------|------|------|
| **In-app Audio** | No need for external MP3 players. | Audio synchronization between devices. |
| **Mass Logging** | Fast data entry for large squads. | High pressure on the coach to track many players. |
| **PB Tracking** | High motivation for players. | Needs clear "standardization" instructions to be valid. |

## Implementation Roadmap

### Phase 1: Timer Engine
- Build the `FitnessService` for audio and interval management.
- Create the "Beep Test" specialized view.

### Phase 2: Data Aggregation
- Link test results to the Player Profile.
- Visual "Conditioning" score on the Season Overview.

### Phase 3: Wear OS Telemetry
- Automatically start a "Fitness Workout" on the player's watch when the test begins.
- Capture Max HR during the test automatically.

## Advanced Workflow: Scouting Correlation
- Combine physical testing data with **Lineup Impact Analysis**.
- "Does Player X's defensive efficiency drop significantly when their Beep Test score is below level 10?"
