
No	File name (scr)	desciption
1	DeploymentController.vb	The DeploymentController controls the players actions during the deployment phase.
2	DiscoveryController.vb	The battle phase is handled by the DiscoveryController.
3	EndingGameController.vb	The EndingGameController is responsible for managing the interactions at the end of a game.

4	GameController.vb	The GameController is responsible for controlling the game,managing user input, and displaying the current state of the game.

5	GameLogic.vb	'Opens a new Graphics Window
6	GameResources.vb	-Gets a Font Loaded in the Resources
-Gets an Image loaded in the Resources
-Gets an sound loaded in the Resources
-Gets the music loaded in the Resources

7	GameState.vb	The GameStates represent the state of the Battleships game play.
This is used to control the actions and view displayed to the player.

8	HighScoreController.vb	Controls displaying and collecting high score data.
Data is saved to a file.

9	MenuController.vb	The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

10	UtilityFunctions.vb	This includes a number of utility methods for drawing and interacting with the Mouse.

	Model	desciption
11	AIHardPlayer	AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit mu
ltiple ships. Then will try to destroy all around tiles that have been hit.
12	AIMediumPlayer	The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship 

13	AIOption	The different AI levels.
14	AIPlayer	The AIPlayer is a type of player. It can readomly deploy ships, it also has thefunctionality to generate coordinates and shoot at tiles
15	AttackResult 	AttackResult gives the result after a shot has been made.
16	BattleShipsGame 	The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game.It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

17	Direction	The direction the ship can be oriented.
18	ISeaGrid 	The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

19	Player 	Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

20	ResultOfAttack	The result of an attack.
21	SeaGrid 	The SeaGrid is the grid upon which the ships are deployed.
22	SeaGridAdapter 	The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
23	Ship 	A Ship has all the details about itself. For example the shipname,
''' size, number of hits taken and the location. Its able to add tiles,
''' remove, hits taken and if its deployed and destroyed.

24	ShipName	The names of all of the ships in the game.
25	Tile	Tile knows its location on the grid, if it is a ship and if it has been shot before

26	TIleView	The values that are visible for a given tile.

File name	description
lib	LIB files are an alternative to DLL files, which contain dynamic link libraries. TheLIB files contain static libraries that can be used as import libraries for DLL files, with the imported library files being marked with the .lib file suffix.
resource	Resource file includes project image and music etc.

bin
The output executables go here, both for the app and for any tests and spikes.
src
The application and only the application’s source files.
readme
General information about the project in Markdown format.

