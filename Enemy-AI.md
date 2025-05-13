# Enemy AI Documentation

## General Info About Enemy AI

In the game, enemies are controlled by a base (parent) script called `EnemyLogic` and their respective derived (child) scripts such as `MeleeEnemy`, `RangedEnemy`, and `SuicideEnemy`. The base class handles shared behaviors like movement, line-of-sight detection, and retreat logic, while each child script defines the specific behavior when engaging the player.

---

## Base Template

### Script Name: `EnemyLogic.cs`

**Purpose:**
Defines the common behavior for all enemy types, such as roaming, movement toward the player, retreating, and line-of-sight detection.

**Key Features:**

* **Movement System:**

  * Roams randomly when the player is not visible.
  * Approaches the player when visible and within engagement rules.
  * Retreats if the player is too close (`TryRetreat()`).
  * Handles animations via `AnimationMovement()`.

* **Detection:**

  * Uses raycasting to check for line-of-sight to the player (`UpdateLineOfSight()`).
  * Compares distance using `minDistanceToPlayer`.

* **Engagement Logic:**

  * Declared as an abstract method `EngageBehavior()` to be defined by child classes.

* **Retreating:**

  * Coroutine-based retreat system with directional variation (`RetreatAfterDelay()`).

* **Damage:**

  * Inflicts damage on the player through `DamagePlayer(int damage)`.

* **Physics and Collision:**

  * Uses Rigidbody2D for collision handling.
  * Stops movement upon continuous contact with the player.

---

## Suicide Enemy

### Script Name: `SuicideEnemy.cs`

**Description:**
Runs around the map and explodes upon contact with the player, dealing damage and destroying itself.

**Unique Traits:**

* Overrides `FixedUpdate()` to always roam.
* Disables active engagement behavior by overriding `EngageBehavior()` with no implementation.
* On collision with player:

  * Deals damage.
  * Triggers a destruction animation (popup message: *"Poof"*).
  * Destroys itself via coroutine (`DestroyAfterDelay()`).

---

## Melee Enemy

### Script Name: `MeleeEnemy.cs`

**Description:**
Closes distance to the player and delivers melee attacks when in range.

**Unique Traits:**

* Uses coroutine `MeleeAttackRoutine()` to:

  * Check player proximity and visibility.
  * Deal damage every `attackCooldown` seconds when close.
* Engages by:

  * Approaching if too far.
  * Standing idle when in the optimal range.

**Settings:**

* `damage`: Amount of damage dealt per hit.
* `attackCooldown`: Delay between each attack.

---

## Ranged Enemy

### Script Name: `RangedEnemy.cs`

**Description:**
Maintains distance and periodically shoots at the player when within sight.

**Unique Traits:**

* Uses coroutine `RangedAttackRoutine()` to:

  * Wait until within appropriate range and with line of sight.
  * Deal damage at intervals defined by `attackCooldown`.
  * Engagement logic mimics `MeleeEnemy`, but emphasizes attacking from afar.

**Settings:**

* `damage`: Amount of damage per ranged shot.
* `attackCooldown`: Delay between shots.
