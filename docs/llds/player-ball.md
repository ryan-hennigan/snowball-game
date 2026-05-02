# Player (Ball)

## Context and Design Philosophy

The ball is the only object the player directly controls. It is the dependency root of the entire game: the Obstacle System reacts to its radius, the Camera tracks its position, Scoring reads its distance, and Audio responds to its collision events.

Ownership rule: `BallController` is the sole writer of `radius`, `velocity`, and `transform`. All other systems are read-only observers. This keeps the ball's state authoritative and testable in isolation.

## State

| Field | Type | Description |
|---|---|---|
| `radius` | `float` | Current ball size. Starts at `initialRadius` (1.0). Can increase via snow collection; can decrease via shrink-threshold obstacle collisions. No enforced floor below `initialRadius` — can shrink until a subsequent collision kills. |
| `forwardSpeed` | `float` | Derived: `baseSpeed * radius`. Exposed as read-only property. |
| `steerInput` | `float` | [-1, 1] written each frame by `BallInput`. |

## MonoBehaviour Structure

Two scripts on the Ball prefab:

**`BallController`** — owns the Rigidbody, applies velocity each `FixedUpdate`, exposes `radius`, `forwardSpeed`, `Grow()`, `Shrink()`, and `Reset()`. Does not read input directly.

**`BallInput`** — reads the New Input System `Steering` action, writes `steerInput` to `BallController` each frame. Separated so tests can drive `steerInput` directly without an input device.

**`BallCollisionHandler`** — reads `ObstacleData` on collision, fires `OnDeathTrigger` when kill conditions are met, fires `OnObstacleSmashed` when breakable. Lives on the same GameObject; separated from `BallController` to keep collision logic isolated.

## Steering and Movement

Applied in `FixedUpdate`:

```
steerSpeed         = Mathf.Max(minSteer, baseSteering / radius)
lateralVelocity    = steerInput * steerSpeed
forwardVelocity    = baseSpeed * radius
rb.velocity        = new Vector3(lateralVelocity, rb.velocity.y, forwardVelocity)
rb.angularVelocity = new Vector3(-forwardVelocity / radius, 0, 0)
```

`rb.velocity.y` is preserved each frame so Unity physics handles gravity, slopes, and bumps naturally. Forward and lateral are overridden; vertical is not.

**Tunable serialized fields on `BallController`:**

| Field | Default (suggested) | Effect |
|---|---|---|
| `baseSpeed` | 8.0 | Forward speed at radius 1.0 |
| `baseSteering` | 6.0 | Steering speed at radius 1.0 |
| `minSteer` | 0.5 | Floor — ball is always steerable |
| `initialRadius` | 1.0 | Starting size |

These are Inspector-tweakable for playtesting. No code changes required to tune feel.

## Growth and Shrink

### Growth
Snow patches carry a `SnowPatch` component with a `float growthAmount` field. On `OnTriggerEnter` (snow patch is a trigger collider), `SnowPatch` calls `BallController.Grow(growthAmount)`.

```csharp
public void Grow(float amount) {
    // amount must be > 0
    radius += amount;
    transform.localScale = Vector3.one * radius * 2f;
}
```

Growth is additive. No maximum radius — lane narrowing provides the natural cap.

### Shrink
Certain obstacles can reduce radius on collision instead of killing. `BallCollisionHandler` calls `BallController.Shrink(amount)` when a shrink-threshold collision occurs.

```csharp
public void Shrink(float amount) {
    // amount must be > 0; radius -= amount
    radius = Mathf.Max(0.01f, radius - amount);
    transform.localScale = Vector3.one * radius * 2f;
}
```

`Mathf.Max(0.01f, ...)` prevents radius reaching zero (which would cause divide-by-zero in the steering formula). A subsequent collision with an obstacle whose `breakThreshold > radius` will kill normally. `shrinkAmount` per obstacle is a tunable field on `ObstacleData` (see Obstacle System LLD); suggested default is `0.25` (25% of `initialRadius`).

## Collision and Death

`BallCollisionHandler` uses `OnCollisionEnter`. For each collision:

1. Get `ObstacleData` from the collided object. If absent, ignore (terrain, lane boundaries).
2. If `alwaysKills`: fire `OnDeathTrigger`.
3. Else if `radius < breakThreshold`: fire `OnDeathTrigger` — ball is too small to break it.
4. Else if `shrinkThreshold == 0` OR `radius >= shrinkThreshold`: fire `OnObstacleSmashed(obstacleData, collision)` — clean smash, no cost.
5. Else (`radius >= breakThreshold` AND `radius < shrinkThreshold`): fire `OnObstacleSmashed(obstacleData, collision)` AND call `BallController.Shrink(obstacleData.shrinkAmount)` — ball breaks the obstacle but pays a size cost.

**Threshold ordering invariant:** `breakThreshold <= shrinkThreshold` (when `shrinkThreshold > 0`). If `shrinkThreshold == 0`, the shrink zone is disabled — the obstacle is either smashable cleanly (`radius >= breakThreshold`) or lethal.

`GameManager` subscribes to `OnDeathTrigger` and drives the death sequence (freeze ball, show death screen, wait for input, call `Reset()`).

`BallCollisionHandler` holds a serialized `LayerMask collisionMask` field. The first line of `OnCollisionEnter` is an early-return guard:

```csharp
if (((1 << other.gameObject.layer) & collisionMask) == 0) return;
```

This filter is distinct from the **Physics Layer Collision Matrix** (Project Settings → Physics), which controls whether Unity generates collision/trigger events at all between two layers.

