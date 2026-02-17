# AI Interactive Calls — Feature Documentation

**Prefix:** `webapp_`
**Version:** 1.0.0
**Status:** Complete
**Created:** 2026-02-17
**Extends:** `webapp_old_man_tamagotchi_documentation.md`

---

## 1. Overview

This feature replaces and augments static, pre-written text in the Old-Man Tamagotchi app with live AI-generated content via the Anthropic Claude API. Three parts of the app become AI-driven: random event generation (including stat effects), in-game old-man dialogue, and end-of-run obituary/victory text. All responses are streamed token-by-token for a typing effect.

### Motivation

The original app uses hardcoded snippet systems and fixed event definitions. AI-generated content makes each run feel unique: events are contextually appropriate to the old man's current condition, his dialogue reflects what is happening to him, and his obituary is a personalised narrative rather than assembled fragments.

---

## 2. Scope

### In Scope

- Anthropic Claude API integration (browser-side, streamed)
- AI-generated random events: narrative text AND stat effects
- AI-generated in-game dialogue (speech bubble, 4 triggers)
- AI-generated obituary and victory summary text
- Global AI call queue (sequential, no parallel AI calls)
- 5-second timeout for event-blocking AI calls
- Debounce on player-action dialogue triggers
- Silent skip on AI failure (no fallback, no user-facing error for dialogue/events)
- Structured JSON response format for events
- `ai.js` module containing all AI call logic
- Legacy snippet system retained in `obituary.js` (commented, marked legacy)

### Explicitly Out of Scope

- Backend proxy for the API key (key is hardcoded at build time)
- Caching or persisting AI-generated text to localStorage (structured data only is saved)
- Per-player configurable API keys or provider selection
- AI-generated sprite states or audio
- AI moderation or content filtering beyond the system prompt

---

## 3. Affected Systems (Changes to Existing Documentation)

The following sections of `webapp_old_man_tamagotchi_documentation.md` are superseded:

| Original Section | Change |
|-----------------|--------|
| §4.6 Random Events — event type table and examples | Replaced by AI-generated events (§4.6 below) |
| §4.9 Obituary Generation — snippet method | Replaced by AI-generated prose (§4.9 below) |
| §4.11 Win Sequence — victory summary method | Replaced by AI-generated prose |
| §7 Affected Systems — "No external APIs" | Superseded; Anthropic API is now used |
| §8 File Structure | `ai.js` added; `obituary.js` retained as legacy |
| §9 Decisions Log | New decisions appended (§9 below) |

New UI element added:

- **Speech bubble** — overlaid on the sprite, distinct from the event banner; displays AI-generated old-man dialogue

---

## 4. New Module: ai.js

All Anthropic API interaction is centralised in `ai.js`. No other file makes direct `fetch` calls to the Anthropic API.

### Responsibilities

- Hold the hardcoded API key constant
- Expose three public functions: `generateEvent()`, `generateDialogue()`, `generateObituary()`
- Manage the global AI call queue (one call at a time; new calls enqueue)
- Handle streaming responses and invoke a caller-supplied callback per token chunk
- Enforce the 5-second timeout for event calls
- On any failure (network error, non-200 response, timeout, malformed JSON), reject silently and return `null`

### API Configuration

```javascript
const ANTHROPIC_API_KEY = "sk-ant-..."; // hardcoded at build time
const ANTHROPIC_MODEL   = "claude-haiku-4-5"; // or current fast/cheap model
const ANTHROPIC_API_URL = "https://api.anthropic.com/v1/messages";
```

> **Note:** Calling the Anthropic API directly from a browser exposes the API key in client-side code. This is acceptable for this project (local/demo use), but should not be used in a publicly deployed app.

### Global Call Queue

```
Queue State:
- At most ONE AI call is active at any time
- New trigger → check if call active → if yes, enqueue → process when current finishes
- Queue is a simple FIFO array of { type, args, callbacks }
- Queue entries are processed in order; no priority system
```

### Streaming Protocol

All three call types use the Anthropic streaming API (`stream: true`). The caller supplies an `onToken(chunk)` callback that is invoked for each text chunk as it arrives. The caller also supplies an `onComplete(fullText)` callback invoked when the stream ends.

For event calls, `onComplete` receives the full JSON string for parsing. For dialogue and obituary calls, `onComplete` receives the complete narrative text.

---

## 5. Feature: AI-Generated Random Events

### 5.1 Overview

Random events are no longer selected from a fixed table. Instead, the AI generates both the narrative banner text and the stat effects (which stats change and by how much) based on the old man's current state.

### 5.2 Trigger

Same as before: probabilistic timer fires approximately every 3 in-game days (~3 real-world minutes) with random variance. The timer logic in `events.js` is unchanged. When the timer fires, instead of picking a hardcoded event, it calls `ai.generateEvent()`.

