The engine automatically handles a couple pygame events and custom events. This can be turned off via changing `game.Game.runBuiltInEvents` to false.

pygame.event.QUIT
- The pygame quit event is automatically handeled. No need to worry about it.

'loadScene'
- Loads the scene located at scenes/`data[0]`.bin. `data[0]` can be either a string, or a list that gets merged into a path. The '.bin' will be added automatically. If `data[1]` equals True, the current scene will be saved as scenes/`data[2]`.bin.

'saveScene'
- Saves the scene to scenes/`data`.bin

'offsetCamera'
- Offsets the camera by a `data`, which must be a tuple of 2 ints. The offset is relative

'setCameraOffset'
- like 'offsetCamera', but absolute.