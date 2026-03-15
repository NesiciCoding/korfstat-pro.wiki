# Research: Enhanced Keyboard Shortcuts

## Goal
Improve the efficiency of live tracking by reducing the number of keypresses required for common event sequences.

## Current State
- `H` / `A`: Select active team.
- `G` / `M` / `K` / `P` / `R` / `F` / `O`: Trigger action and open player selection.
- `1` - `8`: Select player (indices 0-7).
- Context-aware menu handles the rest.

---

## Option 1: Double-Tap Macros (G-G, M-M)
Automatically assign the action to the most likely player (e.g., the last person who scored or the person in possession).

### Pros
- **Blazing Fast**: Reduces 2-3 steps to a single repeated key.
- **Low Cognitive Load**: Easy to remember.

### Cons
- **Prone to Error**: If the wrong player is guessed, requires an undo.
- **Ambiguity**: Hard to determine "active player" without a high-fidelity sensor system (which we don't have).

---

## Option 2: Chorded Shortcuts (Shift + Number)
Directly record a goal for a specific player without opening a menu (e.g., `Shift + 3` = Goal for Home Player 3).

### Pros
- **Atomic Actions**: One-shot recording.
- **High Precision**: No guessing logic involved.

### Cons
- **Muscle Memory Requirement**: Spotters need to keep track of player numbers mentally.
- **Keyboard Complexity**: Harder to perform on small laptops or with one hand.

---

## Option 3: Sequence Buffering (G-3-Enter)
Allow the user to type the full sequence at once without waiting for menus to animate.

### Pros
- **Natural Flow**: Follows how spotters think ("Goal, number three").
- **Reliable**: Standard pattern in professional broadcasting software.

### Cons
- **Visual Feedback Latency**: The recorded event might lag behind the typing speed on slow devices.
- **Conflict Risk**: Overlaps with existing single-key triggers if not carefully implemented.

---

## Technical Verdict
**Option 2 (Chorded Shortcuts)** is the most robust for high-stakes matches, while **Option 3 (Buffering)** offers the best "Power User" experience.
