# Player information UI
This section covers how the player information UI works.
### Description
The entirety of the player UI is contained in the _UserInterface_ prefab, with each specific part of the UI being a seperate gameObject rendered on a shared canvas.
## Health & Mana UI
### Relevant Scripts
_PlayerMain.cs_
### Description
Currently, the health and mana bars are implemented as Unity Sliders UI objects with the _minValue_ parameter set to 0 and _maxValue_ set to the maximum player health/mana, and the current value of both health and mana is updated by the _playerMain.cs_ script.
### Notes
See [Player mechanics#Health](https://github.com/AURUM-Interactive/RouletteJourney/wiki/Player-mechanics#health) for information about the health system.<br>
See [Player mechanics#Mana](https://github.com/AURUM-Interactive/RouletteJourney/wiki/Player-mechanics#mana) for information about the mana system.
## Poker chip counter
### Relevant Scripts
None.
### Description
The poker chip counter works by constantly checking the value of _ChipCount_ in the _PlayerMain.cs_ script applied on the Player character. As the player's chip count changes, the counter value changes to match.
### Notes
See [Player mechanics#Poker chip currency](https://github.com/AURUM-Interactive/RouletteJourney/wiki/Player-mechanics#poker-chip-currency) for information about the currency system.
# Damage Pop-ups
### Relevant Scripts
_DamagePopUpScript.cs_
### Description
Damage pop-ups should be instantiated by the gameObject dealing the damage, e.g. in the case of a card hitting the enemy, the card is responsible for instantiating the damage pop-up via it's own script. Usage is as follows: <br>
1. Instantiate damage pop-up prefab at the position needed by using the _Instatiate()_ method; <br>
2. Modify the text in the pop-up by getting the _TextMeshPro_ component on the damage pop-up and changing the text value.<br>