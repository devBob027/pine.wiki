## game.py

### class Game
The main engine class. Ticks the game, contains scene logic and game objects, loads and saves, etc.

Functions
- `__init__() -> GameObject` Object takes no arguments to initialize
- `addObject(obj) -> int` Adds the game object "obj" into gameObjects. Sets the id of the game object and returns said id.
- `tick() -> void` Ticks through the logic of every game object in the scene. Also runs `CustomEventsTick` and returns nothing.
- `custonEventsTick() -> void` Does nothing by default. Change this function to do anything you want the game to do. 
- `loadScene(scene) -> void` Clears gameObjects and loads new gameObjects based off of the given `scene` variable. Scene should be a list of `game.SaveObject`s. See `io.loadScene()`.
- `saveScene() -> list` Returns a list of `game.SaveObject`s based off of the current objects in gameObjects. See `io.loadScene()`.

Variables
- `display` the pygame.display object.
- `clock` the pygame.clock object.
- `gameObjects` the list of game objects the engine will render. Can be seen as the scene
- `eventQueue` Queue of all game events, be it custom or pygame events. Gets cleared at the end of every tick
- `renderer` A `render.Render` object. This object draws the scene
- `runBuiltInEvents` Determines if the built in engine events should run. It is True by default and it should be left True.
- `renderLayers` Up to which layer should be rendered. Game objects in higher levels are drawn on top of lower levels if rendered. Leave alone if not using layers.

### class Event
Event class. Only Event class objects and pygame events shold go into `game.Game.eventQueue`

`def __init__(t, data)`
- t: Type of the event. Can be any data type, but built-in engine events use string. Should not conflict with pygame event types.
- data: Any data that's needed for the event.

### class SaveObject
Class that contains data to be saved about a game object.

`def __init__(obj, **data)`
- obj: Should be the class the game object is. This will be used to reconstruct the game object upon loading
- **data: Arbitrary amount of keyword arguments. This data will be passed into `game.GameObject.load()` as the `data` argument as a dictionary.

### class GameObject
Base game object class. Use as the parent of any custom game objects.

Functions
- `__init__() -> GameObject` Does nothing by default, obviously. This is a skeleton class, and the developer should add function to it. NO GAME OBJECT THAT WILL BE SAVED AND LOADED SHOULD TAKE NON OPTIONAL PARAMETERS AT INIT. NOT DOING SO WOULD BREAKE THE SCENE SAVING AND LOADING SYSTEM. PASS PARAMETERS VIA `load()`
- `save() -> SaveObject` This function returns a `game.SaveObject` which has all the relevant data that should be saved. Any data passed through needs to be pickleable.
- `load(data) -> void` This function should take in a dictionary and use it to restore the object from a saved state. The dictionary keys should match the key word args passed into `GameObject.save()`.
- `tick(events) -> void or list` This function is run by the `game.Game` object. It receives the game events that happened last tick and pygame events that happened this tick. Returns either a list of `game.Event` objects for the next tick, or nothing.

Variables
- `id` The id of the game object given to it by the `game.Game` object.
- `layer` What user defined layer should the object be drawn at. Game objects at higher levels are drawn on top of lower levels. Leave as 1 if not using layers.

## render.py

#### class RenderObject
A drawable object used by `render.Render` to draw images onto the screen.

Functions
- `__init__(textures, pos = (0, 0), fpf = 1, loop = False) -> RenderObject` This object takes too many variables to explain in this line. See the variables section.
- `setAnimation(animation) -> void` Sets the current playing animation of the object.
- `render() -> Tuple` Returns a tuple of two values, a pygame surface and a coordinate for the surface to be drawn at. Used by `render.Render`

Variables
- `texture` 3D list. [animation number][frame number] returns (surface, (dx, dy)). 
- `pos` Coordinates for the object to be drawn. Gets automatically corrected for screen scale and temporarily manipulated by the animation. See `io.getTexture()`
- `fpf` Integer. How many frames needs to pass before the animation frame to step. Used to animate on twos, threes, and beyond.
- `loop` Boolean that shows if the animation should loop or not.

## io.py

- `SIZE` Int, the size multiplier of all resolutions. 
- `PATH` String, path of the folder containing resources and saves

- `def getSound(name) -> pygame.mixer.Sound()` Loads and returns a pygame sound. Automatically caches new sounds.
- `def getRes() -> Tuple` Returns the resolution
- `def getPicture(name) -> String` Returns the address of a texture/image. returns "missing.png" if texture can't be found.
- `def getPygameSurface(adress) -> pygame.Surface` Creates a pygame surface from the address of an image and sizes it up depending on `io.SIZE`
- `def getTexture(name) -> 2D List` Gets a singular animation for `render.RenderObject`. Make a list of these animations before passing through to `render.RenderObject`
- `def getSpritesheet(name) -> 3D List` Gets a singular animation for `render.RenderObject`. Like `io.getTexture()`, but keep in mind that instead of passing in `name.png`, you need to pass in `name.png/X...X/Y...Y` where the Xs stand for the resolution of each sprite and Ys stand for which asset the user wants out of the sprite sheet reading left to right, top to bottom.
- `def loadScene(path) -> list` Loads a list of `game.SaveObject`s from the file located scenes/`path`.bin, and returns it. See `game.Game.loadScene()` 
- `def saveScene(path, scene) -> None` Saves the `scene` object as a binary file at scenes/`path`.bin. See `game.Game.saveScene()`

