#### class Game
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

#### class Event
Event class. Only Event class objects and pygame events shold go into `game.Game.eventQueue`

`def __init__(t, data)`
- t: Type of the event. Can be any data type, but built-in engine events use string. Should not conflict with pygame event types.
- data: Any data that's needed for the event.

#### class SaveObject
Class that contains data to be saved about a game object.

`def __init__(obj, **data)`
- obj: Should be the class the game object is. This will be used to reconstruct the game object upon loading
- **data: Arbitrary amount of keyword arguments. This data will be passed into `game.GameObject.load()` as the `data` argument as a dictionary.

#### class GameObject
Base game object class. Use as the parent of any custom game objects.

Functions
- `__init__() -> GameObject` Does nothing by default, obviously. This is a skeleton class, and the developer should add function to it. NO GAME OBJECT THAT WILL BE SAVED AND LOADED SHOULD TAKE NON OPTIONAL PARAMETERS AT INIT. NOT DOING SO WOULD BREAKE THE SCENE SAVING AND LOADING SYSTEM. PASS PARAMETERS VIA `load()`
- `save() -> SaveObject` This function returns a `game.SaveObject` which has all the relevant data that should be saved. Any data passed through needs to be pickleable.
- `load(data) -> void` This function should take in a dictionary and use it to restore the object from a saved state. The dictionary keys should match the key word args passed into `GameObject.save()`.
- `tick(events) -> void or list` This function is run by the `game.Game` object. It receives the game events that happened last tick and pygame events that happened this tick. Returns either a list of `game.Event` objects for the next tick, or nothing.

Variables
- `id` The id of the game object given to it by the `game.Game` object.
- `layer` What user defined layer should the object be drawn at. Game objects at higher levels are drawn on top of lower levels. Leave as 1 if not using layers.