### 5.3 Blocking Behaviour

The game ticker **partially pauses** while the AI generates the event:

- Stat decay and age advancement stop
- Player actions are disabled
- The speech bubble (if displaying) is cleared
- A loading indicator is shown in the event banner: `"Something is happening..."`
- The ticker resumes immediately after the AI call resolves (success or failure)

**Timeout:** If the AI has not completed the event response within **5 seconds**, the call is abandoned, the event is silently skipped, and the ticker resumes.

### 5.4 Prompt Construction

```
System: You are the narrator of a darkly comedic elderly care simulation game.
        The player is caring for an old man named {name}, currently aged {age}.
        His current stats (0-100 scale, 0 = death):
          Hunger: {hunger}, Energy: {energy}, Health: {health},
          Mood: {mood}, Hygiene: {hygiene}, Medication: {medication}.

        Generate a random life event for {name}. It may be positive or negative.
        Vary the tone: some events are funny, some poignant, some alarming.

        Respond with ONLY valid JSON in this exact format:
        {
          "narrative": "<1-2 sentence event description, written as narrator>",
          "effects": {
            "<stat_name>": <integer delta, positive or negative>
          }
        }

        Rules:
        - stat_name must be one of: hunger, energy, health, mood, hygiene, medication
        - Include only stats that actually change (1 to 3 stats per event)
        - Delta values: negative events typically -10 to -30; positive +10 to +25
        - Do not include markdown, code fences, or any text outside the JSON object

User: Generate an event for {name}.
```

### 5.5 Response Parsing

```javascript
// After stream completes:
let parsed;
try {
  parsed = JSON.parse(fullText);
} catch (e) {
  return null; // triggers silent skip
}

// Validate structure
if (
  typeof parsed.narrative !== "string" ||
  typeof parsed.effects !== "object" ||
  Object.keys(parsed.effects).length === 0
) {
  return null; // triggers silent skip
}

// Validate stat names
const VALID_STATS = ["hunger","energy","health","mood","hygiene","medication"];
for (const key of Object.keys(parsed.effects)) {
  if (!VALID_STATS.includes(key)) return null;
  if (typeof parsed.effects[key] !== "number") return null;
}
```

**On `null` return:** The event is silently skipped. No banner is shown, no stat changes are applied, no entry is added to `eventHistory`. The ticker resumes normally.

### 5.6 Applying Effects

- Stat deltas are applied with the standard clamp: `Math.min(100, Math.max(0, stat + delta))`
- AI-generated events **can be lethal** — if a delta brings a stat to 0, death triggers as normal
- The narrative string is displayed in the event banner (replaces previous banner)
- The structured event data (stat deltas + narrative) is logged to `eventHistory`

### 5.7 localStorage Entry Format

```json
{
  "type": "ai_event",
  "timestamp": 1739814000000,
  "narrative": "Gerald tripped on the garden hose and took a nasty spill.",
  "effects": { "health": -25, "mood": -15 }
}
```

> **Note:** The narrative IS saved to `eventHistory` for use in obituary generation (the AI obituary call will receive this history). This contradicts the general rule of not saving AI text, but is an exception for obituary context. Player-facing history view regenerates text on demand.

---

## 6. Feature: AI-Generated In-Game Dialogue

### 6.1 Overview

The old man speaks in a speech bubble overlaid on his sprite. Dialogue is short (1 sentence), streamed, and contextual to the trigger that caused it. Dialogue never blocks the game.

### 6.2 Speech Bubble UI

- Positioned above or beside the sprite (implementation choice)
- Displays the AI-generated text as it streams in (token by token)
- Auto-hides after **8 seconds** from when the stream completes
- Cleared immediately when a new dialogue call begins streaming
- Cleared immediately when an event call begins (event takes priority)
- Does not overlap or replace the event banner

### 6.3 Dialogue Triggers

| Trigger | Condition | Debounce / Rate |
|---------|-----------|-----------------|
| Player action | Player clicks Feed, Rest, Medicate, Bathe, or Entertain | 2-second debounce — only the last action in a burst fires the call |
| Random event fires | Immediately after an AI event call completes and effects are applied | No debounce; fires once per event |
| Idle | Timer fires every ~3 real-world minutes (same cadence as event timer) | Separate timer; does not interfere with event timer |
| Stat critical | Any stat drops below 25 | Fires once per stat crossing the threshold; resets when stat rises above 25 again |

**Important:** All four triggers share the global AI call queue. If a dialogue call is queued but the queue already has an event call pending, the event call processes first.

### 6.4 Prompt Construction

```
System: You are an elderly man named {name}, aged {age}, in a virtual care game.
        You speak in short, grumpy, dry-humoured sentences — like a real old man.
        Respond with exactly ONE sentence. No more. Do not use quotation marks.

User: {trigger_description}
```

