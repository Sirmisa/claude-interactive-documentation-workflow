# Old-Man Tamagotchi App — Feature Documentation

**Prefix:** `webapp_`
**Version:** 1.1.0
**Status:** Complete
**Created:** 2026-02-17
**Updated:** 2026-02-17 — added custom avatar types (§4.1, §4.7, §4.8, §4.10, §4.11, §4.12)

---

## 1. Overview

The old-man tamagotchi app is a **single-player, browser-based virtual pet simulator** where the player cares for a randomly assigned character — a child, an adult, or an old man — with the goal of keeping them alive and happy long enough to reach their milestone age. It is casual entertainment with no multiplayer, no combat, and no narrative story — purely a care and nurture game.

### Motivation

A humorous, nostalgic twist on the classic tamagotchi formula, updated for adult audiences who grew up with the original devices. The expanded avatar roster gives each run a different personality and age window, increasing replayability.

---

## 2. Scope

### In Scope
- Single-player web browser experience (no backend, no server)
- Three avatar types randomly assigned each run: **Child**, **Adult**, **Old Man**
- Each avatar has a distinct starting age, win age, and sprite color/style variant
- Virtual character with 6 decaying stats (same stats for all avatar types)
- Real-time stat decay and aging (time passes even while browser is closed)
- Player care actions: Feed, Rest, Medicate, Bathe, Entertain
- Random positive and negative events with mechanical and narrative effects
- Real-time day/night cycle with sleep mechanics
- Win condition: character reaches their milestone age (Child: 21, Adult: 65, Old Man: 100)
- Death condition: any stat reaches zero
- Post-run obituary generated from game history (pre-written snippets), tone adapted per avatar type
- Multiple runs with saved legacy/obituary history stored in browser
- Pixel art sprite with state-based animations and per-avatar color/style variants
- No audio

### Explicitly Out of Scope
- Multiplayer or social features
- Global leaderboard (local history only)
- Backend server or cloud saves
- Audio / music
- Complex narrative or RPG elements
- Difficulty scaling (constant throughout the run)

---

## 3. Process Flow

```
[First Visit]
     |
     v
[New Game Init]
  - Randomly assign avatar type: Child | Adult | Old Man
  - Assign random name from shared name list
  - Set starting age per avatar type (Child: 5, Adult: 30, Old Man: 65)
  - Initialize all stats to 100%
  - Store state in localStorage
     |
     v
[Main Game Loop] <----------------------------------------------+
  - Real-time ticker advances in-game time                      |
  - Stats decay on schedule                                     |
  - Sleep cycle enforced (in-game day/night)                    |
  - Random events fire on probabilistic timer                   |
  - Player sees stat bars, sprite, and current event banner     |
     |
     +--- [Player takes action] ---> [Stat restored] ----------->+
     |
     +--- [Random event fires] ---> [Stat modified, banner shown]->+
     |
     +--- [Old man sleeps] ---> [Energy restores during sleep] --->+
     |
     +--- [Stat hits 0] -----> [DEATH]
     |                              |
     |                              v
     |                        [Generate obituary from history]
     |                        [Show obituary screen]
     |                        [Save run to local history]
     |                        [Offer "Play Again"]
     |
     +--- [Age reaches win age] --> [WIN]   (Child: 21, Adult: 65, Old Man: 100)
                                    |
                                    v
                             [Celebration animation]
                             [Generate victory summary]
                             [Save run to local history]
                             [Offer "Play Again"]
```

**Decision Points:**
- Any stat → 0: triggers death path
- Age ≥ win age (21 / 65 / 100 depending on avatar type): triggers win path
- Sleep window active: restricts player interaction, restores Energy
- Event fires: displays banner, applies stat effect

---

## 4. Stage Details

### 4.1 Game Initialization

**Trigger:** Player starts a new game (first visit or after a completed run)

**Operations:**
1. Randomly assign an avatar type from: `child`, `adult`, `old_man` (equal probability, 1-in-3 each)
2. Randomly assign a name from the shared name list (e.g., Gerald, Harold, Norman, etc.) — same list for all avatar types
3. Set starting age per avatar type (see table below)
4. Initialize all 6 stats to **100** (max value)
5. Record `game_start_timestamp` in localStorage
6. Record initial state object in localStorage

**Avatar type reference:**

