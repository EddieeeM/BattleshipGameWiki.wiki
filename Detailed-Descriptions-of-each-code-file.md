### Below displays descriptions each specific code that is run on the BattleShip Game

***

# MODELS

### AI Players (Hard, Medium), Player & AIOption
Each player is assigned a specific game grid `SeaGrid & ISeaGrid` that they will be placing their ships in; detecting them via the ship names and checking the state of deployments of each specific ships (can either be randomized or set up manually). It will also have properties that will be tracked including `hits, shots fired, shots missed, ships destroyed` etc.

`Medium AI Player` will have a Co-ordinate generator which picks a randomly generated block next to the selected location after hitting a ship; `Hard AI player` will have extra functions `_ShotAt & _Source` which **locks the location hit** and targets the ship **removing any missed shots** and guessing from the `initial hit position`.
* `AIOption` acts as an enumeration to store the different AI levels (Constant Values).

### AttackResult & ResultOfAttack
This class grabs the information of an **Attack outcome**; obtaining information about the type of ship hit, displaying the result of a hit, the location of impact and evaluating the outcome to determining the next player's move/turn.
* `ResultOfAttack` acts as an enumeration to store attack outcomes (Constant Values).

### BattleShipGame
Acts as the initialiser of the game, **deploying the 2 players + their grids** along with code to check if the shots fired that are hit are from which player via an index identifier. It also produces the game over sequence once all ships are eliminated.

### Ship & ShipName + Direction
Class `Ship` will create a specific ship model based off the `ShipName’s` enumeration value, this will then initialise how the deployment of the ship units will be determined by the directions given by the enumeration class `Direction` **Left to Right/Up and Down**  with the row/column integer set.  Throughout the game it will check if the objects __deploys correctly or is destroyed.__

### SeaGrid + ISeaGrid & SeaGridAdapter
Deploys the **10x10 grid** which the ships will be placed on and implements the integer and boolean values to the `ISeaGrid` class; which replicates this to the second player’s screen. It then stores each empty tile into an array so that the program can register any missed shots and creates two separate arrays to store `Ship positions` and `Tile Hits` as the instance runs.
* `SeaGridAdapter` essentially detects any tiles that have been Hit and converts it back into an empty, ocean tile once it detects the changes on the grid.

### Tile & TileView
Specifically focuses on the location of certain objects on the grid, making sure that it **inherits the values of the object** it is sharing its space with and registering any `hits, misses and removal of destroyed ships`.
* `TileView` acts as a constant that displays the type of `Tile` which will be spawned based off the event outcomes.

***

## Src/

***

### Controllers (Deployment, Discovery, EndingGame, Game, Menu & HighScore)
Each controller plays a role in dictating how the user’s interactions will affect the different objects and the timing of the events that will occur within the game. These are separated by different phases `Deployment, Discovery, EndingGame` and **input/initialisation** controllers `Game, HighScore, Menu`.
### `Deployment`
Focuses on the **beginning stages of the game;** handling the creation and placement of the ships onto the `SeaGrid` and controlling how they will be drawn onto the screen.
### `Discovery`
Aimed towards focusing on the **Battle Phase/Player’s turn to attack**, it ensures that when the player selects a `location` to attack; the **gamescreen** will update the action with the other objects.
### `EndingGame`
Handles the outcome of the game whether it will be a **Win or a Loss** to either players in the game; checking if all the ships on one side is destroyed before the other and closing the current game state.
### `Game`
Running the instance of the game is handled by this module, checking the screens being accessed by the players and determining if `AI` is required to be called within the game. It also handles the creation and modification of instances along with the different assets present within the game `Audio, Animation/Visuals`.
### `HighScore` 
Updates the score of each `Player/AI` participating in the games, creating comparisons with the current score stored vs the previous instances’ score to maintain a leader board within a `_Scores` **list** and handle any user inputs for the high score. 
### `Menu`
Handles the user interactions and menu layout of the game; determining the menu which will be accessed based off the **button pressed by the mouse**. Also maintains the **grid of the game;** ensuring it is drawn correctly.


### Game Logic, Resources & State
* `Game Logic` creates the `instance window` and loads up the `resources` associated with the **start up** and initialises the loop of **maintaining user input.**
* `Game Resources` grabs all the `fonts, images and sounds` being used within the game; storing them within **libraries.** 
* `Game State` acts as an enumeration for the different menus that the player enters.

### Utility Functions
* Related to the different **inputs of the mouse**, determining its `location` on the screen and the **different animations** that will happen when a mouse input is detected.

***

