## Diagram
***

![](https://github.com/Wise-Cojocaru/pacman/blob/master/Diagram.png)

### GamePage
***
The GamePage class links the View with the Model classes. It handles user key presses, updates the model with the player's inputs. It also holds a reference to the GameController and invokes it's Init() function when the game should start.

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
