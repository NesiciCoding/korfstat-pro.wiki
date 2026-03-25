# Bitfocus Companion Integration

KorfStat Pro can connect to **Bitfocus Companion** — a popular automation tool used in professional live production. This lets you control KorfStat Pro actions and display live match data on **hardware button boxes** (such as an Elgato Stream Deck).

---

## What is Bitfocus Companion?

Bitfocus Companion is a free software that acts as a bridge between your computer and hardware control surfaces. With it, you can:
- Assign physical buttons to actions in KorfStat Pro (e.g. press a button on your Stream Deck to trigger a "Goal" animation).
- Display live data (like the current score) directly on the buttons' screens.

Download it for free from [bitfocus.io/companion](https://bitfocus.io/companion).

---

## Accessing the Setup

1. Open **Settings** (gear icon).
2. Scroll to the **Integrations** section.
3. Click **"Bitfocus Companion / Button-Box"** → **"Configure →"**.

---

## Setup Guide (Step by Step)

### Step 1: Check Server Status
The status bar at the top shows whether the KorfStat Pro local server is running:
- ✅ **Server online** — you are ready to proceed.
- ❌ **Server offline** — make sure you started the app with `npm run dev:multi` (not just the frontend).

### Step 2: Install Bitfocus Companion
Download from [bitfocus.io/companion](https://bitfocus.io/companion) and install it on the **same computer** (or any computer on the same local network).

### Step 3: Add a "Generic HTTP" Connection in Companion
1. Open Companion's web interface (usually at `http://localhost:8888`).
2. Go to **Connections → Add**.
3. Search for **"Generic HTTP"** and add it.
4. Set the **Base URL** to the Server URL shown in the KorfStat Pro Companion setup panel (e.g. `http://192.168.1.10:3002`).
5. **Add Authentication (Choose one):**
   - **Most Reliable (Global):** Add the token directly to the end of the **Base URL**: `http://192.168.1.10:3002/korfstat`. This works with all buttons automatically, even if your module doesn't support headers.
   - **Standard:** Go to **Instance Configuration** and add a default header: `X-Companion-Token` = (the token shown in the panel).
   - **Per Button:** Add `?token=korfstat` to the end of an individual button's URI.

You can copy these values directly from the setup panel — each value has a copy button.

### Step 4: Import the KorfStat Profile
1. In the Companion setup panel, click **"Download Companion Profile"**.
2. In Companion, go to **Settings → Import/Export → Import** and select the downloaded file.
3. You will get a ready-made 15-button layout with common actions like Goal, Timeout, Start/Stop clock, and more.

### Step 5 (Optional): Set Up Push Variables
For **instant, zero-delay** live data on your button labels (like the current score always updating on a button):
1. In the setup panel, enter your **Companion URL** (e.g. `http://localhost:8888`).
2. Click **Save**.
3. KorfStat Pro will now push updated variables to Companion on every match event, with no polling delay.

### Test Without Hardware
In Companion, click the **Emulator** (grid icon) to see and click virtual buttons on screen. No physical Stream Deck required to test.

---

## Live Variables Reference

Once connected, these variables are available in Companion to display on button labels. The profile includes built-in triggers that automatically poll these every second (for scores/clocks) or every 10-60 seconds (for names/fouls).

| Variable | Description |
|---|---|
| `$(internal:custom_ks_home)` | Home team score (Current) |
| `$(internal:custom_ks_away)` | Away team score (Current) |
| `$(internal:custom_ks_match)` | Game clock in MM:SS format |
| `$(internal:custom_ks_shotclock)` | Shot clock seconds remaining |
| `$(internal:custom_ks_period)` | Current period number |
| `$(internal:custom_ks_name_home)` | Home team name |
| `$(internal:custom_ks_name_away)` | Away team name |
| `$(internal:custom_ks_fouls_home)` | Home team total fouls |
| `$(internal:custom_ks_fouls_away)` | Away team total fouls |
| `$(internal:custom_ks_running)` | Clock running status (1 = Yes, 0 = No) |
| `$(internal:custom_ks_last_event)` | Summary of the most recent match event |

---

## Advanced: Manual Variable Pushing

If you want to push a specific result from a custom API trigger to Companion (instead of relying on KorfStat's automatic match sync), you can use the Companion REST API directly.

### 1. Enable Configuration
Ensure you have set the **Companion URL** in the KorfStat Integrations panel (e.g., `http://192.168.1.50:8888`).

### API Endpoints (POST Actions)

All `POST` requests require the `Authorization: Bearer <token>` header. If managing multiple matches, include the `x-match-id` header to target a specific match.

### Match & Clock Control
- **`POST /api/companion/clock/toggle`**: Start or stop the game clock.
- **`POST /api/companion/clock/reset`**: Reset the game clock to the half duration.
- **`POST /api/companion/clock/adjust?delta=5`**: Adjust the clock by a number of seconds (e.g., `5` or `-5`).
- **`POST /api/companion/shotclock/reset`**: Reset the shot clock (typically to 25s).
- **`POST /api/companion/shotclock/adjust?delta=1`**: Adjust the shot clock by a number of seconds (e.g., `1` or `-1`).
- **`POST /api/companion/shotclock/override?seconds=14`**: Force the shot clock to a specific value (e.g., `14`).
- **`POST /api/companion/period/next`**: Advance to the next period/half.
- **`POST /api/companion/match/reset`**: Complete reset of the current match state (use with caution).

### Score & Match Events
- **`POST /api/companion/goal/:team`**: Register a goal for `home` or `away`.
- **`POST /api/companion/goal/:team/undo`**: Undo the last goal for the specified team.
- **`POST /api/companion/foul/:team`**: Register a team foul.
- **`POST /api/companion/timeout/:team`**: Register a timeout for the specified team.
- **`POST /api/companion/card/:team/:type`**: Register a card for a team. Types: `yellow`, `red`.
- **`POST /api/companion/goal/:team/:playerId`**: Register a goal for a specific player (from a slot).
- **`POST /api/companion/foul/:team/:playerId`**: Register a foul for a specific player (from a slot).

### Graphics Control
- **`POST /api/companion/graphics/:type`**: Trigger a specific stream graphic.
  - Valid types: `lineup`, `halftime`, `goal_celebration`, `stats`, `dismiss`.

### Advanced: Configuration & Manual Variable Pushing

#### Server Configuration
- **`POST /api/companion/configure`**: Update the Companion Push URL dynamically.
  - Body (JSON): `{"companionUrl": "http://192.168.1.50:8888"}`

#### Manual Variable Pushing (Internal)
If you need to push a custom value *to* a Companion variable from KorfStat:
- **Method**: `PUT`
- **Endpoint**: `http://<COMPANION_IP>:8888/api/1.0/custom-variables/custom_<VARIABLE_NAME>/current-value`
- **Body**: `"New Value"` (Must be a JSON-encoded string)

### 2. Companion API Endpoint
Companion (v3.0+) exposes a REST API for updating custom variables:
- **Method**: `PUT`
- **URL**: `http://<COMPANION_IP>:8888/api/1.0/custom-variables/custom_<VARIABLE_NAME>/current-value`
- **Body**: `"New Value"` (Must be a JSON-encoded string)

> [!NOTE]
> KorfStat variables are prefixed with `custom_ks_` in the official profile. To update the Home Score manually, you would push to `custom_ks_home`.

### 3. Automatic Sync
**KorfStat Pro already does this for you!** Every time a goal, foul, or clock event occurs, the server automatically transmits the updated state to Companion if the Push URL is configured. You only need this manual method if you are developing custom plugins or external scripts.

---

## Multi-Page Layout (v9)

The export `korfstat-pro-v9.companionconfig` generates a 7-page configuration:

1. **Main Control**: Score display, Start/Stop clock, and quick access to Goals/Fouls.
2. **Monitoring**: High-visibility status indicators for clocks and timeouts.
3. **Corrections**: Fine-grained clock adjustments (+/- 1m, +/- 1s) and Shot Clock overrides (25s, 14s).
4. **Home Goals (Tagging)**: Dynamic page listing all Home players to log a goal.
5. **Home Fouls (Tagging)**: Dynamic page listing all Home players to log a foul.
6. **Away Goals (Tagging)**: Dynamic page listing all Away players to log a goal.
7. **Away Fouls (Tagging)**: Dynamic page listing all Away players to log a foul.

### Player Tagging Workflow
When you press "Goal Home" on the Main Page, Companion jumps to **Page 4**. Clicking a player button there logs the goal via the API and automatically returns you to the **Main Page**.

---

## Scanning With QR Code

The setup panel displays a **QR code** you can scan from within Companion's mobile companion app or setup tool to automatically configure the connection URL and token.