| Layer | `collisionMask` includes? | Collision Matrix (Ball↔Layer) | Reason |
|---|---|---|---|
| `Terrain` | No | Enabled | Ball rolls on terrain; `BallCollisionHandler` ignores those callbacks |
| `SnowPatch` | N/A — trigger collider; `OnCollisionEnter` never fires for it | **Enabled** | Ball↔SnowPatch must remain active so `OnTriggerEnter` fires for growth |
| `Obstacle` | **Yes** | Enabled | Death / smash / shrink evaluation |
| `NPC` | **Yes** | Enabled | Death / smash / shrink evaluation |
| `ObstacleDebris` | No | Enabled | Post-smash pieces must not re-trigger death |
| `Ball` | No | Disabled | Ball does not collide with itself |

## Reset

Called by `GameManager` at the start of each new run:

```csharp
public void Reset() {
    radius = initialRadius;
    transform.position = spawnPosition;
    transform.localScale = Vector3.one * initialRadius * 2f;
    rb.velocity = Vector3.zero;
    rb.angularVelocity = Vector3.zero;
}
```

`spawnPosition` is a serialized field set in the scene. All state is restored to initial values; no allocation occurs.

## Decisions & Alternatives

| Decision | Chosen | Alternatives Considered | Rationale |
|---|---|---|---|
| Physics driver | Rigidbody with direct velocity override | Kinematic controller; pure force/torque | Direct velocity gives tunable feel without fighting the physics solver. Pure torque steering produces floaty, hard-to-tune behavior. |
| Two scripts vs one | `BallController` + `BallInput` | Single `BallController` with input reads | Separation lets tests drive `steerInput` directly. Input device not required in test context. |
| Growth model | Additive `radius +=` | Multiplicative; discrete tiers | Additive is linear and predictable. Discrete tiers add a state machine with no design payoff. |
| Radius cap | None | Hard max radius | World lane-narrowing provides the natural cap. A code cap creates a confusing dead-zone where collecting snow has no effect. |
| Radius floor | `Mathf.Max(0.01f, ...)` in `Shrink()` | Hard zero; death at zero | Zero radius causes divide-by-zero in the steering formula. 0.01f is imperceptibly small and safely handled. Death comes from the next collision check, not from reaching a size floor. |
| Shrink model | Graduated: `breakThreshold` gates smash; `shrinkThreshold` gates cost-free smash. Between them: smash + shrink. Below `breakThreshold`: die. | Binary: smash or die only | Adds a survivable intermediate zone — ball breaks the obstacle but pays a size cost. Makes certain obstacles a risk-management decision rather than a pure hazard. `shrinkThreshold == 0` disables the zone for obstacles that are purely smash-or-die. |
| Death evaluation | `BallCollisionHandler` fires event; `GameManager` responds | `BallController` calls death directly | Keeps the ball component ignorant of game flow. `GameManager` is the right owner of "what happens on death." |
| Death freeze | `GameManager` disables `BallController` and `BallInput` components | `BallController` internal `isAlive` flag | Component disable stops `FixedUpdate`/`Update` automatically — no flag required in ball scripts. Keeps `BallController` ignorant of game flow. |
| `alwaysKills` smash reaction | Silent kill — no `OnObstacleSmashed` fires | Fire smash reaction then die | `alwaysKills` obstacles (buildings, boulders) are indestructible by design. Firing a smash reaction would imply the obstacle was broken, which contradicts the intent. |
| Roll animation | Set `rb.angularVelocity = (-forwardVelocity / radius, 0, 0)` each `FixedUpdate` | Natural physics spin; separate visual-only script | Direct velocity override suppresses natural angular velocity — physics won't generate roll spin on its own. Computing from `forwardVelocity / radius` is the rolling sphere formula and handles size changes automatically. |

## Open Questions & Future Decisions

### Resolved
1. ✅ Steering curve shape: inverse with floor (`Mathf.Max(minSteer, baseSteering / radius)`) — see HLD.
2. ✅ Physics engine: Unity Rigidbody — see HLD.
3. ✅ No automatic radius growth — see HLD.
4. ✅ Slope handling: flat-plane speed is acceptable. `rb.velocity.y` preserved; no slope-normal projection.
5. ✅ Graduated collision model: `radius < breakThreshold` → die; `breakThreshold <= radius < shrinkThreshold` → smash + shrink; `radius >= shrinkThreshold` → smash cleanly. `shrinkThreshold == 0` disables the shrink zone. Invariant: `breakThreshold <= shrinkThreshold`.
6. ✅ `initialRadius = 1.0`.

7. ✅ `shrinkAmount` suggested default: `0.25` on `ObstacleData`. Freely tunable per-prefab.
8. ✅ Layer mask: `BallCollisionHandler` uses an in-callback `LayerMask` guard (not the Physics Layer Collision Matrix). `Obstacle` and `NPC` included; `Terrain`, `ObstacleDebris`, and `Ball` excluded. `SnowPatch` is a trigger collider — `OnCollisionEnter` never fires for it; Ball↔SnowPatch must remain enabled in the Collision Matrix for `OnTriggerEnter` to fire.
9. ✅ Size indicator HUD: shape decision (numeric vs. fill bar) owned by the Scoring & UI LLD. `BallController.radius` is the read-only contract that LLD will consume.
10. ✅ Visual roll animation: `rb.angularVelocity = new Vector3(-forwardVelocity / radius, 0, 0)` set each `FixedUpdate` in `BallController`. Rolling sphere formula; handles size changes automatically.

### Deferred
_(none)_

## References

- `docs/high-level-design.md` — system context, steering curve decision, tech stack
- `game.md` — original design brief