| `avatarType` | Starting Age | Win Age | Run Window |
|--------------|-------------|---------|------------|
| `child`      | 5           | 21      | 16 years   |
| `adult`      | 30          | 65      | 35 years   |
| `old_man`    | 65          | 100     | 35 years   |

**Output:** Fully initialized game state persisted to localStorage

**localStorage schema (initial):**
```json
{
  "currentRun": {
    "name": "Gerald",
    "avatarType": "old_man",
    "age": 65,
    "startTimestamp": 1739800000000,
    "lastTickTimestamp": 1739800000000,
    "stats": {
      "hunger": 100,
      "energy": 100,
      "health": 100,
      "mood": 100,
      "hygiene": 100,
      "medication": 100
    },
    "isSleeping": false,
    "lastEvent": null,
    "eventHistory": []
  },
  "runs": []
}
```

---

### 4.2 Real-Time Ticker

**Trigger:** Game loop runs continuously when browser tab is open

**Time model:**
- **1 real-world minute = 1 in-game day**
- **1 in-game hour = 2.5 real-world seconds** (60 seconds ÷ 24 hours)
- Old Man lifespan (65 → 100 = 35 in-game years = 12,775 in-game days) = ~12,775 real minutes ≈ **9 real-world days** per run
- Adult lifespan (30 → 65 = 35 in-game years) = same ~9 real-world days per run
- Child lifespan (5 → 21 = 16 in-game years = 5,840 in-game days) = ~5,840 real minutes ≈ **~4 real-world days** per run

**Operations on each tick (interval: every 1 real second):**
1. Calculate elapsed real-world time since `lastTickTimestamp`
2. Convert elapsed time to in-game days elapsed
3. Advance `age` accordingly
4. Apply stat decay proportional to elapsed in-game time (see §4.3)
5. Advance sleep cycle (see §4.5)
6. Update `lastTickTimestamp` to now
7. Persist updated state to localStorage
8. Re-render UI

**On tab re-open (catch-up):**
- When the player opens the browser, compute time elapsed since `lastTickTimestamp`
- Apply full catch-up in one batch: decay stats and advance age as if the ticker had been running
- Since all avatars age rapidly (1 min = 1 day), long absences will result in significant age advancement and potential death from stat decay
- No mercy mechanic — stats decay and death can occur while browser is closed

**Constraints:**
- Ticker interval: every 1,000ms (1 real second)
- State must be written to localStorage on every tick to support catch-up on re-open
- Age is stored as a decimal (e.g., 65.034) and displayed as a whole number

---

### 4.3 Stat Decay

**Stats and their behaviors:**

| Stat | Decays to 0 in (real time) | Death if 0? | Special rule |
|------|---------------------------|-------------|--------------|
| Hunger | ~30 minutes | Yes | — |
| Energy | ~30 minutes | Yes | Restored during sleep |
| Health | ~30 minutes | Yes | Also decays faster when Hygiene is low (see §4.3.1) |
| Mood | ~30 minutes | Yes | — |
| Hygiene | ~30 minutes | Yes | Also accelerates Health decay (see §4.3.1) |
| Medication | ~30 minutes | Yes | — |

**Decay rate:**
- Each stat decays from 100 to 0 in ~30 real-world minutes
- Decay rate: approximately **3.33 points per real-world minute** (100 ÷ 30)
- Per-second decay: ~0.0556 points/second
- Stats are stored as floats; UI displays rounded values

**Death rule:** Any single stat reaching **0** causes instant death. No warning state, no grace period.

**Stats are independent** — one stat's value does not affect another's decay rate, with one exception:

#### 4.3.1 Hygiene → Health Exception

- When `hygiene < 50` (below half), Health decays at **2× its normal rate**
- This is the only cross-stat interaction in the game
- Hygiene is otherwise independent

---

### 4.4 Player Actions

**Trigger:** Player clicks an action button in the UI

**Available actions:**

| Action | Stat Restored | Restore Amount | Notes |
|--------|--------------|----------------|-------|
| Feed | Hunger | +40 | — |
| Rest | Energy | +40 | Only available when not sleeping |
| Medicate | Health, Medication | +30 each | Restores both simultaneously |
| Bathe | Hygiene | +40 | — |
| Entertain | Mood | +40 | — |

**Constraints:**
- Stats are capped at 100 — actions cannot overfill a stat
- Actions are available at any time during waking hours
- No action cooldowns (can feed repeatedly)
- Actions are not available while the old man is sleeping, except "Wake Up" (see §4.5)

