## Below displays descriptions each specific code that is run on the BattleShip Game

## MODELS

### AI Players (Hard, Medium), Player & AIOption
Each player is assigned a specific game grid (SeaGrid & ISeaGrid) that they will be placing their ships in; detecting them via the ship names and checking the state of deployments of each specific ships (can either be randomized or set up manually). It will also have properties that will be tracked including hits, shots fired, shots missed, ships destroyed etc.

Medium AI Player will have a Co-ordinate generator which picks a randomly generated block next to the selected location after hitting a ship; Hard AI player will have extra functions (_ShotAt & _Source) which locks the location hit and targets the ship removing any missed shots and guessing from the initial hit position.
* AIOption acts as an enumeration to store the different AI levels (Constant Values).

### AttackResult & ResultOfAttack
This class grabs the information of an Attack outcome; obtaining information about the type of ship hit, displaying the result of a hit, the location of impact and evaluating the outcome to determining the next player's move/turn.
* ResultOfAttack acts as an enumeration to store attack outcomes (Constant Values).

### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
### 
