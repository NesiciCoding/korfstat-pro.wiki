# Research Notes: Interactive Tactical Playbook

Investigating the expansion of the Strategy Planner into a full-scale, animatable tactical playbook.

## Goal
Enable coaches to design, save, and animate complex plays (attacking sequences, defensive rotations) for training and match preparation.

## Core Features

### 1. Multi-Step Animations
- Move player icons (Home/Away) through a timeline of "steps".
- Create "Tweened" transitions between positions.
- **Visuals**: Arrows for movement, dashed lines for passes, "screen" icons.

### 2. Play Library
- Save plays with names (e.g., "The Diamond Exit", "Backdoor Sweep").
- Categorize by situation (Start, Restart, Corner, Free Pass).

### 3. Live Overlay Mode
- Drag a saved play onto the **Match Tracker** or **Jury View** during a timeout.
- Show the "ideal" positioning vs. where the players actually were (linked to heatmap data).

### 4. Export to PDF/Video
- Export static diagrams of play steps.
- Export mini-GIFs or MP4s of the animation for distribution via WhatsApp/Team apps.

## Technical Approach

### 1. SVG Drawing Layer
- Enhance the current `StrategyPlanner` canvas with Konva.js or Fabric.js for object persistent state.
- Store coordinates as normalized values (0.0 to 1.0) for cross-device scaling.

### 2. Keyframe Animation
- Store an array of "States" for each play.
- Use GSAP or Framer Motion to animate the transition between states in the browser.

### 3. Tactical "Ghost" Overlay
- Link the **Shot Timeline** to the Playbook.
- "Show me all goals that successfully followed the 'Diamond Exit' play."

## Pros & Cons

| Feature | Pros | Cons |
|---------|------|------|
| **Animation** | Better visualization than static boards. | High complexity for UI controls (timeline editing). |
| **Save/Load** | Build a season-long playbook. | Data storage requirement for multiple plays. |
| **PDF Export** | Offline reference for players. | Animating SVGs to Video is technically challenging in-browser. |

## Implementation Roadmap

### Phase 1: Object Persistence
- Refactor Strategy Planner to use a document-based model (not just a bitmap drawing).
- "Undo/Redo" support for individual player movements.

### Phase 2: Play Library (Cloud/Local)
- Roster-specific menus to load saved designs.
- Integration with the AI Scouting Report (Suggesting plays against specific opponents).

### Phase 3: Animation Engine
- Timeline UI (Add Step, Remove Step, Play/Pause).
- Variable speed playback.

## Advanced Workflow: VR/AR View
- Use the coordinate data to generate a "3D View" of the play.
- Players put on a VR headset (or use their phones) to "walk through" the play in first-person perspective.
