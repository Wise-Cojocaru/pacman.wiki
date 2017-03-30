# Diagram


![](https://github.com/Wise-Cojocaru/pacman/blob/master/Diagram.png)

## GamePage

The GamePage class links the View with the Model classes. It handles user key presses, updates the model with the player's inputs. It also holds a reference to the GameController and invokes it's Init() function when the game should start.

### Instance Variables
* **GameController controller**
This variable holds a reference to an instance of GameController class
* **dispatcherTimer**
This variable references a DispacherTimer.
* **Dictionary<ObjectType, UIElement> UICharacters**
This dictionary contains as values all the UIElements of the characters that we have in the game (pacman, ghosts). As keys, uses the ObjectType enumeration which has values like Pacman, Blinky, Pinky, Inky etc. In this way, it is easier to retrieve the appropriate object from a collection of objects.
* **List<UIElement> UIDots**
This list holds the references to all the UIElements of the dots that we have on the map.
* **TimeSpan delay**
This holds the amount of time between each function call.


### Methods
* **GamePage()**
This constructor calls GameController.Init() and GamePage.Init()

* **Init()**
Creates the UIElement objects for all the game characters (pacman, ghosts) and the Dots (fruits) and adds them to a dictionary and a list respectively.

* **CoreWindow_KeyDown(Windows.UI.Core.CoreWindow sender, Windows.UI.Core.KeyEventArgs args)**
This event handler is called when the player presses a key. It determines what key has been pressed and updates pacman model's direction property. If the player hits the entery key, this method starts the dispatcherTimer which calls dispatcherTimer_Tick() every X miliseconds. 

* **dispatcherTimer_Tick(object sender, object e)**
This method is responsible for calling GameController's MovePacman and MoveGhosts methods, and is responsible for looping through GameController's list of objects (pacman, ghosts, dots) and update the view accordingly. If GameController's GameState property is GameState.GameOver, it stops the dispatcherTimer.

* **PlaceOnCanvas(Position P, UIElement element)**
This method places element on the canvas.
***
## GameController

This class implements the game logic. Holds references to maps, characters and all the other variables that the game relies on. 
### Instance Variables
* **Characters** 
This dictionary stores as values pacman and ghosts' model objects.
* **Dots**
This list stores all the dots' model objects
* **Maps** 
This list stores all the game maps.
* **Blinky to Pinky**
These properties hold reference to each individual game character (for code readability)
* **GameState**
This property stores the current game state (Playing, GameOver)


### Methods
* **Init()**
This method calls LoadMap(string) and sets the Pacman to Pinky properties.

* **LoadMap(string path)**
This method creates a Map object and populates its Maze property with the maze from file.

* **MovePacman()**
This method moves pacman to the next tile in the direction Pacman.Direction. It also checks for collision and calls appropriate methods depending with what type of Tile it is colliding.

*** 
## Tile
This class implements a cell of the maze object.

### Variables
* **Position** Holds the coordinates of the tile on the maze
* **Direction** Holds the direction of the tile. Because the pacman and the ghosts inherit from tile, they can have direction of movement.
* **isMoving** Is a flag that tells if the tile is moving or not.
* **Speed** Holds the speed of the tile
* **Type** Holds the type of the tile. Because Pacman and the Ghosts are tiles too, it is important to know what kind of tiles they are. 
* **Value** If the tile is a Dot or a Ghost, it has a value. If pacman "eats" it, his score goes up by Value

### Methods
* **Move()** Moves the tile to a diferent position based on Direction.
* **UndoMove()** Undoes the move.

***
## Ghost
This class inherits from Tile and defines additional properties specific to ghosts
### Variables
* **Vulnerable** If pacman eats the special fruit that makes ghosts vulnerable to being eaten.
### Methods
* **Follow()** Moves the ghost to the specific tile following the path computed by ShortestPathTo(Position p)
* **ShortestPathTo(Position P)** Computest the shortest path to Position P