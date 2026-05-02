# EARS Specs: Player (Ball)

LLD: `docs/llds/player-ball.md`

## BALL

### Properties

| ID | Status | Spec |
|---|---|---|
| BALL-001 | [ ] | The `BallController` shall expose `forwardSpeed` as a read-only property equal to `baseSpeed * radius`. |

### Movement

| ID | Status | Spec |
|---|---|---|
| BALL-002 | [ ] | While `BallController` is enabled, each `FixedUpdate`, the `BallController` shall compute `steerSpeed = Mathf.Max(minSteer, baseSteering / radius)`. |
| BALL-003 | [ ] | While `BallController` is enabled, each `FixedUpdate`, the `BallController` shall set `rb.velocity = new Vector3(steerInput * steerSpeed, rb.velocity.y, forwardSpeed)`. |
| BALL-004 | [ ] | While `BallController` is enabled, each `FixedUpdate`, the `BallController` shall set `rb.angularVelocity = new Vector3(-forwardSpeed / radius, 0, 0)`. |

### Growth

| ID | Status | Spec |
|---|---|---|
| BALL-005 | [ ] | When `BallController.Grow(amount)` is called, the `BallController` shall increase `radius` by `amount`. |
| BALL-006 | [ ] | When `BallController.Grow(amount)` is called, the `BallController` shall set `transform.localScale` to `Vector3.one * radius * 2f`. |

### Shrink

| ID | Status | Spec |
|---|---|---|
| BALL-007 | [ ] | When `BallController.Shrink(amount)` is called, the `BallController` shall set `radius` to `Mathf.Max(0.01f, radius - amount)`. |
| BALL-008 | [ ] | When `BallController.Shrink(amount)` is called, the `BallController` shall set `transform.localScale` to `Vector3.one * radius * 2f`. |

### Snow Collection

| ID | Status | Spec |
|---|---|---|
| BALL-009 | [ ] | When the ball's collider enters a `SnowPatch` trigger, the `SnowPatch` shall call `BallController.Grow(growthAmount)`. |

### Input

| ID | Status | Spec |
|---|---|---|
| BALL-010 | [ ] | While `BallInput` is enabled, each frame, `BallInput` shall read the `Steering` action value and write it to `BallController.steerInput`. |

### Collision Handling

| ID | Status | Spec |
|---|---|---|
| BALL-011 | [ ] | When `OnCollisionEnter` fires on `BallCollisionHandler` with an object whose layer is not in `collisionMask`, the `BallCollisionHandler` shall return without processing the collision. |
| BALL-012 | [ ] | When `OnCollisionEnter` fires on `BallCollisionHandler` with an object that has no `ObstacleData` component, the `BallCollisionHandler` shall return without processing the collision. |
| BALL-013 | [ ] | When `BallCollisionHandler` processes a collision and `ObstacleData.alwaysKills` is true, the `BallCollisionHandler` shall fire `OnDeathTrigger`. |
| BALL-014 | [ ] | When `BallCollisionHandler` processes a collision, `alwaysKills` is false, and `radius < ObstacleData.breakThreshold`, the `BallCollisionHandler` shall fire `OnDeathTrigger`. |
| BALL-015 | [ ] | When `BallCollisionHandler` processes a collision, `alwaysKills` is false, `radius >= ObstacleData.breakThreshold`, and (`ObstacleData.shrinkThreshold == 0` or `radius >= ObstacleData.shrinkThreshold`), the `BallCollisionHandler` shall fire `OnObstacleSmashed(obstacleData, collision)`. |
| BALL-016 | [ ] | When `BallCollisionHandler` processes a collision, `alwaysKills` is false, `radius >= ObstacleData.breakThreshold`, `ObstacleData.shrinkThreshold > 0`, and `radius < ObstacleData.shrinkThreshold`, the `BallCollisionHandler` shall fire `OnObstacleSmashed(obstacleData, collision)` and call `BallController.Shrink(ObstacleData.shrinkAmount)`. |

### Reset

| ID | Status | Spec |
|---|---|---|
| BALL-017 | [ ] | When `BallController.Reset()` is called, the `BallController` shall set `radius` to `initialRadius`. |
| BALL-018 | [ ] | When `BallController.Reset()` is called, the `BallController` shall set `transform.position` to `spawnPosition`. |
| BALL-019 | [ ] | When `BallController.Reset()` is called, the `BallController` shall set `transform.localScale` to `Vector3.one * initialRadius * 2f`. |
| BALL-020 | [ ] | When `BallController.Reset()` is called, the `BallController` shall set `rb.velocity` and `rb.angularVelocity` to `Vector3.zero`. |
