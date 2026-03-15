# Research: Match Setup Presets

## Goal
Reduce the time required to start a match from ~2 minutes to <30 seconds by automating configuration.

## Current State
- Users manually select Home Team, Away Team.
- Users manually set half duration (25m default).
- Users manually configure stream themes and sponsor rotations.

---

## Option 1: Static Rule Templates
Hardcoded buttons for "KL (Korfbal League)", "Youth (4x10)", "Friendship Match".

### Pros
- **Zero Config**: Instantly sets duration, shot clock rules, and substitution limits.
- **Consistency**: Prevents human error in official matches.

### Cons
- **Inflexible**: Users can't add their own specific tournament variants.
- **Maintenance**: Rule changes require code updates.

---

## Option 2: "Favorite Matchups" Persistence
Save the configuration of the *last* match between two teams as a preset.

### Pros
- **Intelligent**: Remembers if you usually play 20m halves against a local rival.
- **Low Effort**: No new UI needed, just a "Last Time" button.

### Cons
- **Opaque**: User doesn't know exactly what is being loaded until they start.
- **Limited Scope**: Only helps with recurring matchups, not new tournaments.

---

## Option 3: User-Defined Presets (JSON/Local)
Allow users to name and save their own templates (e.g., "Saturday Youth Cup").

### Pros
- **Infinite Flexibility**: Supports any tournament format.
- **Professional**: Clubs can standardize their look across multiple teams.

### Cons
- **Implementation Time**: High. Requires a management UI and local storage logic.

---

## Technical Verdict
**Option 1 (Static Templates)** provides the fastest ROI, but **Option 3** is the most valuable for serious clubs.