**Trigger description strings by trigger type:**

| Trigger | `trigger_description` |
|---------|----------------------|
| Player fed him | "The player just gave you food." |
| Player gave rest | "The player just helped you rest." |
| Player medicated | "The player just gave you your medication." |
| Player bathed | "The player just bathed you." |
| Player entertained | "The player just entertained you." |
| Event just fired | "Something just happened to you: {event_narrative}" |
| Idle | "You are just sitting there. Say something." |
| Stat critical: hunger | "You are extremely hungry." |
| Stat critical: energy | "You are exhausted." |
| Stat critical: health | "You are feeling very unwell." |
| Stat critical: mood | "You are in a terrible mood." |
| Stat critical: hygiene | "You smell terrible and feel filthy." |
| Stat critical: medication | "You haven't had your medication in a long time." |

### 6.5 Failure Handling

If the AI call fails or returns empty, the speech bubble simply does not appear for that trigger. No error is shown.

### 6.6 Dialogue Not Saved

Dialogue text is never saved to localStorage. It is ephemeral — exists only while displayed.

---

## 7. Feature: AI-Generated Obituary and Victory Text

### 7.1 Overview

At end of run (death or win), the AI generates the narrative text in place of the legacy snippet system. The AI receives the full structured run data and writes a personalised paragraph.

### 7.2 Trigger

Same triggers as before:
- Death: after death animation completes, before obituary screen is shown
- Win: after celebration animation, before victory screen is shown

The obituary screen displays a loading state ("Writing his story...") while the AI call is in progress.

### 7.3 Prompt Construction — Death

```
System: You are writing an obituary for an elderly man in a darkly comedic virtual pet game.
        Write in the style of a real (but slightly absurd) newspaper obituary.
        Length: 3-5 sentences. Tone: earnest but wry.

User: Name: {name}
      Age at death: {age}
      Cause of death: {cause_of_death_stat} stat reached zero
      Events during his life: {event_history_as_bullet_list}

      Write his obituary.
```

**`event_history_as_bullet_list`** format:
```
- Age 67: Grandkid visit (Mood +25)
- Age 69: Fall (Health -25, Mood -15)
- Age 71: Forgot meds (Medication -30)
...
```

### 7.4 Prompt Construction — Win

```
System: You are writing a victory summary for an elderly man who just turned 100 in a virtual pet game.
        Tone: warm, celebratory, with gentle humour.
        Length: 3-5 sentences.

User: Name: {name}
      He made it to age 100. Started at 65.
      Events during his life: {event_history_as_bullet_list}

      Write his centenarian celebration summary.
```

### 7.5 Streaming Display

The obituary/victory text streams into the obituary screen text area token by token. The "Play Again" button is shown but disabled until the stream completes, then enabled.

### 7.6 Failure Handling

If the AI call fails or times out (30-second timeout for obituary — no partial block):
- The obituary screen shows no narrative text (empty body)
- The name, age, and cause of death header are still shown from stored data
- "Play Again" is immediately enabled
- No error message is shown

### 7.7 Not Saved to localStorage

The generated obituary text is **not** saved. The run record in localStorage stores only structured data:

```json
{
  "name": "Harold",
  "startAge": 65,
  "deathAge": 78,
  "causeOfDeath": "medication",
  "result": "death",
  "eventHistory": [...],
  "runStartTimestamp": 1739800000000,
  "runEndTimestamp": 1739814000000
}
```

When the player views a past run from the history screen, the AI obituary is regenerated on demand using the stored `eventHistory`. The loading experience is the same (streaming into the text area).

---

## 8. Global AI Call Queue — Detailed Behaviour

```
Queue Rules:
1. At most ONE AI call is active (in-flight) at any time.
2. When a trigger fires:
   a. If queue is empty and no call active → start call immediately
   b. If a call is active → append to queue
3. When a call completes (success or failure) → dequeue next if present
4. Queue is a FIFO array; no priority reordering.
5. Queue has no maximum length (bounded by gameplay: events fire every 3 min,
   dialogue triggers are debounced, so queue depth is rarely > 2-3).

Practical implications:
- If an event fires while idle dialogue is streaming, event call queues.
- Idle dialogue completes → event call starts immediately.
- Player action dialogue during a pending event: dialogue queues behind the event.
- If player triggers many actions quickly (debounced at 2s), only 1 dialogue call
  is generated per burst, so queue depth from actions is at most 1.
```

---

## 9. Error Handling Additions

All new error paths follow the same principle: **fail silently, keep playing**.

| Scenario | Behaviour |
|----------|-----------|
| API key invalid / 401 | Call returns null → trigger silently skipped |
| Rate limit / 429 | Call returns null → trigger silently skipped |
| Network timeout (event) | After 5s → event skipped, ticker resumes |
| Network timeout (obituary) | After 30s → empty obituary body shown |
| Malformed JSON from event call | Parsed as null → event skipped |
| Invalid stat names in event JSON | Validated → null → event skipped |
| Speech bubble call fails | Bubble does not appear; no indication |
| Queue call fails mid-stream | Stream error → resolve as null → next queue item processed |

