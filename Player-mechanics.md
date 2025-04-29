## Health
This section covers how the player health system works and how other scripts should interact with the _PlayerMain_ script in this regard.
### Scripts
**PlayerMain**
### Description
Health is tracked by a public integer in the _PlayerMain_ script. This variable is read-only and should not be changed directly by other scripts, if for example another script wants the player to take damage, it should call the _TakeDamage()_ method in the _PlayerMain_ script to lower the players health, thereby maintaining encapsulation. If player health reaches 0, the player dies - the health value is locked to 0 and health regeneration is disabled and the player loses control over their character (this is achieved by disabling the corresponding scripts for player movement ([Player Mechanics#Movement](https://github.com/AURUM-Interactive/RouletteJourney/wiki/Player-mechanics#movement)) and weapon use ([Weapon System](https://github.com/AURUM-Interactive/RouletteJourney/wiki/Weapon-System))).
### Methods
_PlayerMain_: **void TakeDamage(int damageAmount)** - Decreases the health value by _damageAmount_.
### Notes
Looking for the information about the health UI and how it works? See the [UI#player-health-mana-ui](https://github.com/AURUM-Interactive/RouletteJourney/wiki/UI#player-health-mana-ui).

## Mana
This section covers how the player mana system works and how other scripts should interact with the _PlayerMain_ script.
### Scripts
**PlayerMain**
### Description
Mana is tracked by a public integer in the _PlayerMain_ script. This value is intended to be used as a recharging "currency" for using weapons and their special abilities. Scripts that want to change this value may directly change the variable value _(subject to change in the future, should instead be handled by a setter or other method to maintain encapsulation)_.
### Notes
Looking for the information about the mana UI and how it works? See the [UI#player-health-mana-ui](https://github.com/AURUM-Interactive/RouletteJourney/wiki/UI#player-health-mana-ui).<br>
Looking for information about the weapon system? See [Weapon System](https://github.com/AURUM-Interactive/RouletteJourney/wiki/Weapon-System).

## Movement
This section covers how the player movement system works and how other scripts should interact with the _PlayerController_ script.
### Description
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse posuere erat ut purus accumsan, eget porta eros vulputate. Nunc posuere congue est, in luctus magna tincidunt sed. Nullam at nisi a sem tincidunt luctus. Etiam accumsan mauris vitae turpis condimentum pulvinar sed porta urna. Suspendisse consectetur magna ac dolor imperdiet, id imperdiet turpis aliquam. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Sed non blandit nisl. Etiam a ullamcorper sapien. Mauris iaculis nulla sem, vitae ultrices ex scelerisque quis. Pellentesque quis dictum quam. Integer at tellus vel nunc aliquet scelerisque. Etiam vitae dui purus.
### Notes
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
## Poker chip currency
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse posuere erat ut purus accumsan, eget porta eros vulputate. Nunc posuere congue est, in luctus magna tincidunt sed. Nullam at nisi a sem tincidunt luctus. Etiam accumsan mauris vitae turpis condimentum pulvinar sed porta urna. Suspendisse consectetur magna ac dolor imperdiet, id imperdiet turpis aliquam. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Sed non blandit nisl. Etiam a ullamcorper sapien. Mauris iaculis nulla sem, vitae ultrices ex scelerisque quis. Pellentesque quis dictum quam. Integer at tellus vel nunc aliquet scelerisque. Etiam vitae dui purus.