## General Use
This section covers the idea behind the weapon systems and the how it is intended to be used.
### Description
It is intended that weapons are implemented by attaching a GameObject with all of the weapon behaviour scripts attached to it on the player GameObject and enabling/disabling it when needed. This is to ensure maximum flexibility when implementing how weapons in-game work.

## Throwable Poker Cards
This section covers how throwable poker cards work.
### Scripts
**PlayerMain**
### Description
The throwable poker card weapon is made up of two scripts named _ThrowableCardController.cs_ and _ProjectileScript.cs_. _ThrowableCardController.cs_ is responsible for reading player input and when a the player presses a attack button (Mouse 1/2), making the actual weapon attack happen by instantiating poker card projectiles in the direction of the mouse. _ProjectileScript.cs_ is responsible for the behaviour of a single poker card projectile.
### Methods
_ThrowableCardController.cs_: <br>
**void TakeDamage(int damageAmount)** - Decreases the health value by _damageAmount_. <br>
<br>
_ProjectileScript.cs_:<br>
**void ModifyDamageMultiplicative(float damageCoefficient)** - Modifies the poker card's damage multiplicatively, e.g. if the base damage of a projectile is 10, and _damageCoefficient_ is 2, then the resulting final damage value would be 10 * 2 = 20. <br>
<br>
**void ModifyDamageAdditive(float damageValue)** - Modifies the poker card's damage additively, e.g. if the base damage of a projectile is 10, and _damageValue_ is 2, then the resulting final damage value would be 10 + 2 = 12. <br>
### Notes
Projectile damage is calculated by first adding the additive damage, then multiplying the resulting value by the multiplicative damage modifier, so calling both _ModifyDamageMultiplicative()_ and _ModifyDamageAdditive()_ in any order results in the following final damage value of _(baseDamage + additiveDamage) * multiplicativeDamage_.