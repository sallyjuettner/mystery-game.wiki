This week I focused on making the core mechanics for the game: the movement and interactions with items and people. There are no sprites or backgrounds yet-- so far it's just boxes which are able to move around the screen and are stopped by other objects. I added Yarn Spinner to the project and set up a basic intro script with a node for when an item is picked up and a node for when a character is interacted with. Based on the player's input, the character will or will not be murdered (expressed simply by text saying that it happened).

![](https://i.pinimg.com/originals/11/bc/af/11bcaf47e0705b75b71a1b117bf7cc93.png)
![](https://i.pinimg.com/originals/71/6d/c6/716dc6e6ca1fc71ca7d33e5f572eb263.png)

I also decided that rather than a typical inventory system, the player would collect clues in a notebook. When they discover a crucial piece of information, a corresponding note will appear in their notebook. The notebook gave me the most trouble, but I eventually got it working as a TextMeshProUGUI which writes a list of strings in a corresponding range, depending on which page of the notebook the player is on. Currently I don't know for sure if the player will need more than one page of notes, but I thought it would be better to set that up now rather than waiting until later to see if it was necessary.

![](https://i.pinimg.com/originals/40/ce/81/40ce81ae34528981dab291ae148670de.png)

I started a "lore" document to keep track of the characters' motivations and backgrounds, part of which I've included below.

![](https://i.pinimg.com/originals/45/64/26/456426f4e83d89a00306ba3e5c9fd3f7.png)

Based on my brief playtest this week, I've decided that I need to ensure that clues cannot be collected multiple times, that character dialogue can provide clues, and that dialogue can be advanced with a key press, as this was a point of confusion with a playtester.