---

## 10. Edge Cases

### AI Event Kills the Old Man

AI-generated stat effects are applied as-is. If the AI assigns `"health": -90` and current health is 80, health goes to 0 and death triggers. This is intentional and consistent with the "no mercy" design philosophy.

### Stat Critical Dialogue — Threshold Crossing

The critical-stat dialogue fires once per crossing. Implementation:

```javascript
// Per stat, track whether we've fired the critical dialogue
const criticalFired = { hunger: false, energy: false, health: false,
                        mood: false, hygiene: false, medication: false };

// On each tick, after stat update:
for (const stat of STATS) {
  if (state.stats[stat] < 25 && !criticalFired[stat]) {
    criticalFired[stat] = true;
    queueDialogue(`stat_critical_${stat}`);
  } else if (state.stats[stat] >= 25) {
    criticalFired[stat] = false; // reset when recovered
  }
}
```

`criticalFired` is in-memory only (not persisted). On page reload, thresholds re-trigger if stats are still critical.

### Obituary Regeneration for Old Runs (Pre-AI)

If a player has runs saved before this feature was implemented, those run records exist in localStorage with no `eventHistory` (or a legacy format). When the player views such a run:

- The obituary regeneration call is made with whatever data is available
- If `eventHistory` is empty, the AI prompt includes "No notable events recorded."
- The AI generates a brief obituary based on name, age, and cause of death only

### AI Event Fires During Sleep

Same behaviour as hardcoded events: effects apply immediately, banner shown when player returns. The ticker pause for AI generation applies even during sleep — sleep stat restoration also pauses for the 5-second window.

### Player Closes Tab During AI Event Generation

The call is abandoned. On re-open, catch-up is calculated as before from `lastTickTimestamp`. The event that was being generated is lost. State is consistent because stat effects are only applied after the AI call resolves (which never happened).

### Multiple Critical Stats Simultaneously

If two stats cross the critical threshold in the same tick, two dialogue calls are queued. They process in order. The player sees two successive speech bubbles (first completes → second starts streaming).

---

## 11. Updated File Structure

```
index.html
style.css
game.js          — core game loop, stat logic, event timer, dialogue triggers
ui.js            — DOM rendering, stat bars, sprite state, speech bubble
events.js        — event timer logic; calls ai.generateEvent() instead of picking hardcoded event
obituary.js      — LEGACY: snippet library (commented out, marked "// LEGACY");
                   obituary screen rendering; calls ai.generateObituary()
storage.js       — localStorage read/write helpers (unchanged)
names.js         — list of old-man names (unchanged)
ai.js            — NEW: Anthropic API key, call queue, generateEvent(),
                         generateDialogue(), generateObituary(), streaming handler
```

---

## 12. Decisions Log

| Decision | Choice Made | Rationale |
|----------|-------------|-----------|
| AI provider | Anthropic Claude API | Specified by user; good JSON instruction-following |
| API key storage | Hardcoded at build time | No backend; accepted risk for demo/local use |
| Failure behaviour | Silent skip for all AI features | Game must remain playable; AI is enrichment, not core |
| AI event lethality | Yes, AI can define lethal stat effects | Consistent with "no mercy" design; adds unpredictability |
| Event response format | Structured JSON `{narrative, effects}` | Reliable parsing; stat effects must be machine-readable |
| Event timeout | 5 seconds | Short enough to avoid noticeably pausing gameplay |
| Obituary timeout | 30 seconds | Less time-sensitive; longer generation acceptable |
| Streaming | All calls streamed | Typing effect adds personality and perceived responsiveness |
| Global call queue | FIFO, one call at a time | Prevents API hammering; avoids race conditions in UI |
| Action dialogue debounce | 2 seconds | Prevents per-click API calls during rapid feeding |
| Idle dialogue cadence | ~3 min (same as event timer) | Consistent rhythm; separate timer so it doesn't conflict |
| Dialogue length | 1 sentence | Fits in speech bubble; old-man personality is terse |
| Event/obituary length | 1-2 sentences / 3-5 sentences | Proportional to UI space and narrative importance |
| Obituary saved | No — regenerated on demand | Avoids storing potentially large AI strings; run data sufficient |
| Event narrative saved | Yes — in eventHistory | Required for obituary context; exception to the no-save rule |
| Snippet system fate | Kept as legacy (commented) | Preserves reference; may be re-enabled if AI proves unreliable |
| ai.js module | Centralised AI module | Single point of change for API updates; clean separation |
| Dialogue not saved | Never persisted | Ephemeral by design; not needed for any downstream feature |