**Operation flow:**
1. Player clicks action button
2. Apply stat increase (capped at 100)
3. Log action to `eventHistory` with timestamp and stat delta
4. Persist to localStorage
5. Re-render stat bars and sprite

---

### 4.5 Sleep Cycle

**Model:** In-game day/night cycle tied to the accelerated time model (1 real minute = 1 in-game day)

**Sleep schedule (in-game time):**
- Old man sleeps for **8 in-game hours** per in-game day
- 8 in-game hours = **20 real-world seconds** (8/24 × 60 seconds)
- Wake hours = 16 in-game hours = **40 real-world seconds**
- Sleep/wake cycle repeats every **60 real-world seconds** (once per in-game day)

**Sleep window timing:**
- Sleep window begins at the equivalent of 10pm in-game time
- Sleep window lasts 20 real-world seconds
- Waking hours last the remaining 40 real-world seconds

**During sleep:**
- Energy stat restores at **2× the normal decay rate** (net: Energy increases)
- All other stats **continue to decay** at their normal rate
- Player **cannot** take normal actions (Feed, Bathe, etc.) during sleep
- Player **can** wake the old man early with a "Wake Up" action

**Waking the old man early:**
- Player clicks "Wake Up"
- Mood stat is penalized: **−20 Mood** (he's grumpy about being woken)
- Health stat is penalized: **−10 Health** (disrupted sleep is unhealthy)
- Sleep state ends immediately; normal waking hours resume

**Constraints:**
- Sleep cycle is deterministic and in-game-time-based, not wall-clock-based
- Sleep state is saved in localStorage (`isSleeping: true/false`)
- Catch-up on re-open must correctly compute sleep/wake state based on elapsed time

---

### 4.6 Random Events

**Trigger:** Probabilistic timer — a random event fires approximately **every 3 in-game days** (= every 3 real-world minutes), with some random variance

**Event types:**

| Type | Examples | Effect |
|------|----------|--------|
| Negative | Fall, illness flare-up, forgot meds | Reduces one or more stats by a set amount |
| Positive | Grandkid visit, good doctor news, nice nap | Increases one or more stats by a set amount |

**Specific example events:**

*Negative:*
- **Fall** → Health −25, Mood −15
- **Illness flare-up** → Health −30
- **Forgot meds** → Medication −30

*Positive:*
- **Grandkid visit** → Mood +25
- **Good doctor news** → Health +20, Mood +10
- **Nice nap** → Energy +20

**Event display:**
- Shown as a **notification banner** overlaid on the game UI
- Banner text includes narrative description (e.g., "Gerald took a bad fall. Health and mood took a hit.")
- Banner persists until **replaced by a newer event** — it does not auto-dismiss on a timer
- If multiple events fire while the player is away, only the **most recent event** is displayed; earlier events are not shown
- Events are logged to `eventHistory` in localStorage for use in the obituary

**Constraints:**
- Events can fire during sleep (stat effects apply; banner is shown when player returns)
- Events cannot kill the old man directly — they only reduce stats; death occurs only when a stat reaches 0 from any cause
- Positive events do not trigger from stat thresholds — purely random timer

---

### 4.7 Sprite and UI Rendering

**Sprite:**
- Pixel art character representing the current avatar
- All avatar types share the **same base sprite artwork** with a distinct color/style variant applied per type
- If a color variant for a specific avatar type has not been implemented, the sprite area is rendered **empty** (no fallback to another avatar's sprite)
- Sprite state is determined by the **lowest stat value** among all 6 stats — same tiers for all avatar types:

| Lowest Stat Value | Sprite State |
|------------------|--------------|
| 75–100 | Happy / healthy (default) |
| 50–74 | Neutral / slightly tired |
| 25–49 | Struggling (drooping, slow animation) |
| 1–24 | Critical (distressed, urgent animation) |
| 0 | Death animation (one-time, triggers death sequence) |

**Avatar color/style variants:**

| `avatarType` | Visual variant |
|-------------|----------------|
| `child`     | Distinct color palette applied to base sprite |
| `adult`     | Distinct color palette applied to base sprite |
| `old_man`   | Original sprite (no variant applied) |

**Stat bars:**
- 6 labeled progress bars, one per stat
- Labels: Hunger, Energy, Health, Mood, Hygiene, Medication
- Bar fill corresponds to stat value (0–100)
- Color coding (suggested): green > 50, yellow 25–50, red < 25

**Age display:**
- Shown as a whole number (floor of decimal age)
- Format: "Age: 72"

**Action buttons:**
- 5 buttons: Feed, Rest, Medicate, Bathe, Entertain
- Buttons are disabled during sleep (except "Wake Up" replaces them)

**Event banner:**
- Displayed above or below the sprite
- Persists until replaced by next event
- Contains event narrative text

---

### 4.8 Death Sequence

**Trigger:** Any stat reaches 0

**Operations:**
1. Stop the game ticker
2. Display death animation on sprite
3. Generate obituary (see §4.9) — tone is adapted per avatar type (same dark comedy voice, age-appropriate language)
4. Save completed run to localStorage `runs` array
5. Clear `currentRun` from localStorage
6. Show obituary screen with:
   - Character's name and age at death
   - Cause of death (which stat hit 0)
   - Generated narrative obituary text
   - Button: "Play Again"

---

### 4.9 Obituary Generation

**Trigger:** Death or win (see §4.11 for win variant)

**Method:** Pre-written story snippets assembled based on game history

**Snippet categories (examples):**
- Age milestones reached ("He made it to his 70th birthday...")
- Stat performance ("He always kept well-fed..." vs. "He struggled with his appetite...")
- Events experienced ("That fall in his 73rd year was rough...")
- Overall wellbeing average ("He lived a [contented / difficult / brief] life.")
- Cause of death ("In the end, it was his medication he couldn't keep up with.")

**Data available for snippet selection:**
- `name`, `age` at death
- `avatarType` — used to select the appropriate snippet set and age milestone references
- Which stat hit 0 (cause of death)
- `eventHistory` (all events that fired)
- Average stat values over lifespan (derived from event log)
- Milestones passed (birthdays, event types)

**Tone by avatar type:**

| `avatarType` | Obituary tone |
|-------------|---------------|
| `old_man`   | Darkly comic; classic elderly framing ("He lived a long, difficult life...") |
| `adult`     | Same dark comedy; adult-life framing ("She never quite made it to retirement...") |
| `child`     | Same dark comedy; age-appropriate framing, childhood milestones referenced |

**Output:** A paragraph of 3–5 sentences combining selected snippets.

**Constraints:**
- No external API calls — fully client-side
- Snippets are hardcoded in the JS application, with separate snippet sets per avatar type
- The obituary must always be grammatically coherent (snippets must be designed to compose cleanly)

---

### 4.10 Local Run History

**Storage:** localStorage `runs` array

**Each run record contains:**
```json
{
  "name": "Harold",
  "avatarType": "old_man",
  "startAge": 65,
  "deathAge": 78,
  "causeOfDeath": "medication",
  "obituary": "Harold lived a difficult life...",
  "result": "death",
  "runStartTimestamp": 1739800000000,
  "runEndTimestamp": 1739814000000
}
```

**Display:**
- Accessible from a "Legacy" or "History" section in the UI
- Shows list of past runs with name, age reached, and result (died/won)
- Player can click a run to read the full obituary

**Constraints:**
- Storage limit: no explicit cap defined — treat localStorage limits (~5MB) as the practical ceiling
- Runs are never deleted by the game (only lost if player clears browser storage)
- If storage is cleared, game treats it as a fresh start with no history

---

### 4.11 Win Sequence

**Trigger:** Character's age reaches the avatar-type win age (Child: 21, Adult: 65, Old Man: 100)

**Operations:**
1. Stop game ticker
2. Display celebration animation (sprite enters special "milestone" state)
3. Generate victory summary using obituary snippet system (positive framing, tone adapted per avatar type)
4. Save run to localStorage `runs` array with `result: "win"`
5. Show celebration screen with:
   - Character's name and age
   - Victory narrative text — Old Man uses "100th birthday" framing; Child and Adult use generic "made it to age X" framing
   - Button: "Play Again"

**Win text by avatar type:**

| `avatarType` | Win milestone text |
|-------------|-------------------|
| `old_man`   | "[Name] reached their 100th birthday!" (existing text) |
| `adult`     | "[Name] made it to age 65!" |
| `child`     | "[Name] made it to age 21!" |

---

### 4.12 Avatar Configuration Reference

This section is the single source of truth for all per-avatar constants.

| Property | `child` | `adult` | `old_man` |
|----------|---------|---------|-----------|
| Starting age | 5 | 30 | 65 |
| Win age | 21 | 65 | 100 |
| Run window (years) | 16 | 35 | 35 |
| Sprite variant | Color variant A | Color variant B | Original |
| Name list | Shared (same list) | Shared (same list) | Shared (same list) |
| Stat count | 6 | 6 | 6 |
| Decay rate | Same | Same | Same |
| Hygiene→Health exception | Yes | Yes | Yes |
| Event pool | Shared | Shared | Shared |
| Action labels | Unchanged | Unchanged | Unchanged |
| Sleep cycle | Unchanged | Unchanged | Unchanged |

**Assignment:** Avatar type is randomly assigned at game initialization, with equal 1-in-3 probability for each type. The player has no manual selection screen.

---

## 5. Error Handling

### localStorage Unavailable
- If `localStorage` is not accessible (e.g., private browsing with storage blocked), display a warning banner: "This game requires browser storage. Please enable cookies/storage to play."
- Game does not proceed without storage

### localStorage Full
- If localStorage throws a `QuotaExceededError` on write, display an error: "Storage full. Oldest run record will be removed."
- Remove the oldest run from `runs` array and retry the write
- If current run state cannot be saved, display a persistent warning

### Invalid/Corrupted State
- On load, validate the `currentRun` object structure
- If corrupted or missing required fields, discard and start a fresh game
- Log a console error for debugging

### Stat Value Out of Range
- Stats should always be clamped to [0, 100] — apply `Math.min(100, Math.max(0, value))` on every read and write
- If a stat somehow reads below 0 or above 100 from storage, clamp it silently

---

## 6. Edge Cases

### Player Abandons Game Mid-Run
- On re-open, catch-up is calculated from `lastTickTimestamp`
- If elapsed time is long enough that stats would have decayed to 0, the old man is considered dead
- Catch-up applies full decay; game shows death screen on re-open if applicable
- Age also advances during catch-up; the old man could theoretically age past 100 during absence — this is treated as a win (checked before death)

### Multiple Tabs Open
- Two browser tabs running the game simultaneously will both read/write localStorage
- This can cause race conditions and incorrect stat values
- **Decision:** This is not officially supported. No tab locking or conflict resolution is implemented. The game is designed for single-tab use.

### Events Firing During Sleep
- Random events can fire at any time, including during sleep windows
- Stat effects are applied immediately
- Banner is shown when player next interacts with the tab

### "Wake Up" Causing Death
- If the player wakes the old man early and the Mood penalty (−20) or Health penalty (−10) causes either stat to hit 0, death triggers immediately

### Run History Viewing During Active Game
- Player can view legacy history while a game is in progress
- The game ticker continues running in the background
- Viewing history does not pause the game

### Win Age Exceeded in Catch-Up
- If catch-up calculation results in age ≥ win age AND no stat reached 0 first, this is treated as a **win**
- Win age used is the avatar type's win age (Child: 21, Adult: 65, Old Man: 100)
- Age check is evaluated before death check in the catch-up sequence

### Existing Runs Without avatarType (Pre-Feature Saves)
- Run records saved before this feature existed will not have an `avatarType` field
- These runs are considered **incompatible** and are silently discarded on load
- The game treats the absence of valid runs as a fresh start with no history
- No migration or fallback is performed

### Stat Critical Threshold Reached Before Win Age
- A child or adult with stats near zero who also approaches their win age: death check takes precedence if a stat hits 0 before the win age is reached
- Win is only awarded if age ≥ win age **and** all stats are still > 0 at the moment of the check

---

## 7. Affected Systems

This is a **greenfield project** with no existing codebase. The only external dependency is the browser itself.

**Browser APIs used:**
- `localStorage` — game state and run history persistence
- `setInterval` — real-time ticker (1-second interval)
- `Date.now()` — timestamp for catch-up calculation

**No external APIs, no backend, no network calls.**

---

## 8. Technical Implementation Notes

### File Structure (Suggested)
```
index.html
style.css
game.js          — core game loop, stat logic, event system
ui.js            — DOM rendering, stat bars, sprite state
events.js        — random event definitions and firing logic
obituary.js      — snippet library and assembly logic
storage.js       — localStorage read/write helpers
names.js         — list of old-man names for random assignment
```

### State Management
- All game state lives in localStorage under a single structured key
- On every tick, the full state object is serialized and written
- On load, state is deserialized and validated before use
- `avatarType` is validated on load; if missing or not one of `child | adult | old_man`, the run is discarded and a new game starts

### Ticker Implementation
```javascript
// Pseudo-code
const TICK_INTERVAL_MS = 1000;
const REAL_MS_PER_INGAME_DAY = 60 * 1000; // 1 real minute = 1 in-game day
const DECAY_PER_MS = 100 / (30 * 60 * 1000); // 100 points in 30 real minutes

setInterval(() => {
  const now = Date.now();
  const elapsedMs = now - state.lastTickTimestamp;
  const inGameDaysElapsed = elapsedMs / REAL_MS_PER_INGAME_DAY;

  // Advance age
  state.age += inGameDaysElapsed / 365;

  // Decay stats
  for (const stat of STATS) {
    state.stats[stat] -= DECAY_PER_MS * elapsedMs;
    state.stats[stat] = Math.max(0, state.stats[stat]);
  }

  // Hygiene → Health exception
  if (state.stats.hygiene < 50) {
    state.stats.health -= DECAY_PER_MS * elapsedMs; // extra decay
    state.stats.health = Math.max(0, state.stats.health);
  }

  state.lastTickTimestamp = now;
  checkDeathOrWin(state);
  saveState(state);
  renderUI(state);
}, TICK_INTERVAL_MS);
```

---

## 9. Decisions Log

| Decision | Choice Made | Rationale |
|----------|-------------|-----------|
| Time scale | 1 real minute = 1 in-game day | Creates ~9-day run length; makes abandonment naturally fatal |
| Death trigger | Any single stat = 0 → instant death | Simple, clear, no grace period |
| Hygiene exception | Only Hygiene also affects Health decay | One cross-stat interaction for thematic flavor |
| Stat decay rate | 100 → 0 in ~30 real minutes | Requires check-ins throughout the day |
| Sleep cycle | 8 in-game hrs = 20 real seconds per 60-second day | Proportional to a realistic 8hr sleep |
| Obituary method | Pre-written snippets, no AI API | Keep fully client-side, no external dependencies |
| Event persistence | Only most recent event shown; older events discarded from display | Simplicity; full history still logged for obituary |
| Multiple tabs | Not supported, no conflict resolution | Out of scope for this game |
| Long absence | Full catch-up, death possible | Real-time simulation stays consistent |
| Starting age | 65 (retirement) | Thematically appropriate, creates meaningful 35-year window |
| Platform | Pure HTML5/CSS/JS, no framework | Greenfield, minimal complexity |
| Audio | None | Out of scope |
| Multiplayer | None | Out of scope |
| Save loss | Permanent — no recovery | Simpler implementation, browser storage is the only save |
| Avatar selection | Random per run (no player choice) | Adds surprise and replayability; avoids a selection UI screen |
| Avatar types | Child (5→21), Adult (30→65), Old Man (65→100) | Thematically distinct life stages; equal 35-year windows for adult/old man, shorter for child |
| Teen as separate type | Excluded — only Child, Adult, Old Man | Keeps roster simple; teen is covered thematically by the child/adult range |
| Gender for adults | Gender-neutral "Adult" type | Reduces avatar count; avoids unnecessary gender mechanics |
| Stats per avatar | Same 6 stats for all types | Uniform mechanics; no re-learning curve between runs |
| Decay rate per avatar | Same for all types | Consistent difficulty across avatar types |
| Event pool | Shared across all avatars | Simpler implementation; events are abstract enough to apply to any life stage |
| Name list | Shared across all avatars | Simple; names are flavour text, not avatar-specific |
| Sprite implementation | Same base sprite, color/style variant per avatar | Reduces art assets; single base sprite to maintain |
| Missing sprite variant | Render empty (no fallback) | Avoids confusing visual mismatch; highlights when a variant is missing |
| Obituary tone | Same dark comedy, age-appropriate language | Consistent voice; child/adult just reference different milestones |
| Win text | Old man keeps "100th birthday"; others use generic "made it to age X" | Old man text is iconic; generic fallback avoids designing bespoke text for each type |
| Pre-feature saves | Discarded silently (incompatible) | No migration complexity; `avatarType` is mandatory for correct behaviour |
| Run history display | No avatar type shown in history list | Keeps history view unchanged; avatar is internal context |
