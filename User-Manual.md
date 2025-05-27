## Start

Upon starting the game, the user is prompted with the main menu. The main menu contains three buttons - "Play" for starting the game, "Options" for configuring the game, and "Exit" for closing it. The user may edit the game options by clicking the "Options" button and changing the settings, then applying them.

<Screenshot here>

## Gameplay

After clicking "Play", the player is put in the first level of the game. In the center of the screen, is the player character (white little guy).

<Screenshot here>

In the bottom of the screen is the "Card Hand" which contains (or will later contain) cards that the player can use, or that are automatically applied, to aid or hurt the player. Also at the bottom of the screen are the player's Health and Mana statistics. Both the player health and mana regenerate automatically.

<UI Screenshot here>

To move, press W,A,S,D keys. There is no movement modifier key for running or similar. The player can shoot cards towards the location of the mouse cursor, by clicking Mouse Left Click (single shot) or Mouse Right Click (Triple shot). Shooting costs Mana. Consumable cards (cards with a green button attached to them) can be used by left clicking on the "Use" button at any point.

<Card screenshot here>

## Progressing

Game progress is achieved by walking through the level to the "Level Exit", marked as a green square with the text "Exit" over it. In between the player and the level exit are various kinds of enemies that will attack the player. The enemy types implemented in the game are described below:

**Melee**

![Joker-front](https://github.com/user-attachments/assets/5439d42c-7ede-4405-b83c-eec7f04ca69f)

This enemy is a simple close combat enemy, that will walk towards the player when it has visual contact, and will ram into the player to deal damage.

**Ranged**

![Run](https://github.com/user-attachments/assets/71f74fb1-6249-41bb-9c57-5fbcc8efd84c)

This enemy is a ranged enemy, that deals damage from afar when it can see the player. This enemy will try to keep it's distance from the player, to avoid death.

**Wandering**

![RoamEnemy](https://github.com/user-attachments/assets/68b503e8-c1bd-4738-a937-a497b528f045)

This enemy walks around the map aimlessly, hoping to walk into the player and explode, dealing damage.

At this moment in time, all enemies die from a single card projectile hitting them.