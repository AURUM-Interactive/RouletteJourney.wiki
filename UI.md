# Player information UI
This section covers how the player information UI works.
### Description
The entirety of the player UI is contained in the _UserInterface_ prefab, with each specific part of the UI being a seperate gameObject rendered on a shared canvas.
## Health & Mana UI
### Scripts
None.
### Description
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse posuere erat ut purus accumsan, eget porta eros vulputate. Nunc posuere congue est, in luctus magna tincidunt sed. Nullam at nisi a sem tincidunt luctus. Etiam accumsan mauris vitae turpis condimentum pulvinar sed porta urna. Suspendisse consectetur magna ac dolor imperdiet, id imperdiet turpis aliquam. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Sed non blandit nisl. Etiam a ullamcorper sapien. Mauris iaculis nulla sem, vitae ultrices ex scelerisque quis. Pellentesque quis dictum quam. Integer at tellus vel nunc aliquet scelerisque. Etiam vitae dui purus.
### Notes
See [Player mechanics#Health](https://github.com/AURUM-Interactive/RouletteJourney/wiki/Player-mechanics#health) for information about the health system.<br>
See [Player mechanics#Mana](https://github.com/AURUM-Interactive/RouletteJourney/wiki/Player-mechanics#mana) for information about the mana system.
## Poker chip counter
### Scripts
None.
### Description
The poker chip counter works by constantly checking the value of _ChipCount_ in the _PlayerMain.cs_ script applied on the Player character. As the player's chip count changes, the counter value changes to match.
### Notes
See [Player mechanics#Poker chip currency](https://github.com/AURUM-Interactive/RouletteJourney/wiki/Player-mechanics#poker-chip-currency) for information about the currency system.
# Damage Pop-ups
### Scripts
_DamagePopUpScript.cs_
### Description
Damage pop-ups should be instantiated by the gameObject dealing the damage, e.g. in the case of a card hitting the enemy, the card is responsible for instantiating the damage pop-up via it's own script. Usage is as follows: <br>
1. Instantiate damage pop-up prefab at the position needed by using the _Instatiate()_ method; <br>
2. Modify the text in the pop-up by getting the _TextMeshPro_ component on the damage pop-up and changing the text value.<br>