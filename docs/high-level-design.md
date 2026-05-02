# High-Level Design: Snowball

## Problem

Arcade runners tend to reward twitch reflexes alone. Snowball adds a risk/reward growth axis — do you swerve for the snow patch and grow, or play it safe and stay nimble? That tension is missing from the genre and makes for richer moment-to-moment decisions.

## Approach

The player controls a snowball rolling downhill through a series of towns. Growth is the core mechanic: collecting snow patches increases size, which unlocks the ability to smash certain obstacles but makes steering sluggish. Difficulty escalates town-by-town. Score is pure distance — no meta-progression, no unlocks.

## Target Users

Casual arcade players who want a pick-up-and-play experience with a clear risk/reward loop. Players who enjoy Katamari Damacy's joyful chaos and want that energy in a short-session runner.

## Goals

- A single run lasts 2–5 minutes from spawn to death.
- The size/steering trade-off is legible to a new player within the first 30 seconds.
- Each town feels meaningfully harder than the last without feeling unfair.
- Smashing an obstacle with a large ball produces a satisfying ragdoll/scatter reaction every time.

## Non-Goals

- No meta-progression, unlocks, or persistent upgrades — every run is a clean slate.
- No multiplayer.
- No automatic size growth over time — size is earned, not given.
- No narrative or story mode.

## System Design

```
┌─────────────────────────────────────────────────────┐
│                     Game Loop                       │
│  Spawn → Roll → [Dodge / Collect / Smash] → Death   │
└──────────────────────┬──────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
  ┌──────────┐  ┌───────────┐  ┌──────────────┐
  │  Player  │  │  World /  │  │  Scoring &   │
  │ (Ball)   │  │  Towns    │  │  UI          │
  └──────────┘  └───────────┘  └──────────────┘
       │               │
       │  collision    │  spawns
       ▼               ▼
  ┌──────────┐  ┌───────────────┐
  │ Physics  │  │  Obstacles    │
  │ Engine   │  │  (static /    │
  │          │  │   moving)     │
  └──────────┘  └───────────────┘
```

**Major components:**

- **Player (Ball)** — position, `float radius`, velocity, steering input. Steering sensitivity curve: `Mathf.Max(minSteer, baseSteering / radius)`. Rigidbody with direct velocity control each frame.
- **World / Town Generator** — chunked procedural: 8–12 hand-authored prefab chunks per town, drawn from a pool and stitched ahead of the ball. Town transition = pool swap at distance checkpoint. Ball moves forward; chunks stream in and are recycled behind.
- **Obstacle System** — per-prefab `ObstacleData` component (`float breakThreshold`, `bool alwaysKills`). Collision handler evaluates against current radius. Smash reaction: physics debris scatter for all obstacles; simple 3–4 bone ragdoll for humanoid NPCs.
- **Camera** — manual spring follow: lerps toward `ball.position + offset` with configurable lag and a forward look-ahead. Height adjusts as radius grows.
- **Scoring & UI** — distance counter (uGUI + TextMeshPro), size indicator, death screen, local leaderboard. Scores persisted as `RunRecord { float distance, DateTime timestamp }` JSON at `Application.persistentDataPath`.
- **Audio** — Unity AudioMixer with three groups: Master, SFX, Music. `AudioManager` singleton; randomized pitch/clip per smash event.
- **Input** — Unity New Input System. Single `Steering` action bound to keyboard 1D axis composite and gamepad left stick X.

## Key Design Decisions

### Size-based steering degradation, not speed degradation
Larger balls roll *faster* (realistic), but steer *worse*. Speed increase is a reward; steering loss is the cost. Slowing the ball as it grows would feel punishing rather than interesting.

### No automatic growth
Growth requires deliberate collection. Automatic growth would remove the risk/reward decision and make size feel like a timer rather than a resource.

### Distance-only score
Kills the temptation to optimize for "smash combos." Every design decision that risks adding complexity to the score model is cut — the leaderboard should be unambiguous.

### Low-poly 3D art style
Fast to author, readable at speed, ages well. Consistent with the silly/comedic tone.

### Inverse steering curve with a floor
`steerSpeed = Mathf.Max(minSteer, baseSteering / radius)`. Never locks the player out entirely. Front-loaded degradation makes early growth decisions immediately consequential — the risk/reward tension is felt from the first snow patch.

### Chunked procedural over fully procedural
Fully procedural generation would fight the designed town-by-town difficulty curve. Hand-authored chunks per town give controlled escalation with replayability. Town transitions are a pool swap with no scene load.

### In-place run reset
No scene reload on death. Every system exposes a `Reset()` method. Instant restart preserves the "one more run" arcade impulse.

### Local leaderboard with portable data model
`RunRecord` JSON via `Application.persistentDataPath`. No backend dependency to ship. Data model is portable to Steam Leaderboards if added later.

## Success Metrics

- A new player understands the size/steering trade-off without a tutorial (playtesting: <2 min to comprehend unprompted).
- Median run length is 2–5 minutes (measured in playtesting).
- Town 6 (City) is reached by <20% of runs (difficulty ceiling).
- No obstacle death feels arbitrary — player attributes each death to their own choice.

## Tech Stack

| Concern | Choice |
|---|---|
| Engine | Unity 6.4 |
| Render pipeline | URP |
| Physics | Unity Rigidbody (direct velocity control) |
| Input | New Input System |
| UI | uGUI + TextMeshPro |
| Audio | Unity AudioMixer (Master / SFX / Music) |
| Persistence | JSON via `Application.persistentDataPath` |
| Platform | PC (Windows + Mac) |

## References

- `game.md` — original design brief
- Katamari Damacy (Namco, 2004) — tonal and growth-mechanic reference
