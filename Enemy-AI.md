# Enemy AI Documentation

## General Info About Enemy AI

In the game, enemies are controlled by a base (parent) script called `EnemyLogic` and their respective derived (child) scripts such as `MeleeEnemy`, `RangedEnemy`, and `SuicideEnemy`. The base class handles shared behaviors like movement, line-of-sight detection, and retreat logic, while each child script defines the specific behavior when engaging the player.

Additionally, enemies can be spawned using the `RandomEnemySpawner` system, which allows for weighted random selection of enemy types.

---

## Base Template

### Script Name: `EnemyLogic.cs`

**Purpose:**
Defines the common behavior for all enemy types, such as roaming, movement toward the player, retreating, and line-of-sight detection.

**Key Features:**

* **Movement System:**
  * Roams randomly when the player is not visible using `MoveAround()` and `Roam()`.
  * Approaches the player when visible and within engagement rules via `MoveTowardPlayer()`.
  * Retreats if the player is too close using `TryRetreat()` and `RetreatAfterDelay()` coroutine.
  * Handles animations via abstract `AnimationMovement()` method that must be implemented by child classes.

* **Detection:**
  * Uses raycasting to check for line-of-sight to the player (`UpdateLineOfSight()`).
  * Ignores specific layers defined in `RaycastShouldIgnore`.
  * Only considers player visible if they have health > 0.
  * Visualizes line-of-sight with debug rays (red when visible, white when blocked).

* **Engagement Logic:**
  * Abstract method `EngageBehavior()` must be defined by child classes.
  * Called during `FixedUpdate()` when `hasLineOfSight` is true.

* **Retreating System:**
  * Coroutine-based retreat with `reactionTime` delay before starting.
  * Calculates escape direction away from player with optional 45-degree variation.
  * Moves at `activeSpeed` for 0.7 seconds, then pauses before resuming normal behavior.
  * Prevents multiple simultaneous retreat coroutines.

* **Damage System:**
  * Inflicts damage on the player through `DamagePlayer(int damage)`.
  * Supports damage popup system via `DamagePopUp` GameObject.

* **Physics and Collision:**
  * Uses Rigidbody2D for physics interactions.
  * Prevents physics-based movement when colliding with player (`OnCollisionStay2D`).

**Key Settings:**
* `idleSpeed`: Movement speed when roaming (default: 0.5f)
* `activeSpeed`: Movement speed when engaging/retreating (default: 3f)
* `minDistanceToPlayer`: Minimum preferred distance from player (default: 3f)
* `reactionTime`: Delay before starting retreat (default: 0.5f)

---

## Suicide Enemy

### Script Name: `SuicideEnemy.cs`

**Description:**
A simple enemy that roams randomly and explodes upon contact with the player, dealing damage and destroying itself.

**Unique Traits:**
* **Simplified Behavior:**
  * Overrides `FixedUpdate()` to only call `Roam()` - ignores line-of-sight completely.
  * Disables active engagement by providing empty `EngageBehavior()` implementation.
  * No animation system (empty `AnimationMovement()` implementation).

* **Collision-Based Attack:**
  * Uses `OnCollisionEnter2D()` to detect player contact.
  * Immediately deals damage and triggers destruction sequence.
  * Resets movement timer for non-player collisions.

* **Death Animation:**
  * Uses `DestroyAfterDelay()` coroutine with 0.1-second delay.
  * Spawns damage popup with "Poof" text at destruction location.

**Settings:**
* `damage`: Amount of damage dealt on contact (default: 1)

---

## Melee Enemy

### Script Name: `MeleeEnemy.cs`

**Description:**
A close-combat enemy that approaches the player and delivers periodic melee attacks when in range.

**Unique Traits:**

* **Distance-Based Engagement:**
  * Moves toward player if beyond `minDistanceToPlayer + bufferZone`.
  * Stops and idles when within optimal attack range.

* **Continuous Attack System:**
  * Uses `MeleeAttackRoutine()` coroutine that runs continuously.
  * Waits until player is within 1.5f distance AND has line of sight.
  * Deals damage immediately when conditions are met.
  * Respects `attackCooldown` between attacks.

* **Directional Animation System:**
  * Implements comprehensive `AnimationMovement()` with 8-directional support.
  * Calculates movement angle and sets appropriate animator parameters.
  * Prioritizes horizontal movement (left/right) over vertical for angles.
  * Uses `MoveX` and `MoveY` animator parameters.

**Settings:**
* `damage`: Amount of damage dealt per attack (default: 1)
* `attackCooldown`: Delay between attacks in seconds (default: 1f)

---

## Ranged Enemy

### Script Name: `RangedEnemy.cs`

**Description:**
A sophisticated ranged attacker that maintains optimal distance and uses a charging laser beam system to attack the player.

**Unique Traits:**

* **Advanced Distance Management:**
  * Retreats when too close (< `minDistanceToPlayer - bufferZone`).
  * Approaches when too far (> `minDistanceToPlayer + bufferZone`).
  * Maintains optimal positioning for ranged attacks.
  * Prevents idle wandering during combat with timer manipulation.

* **Charging Laser System:**
  * Visual laser beam using LineRenderer component.
  * Progressive color transition from transparent to opaque red during charge.
  * `laserChargeTime` determines charge duration (default: 1f).
  * Beam starts slightly in front of enemy (`beamStartOffset`: 0.5f).
  * Can be cancelled if enemy moves or loses line of sight.

* **Smart Attack Logic:**
  * Only attacks when stationary, in range, with line of sight, and not retreating.
  * Cancels attacks automatically when conditions change.
  * Waits for full `attackCooldown` after successful attacks.

* **Enhanced Animation System:**
  * Context-aware animations based on movement state.
  * Uses `Idle` boolean parameter for state management.
  * Faces player when idle, shows movement direction when moving.
  * Simplified horizontal movement animations (vertical movements use left animation).

* **Robust Cleanup:**
  * Proper coroutine management with `OnDestroy()` cleanup.
  * Automatic laser visual cleanup when attacks are cancelled.

**Settings:**
* `damage`: Damage per laser attack (default: 1)
* `attackCooldown`: Time between attack attempts (default: 4f)
* `laserChargeTime`: Duration of charge-up phase (default: 1f)
* `beamStartOffset`: Distance from enemy center to beam start (default: 0.5f)
* `startColor`: Initial laser color (transparent red)
* `endColor`: Final laser color (opaque red)

**Required Components:**
* LineRenderer component for laser beam visualization

---

## Enemy Spawning System

### Script Name: `RandomEnemySpawner.cs`

**Description:**
A flexible spawning system that allows for weighted random selection of enemy types.

**Features:**

* **Weighted Selection:**
  * Each enemy prefab has an individual spawn chance (0-1 range).
  * Uses single random value compared against each option's spawn chance.
  * Multiple enemies can pass the chance check, creating varied spawn pools.

* **Fallback System:**
  * If no enemies pass their spawn chance, randomly selects from all available options.
  * Ensures at least one enemy always spawns.

* **Auto-Cleanup:**
  * Spawns enemy at spawner's position and rotation.
  * Automatically destroys the spawner GameObject after spawning.

**Usage:**
* Place spawner GameObject in scene at desired spawn location.
* Configure `enemyOptions` array with prefabs and their spawn chances.
* Spawner activates automatically on `Start()`.

**Settings:**
* `enemyOptions`: Array of `EnemySpawnOption` containing:
  * `prefab`: GameObject to spawn
  * `spawnChance`: Probability of selection (0-1 range)