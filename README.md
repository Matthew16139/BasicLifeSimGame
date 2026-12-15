# BasicLifeSimGame
just a basic lifesim game written in java.

Main class sets the starting stats for the game.
LifeSim class makes initialises the game and player, can check if you are still alive or not and can interact with the inventory and bank account inside of the player.
Inventory has very basic methods to add items from the inventory hashmap and show inventory. 
Bank account handles balance, interest payments and debt. mainly accessed by player.getBankAccount() in Lifesim class.

any class with "Panel" will extend JPanel and is in a card layout in the class GameWindow.


