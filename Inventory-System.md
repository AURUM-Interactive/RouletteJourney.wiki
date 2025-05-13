## Inventory array system
In the current game, the inventory is stored in the _PlayerMain_ script, on the "Player" game object. The inventory is a C# _List<>_ array, of _CardData _objects. Each _CardData_ object in the array represents a card that the player has - it contains all the necessary card information. When the game is run or a level is loaded, for each card in the inventory the _PlayerMain_ script creates a _CardGUI_ element (a visual representation of a card on-screen) and connects it to the appropriate _CardData_ object in the inventory array.
## Card Properties
Each Card (CardData class) contains many variables. Following is an explanation of each:
* _public string CardName_ - Name of the card, shown at the top of the card
* _public string CardDescription_ - Description of the card, shown in the body of the card
* _private CardGUI inventoryInstance_ - The visual representation of the card as the GUI game object, assigned at runtime automatically
## Passive Card Effects
* _public float HPRegenChange_ - The health regeneration change that is applied to the player each second. A negative value will make the player regenerate health slower, and a positive value will make the player regenerate health faster. (If player.HPRegenPerSecond is 1, HPRegenChange being 1 will result in the player having a 2 HP per second heal rate.)
* _public float manaRegenChange_ - Works the same as the health regeneration rate, with positive and negative values.
* _public float maxHPChange, maxManaChange_ - Increases player's maximum health or mana (or decreases if value is negative) by this number (similar to HPRegenChange).
## Consumable Card Effects
* _public bool consumable_ - Boolean indicating if this card is a consumable card, used by the game to determine if the card should have a "use" button.
* _public bool consumed_ - Boolean marking if the card has been consumed (to have it be removed from the UI).
* _public int HealAmount,ManaAmount_ - Integer value of how much health/mana the player gets (or loses if value is negative) when the consumable card is used.
## Code and working principles
The player inventory consists of 3 slots. When the _PlayerMain_ script is run, it grabs the screen position of where each card should be (Slot1, Slot2, Slot3 game objects) and instantiates a CardGUI object there. When the CardGUI appears, it's _Start()_ method loads the card description and title from the _CardData_ object and applies it to the on-screen card. During gameplay, the _RunEverySecond()_ method runs, that runs a _for()_ loop for each card that the player has, and applies it's effects each second.
