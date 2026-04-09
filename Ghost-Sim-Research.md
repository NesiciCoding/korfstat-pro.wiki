# Research Notes: Real-Time "Ghost" Team Simulation

Investigating the implementation of an AI-driven predictive engine to simulate match outcomes in real-time.

## Goal
Predict the final score and win probability by running thousands of simulated "ghost" matches based on live telemetry and historic performance.

## The "Ghost" Concept
A "Ghost" team is a statistical model of a team's current performance state. It accounts for:
- Historic shooting percentages (Zone-based).
- Momentum (recent goal frequency).
- Lineup +/- impact.
- Fatigue (time on court).

## Technical Approach

### 1. Monte Carlo Simulation
- Every 60 seconds (or after a goal), run 10,000 simulations of the remaining time.
- Uses a "next-event" probability model:
    - Probability of Player X taking a shot.
    - Probability of that shot being a GOAL (based on heatmap and defender pressure).
    - Probability of REBOUND/TURNOVER.

### 2. Momentum Weighting (Statistical)
- Detect scoring runs (3+ consecutive goals) and apply a short-term probability boost to the running team's shot conversion rate.
- Apply fatigue decay to shooting probability after 35+ minutes of match time.
- These weights are derived entirely from the recorded event data — no external model required.

### 3. Visualizations
- **Win Probability Graph**: Oscillating line chart throughout the match.
- **"The Ghost Line"**: A projected final score that updates in real-time.
- **Simulation Cloud**: A fuzzy visualization of potential final scores.

## Pros & Cons

| Feature | Pros | Cons |
|---------|------|------|
| **Win Probability** | Engaging for broadcasters/spectators. | Can be demoralizing for losing teams if too accurate. |
| **Predictive Insights** | Helps coaches make tactical subs. | Requires significant compute power for real-time updates. |
| **Historical Data** | Accurate modeling. | New players or teams have "cold start" inaccuracies. |

## Implementation Roadmap

### Phase 1: Statistical Model
- Develop the `PredictiveCore` in TypeScript.
- Define the probability matrices for different Korfball events.

### Phase 2: Simulation Hub
- Run simulations in a background Web Worker to prevent UI freezing.
- Expose the `WinProbability` value via the Live API.

### Phase 3: Broadcaster Graphics
- New Stream Overlay: "Prediction Box" showing win % and projected final score.
- Director Dashboard: "What-If" sliders (e.g., "What if I sub in Player X now?").

## Advanced Workflow: "Ghost Replay"
- After the match, show a replay of the match *if* a certain event had gone differently (e.g., "The Sliding Doors" moment).
- Compare the "Ghost" prediction with the actual reality to refine the AI model for future games.
