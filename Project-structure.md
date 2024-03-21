### conf.json

This is the configuration file for the engine in json, in the following format:
```
{
    "resolution": List,
    "size": Int,
    "path": String
    "font": String | null,
    "fontSize": Int
}
```
- `resolution` is the resolution of the drawable area. This value should be the intended, not actual resolution of the drawable area. See `size` for more details.
- `size` is the number to multiply the size of everything with a resolution. The size of the drawable area and all textures are multiplied by this number. This value may be edited by the engine during gameplay.
- `path` the path the gameFiles folder is located in. Should either be an absolute path, or relative to where the game is executed.
- `font` The default font the game will use. Set to null to use the system default.
- `fontSize` What size should the default font be

### Animations

Animations are json files that describe how an animated renderable object should be animated. This is the format:
```
[
    [String, List],
    [String, List],
    ...
]
```
- Each list inside the main list is one frame.
- The string within each frame is the texture associated with the frame
- The list within each frame should be a list of two integers, which dictate the absolute offset of the frame

### The gameFiles Folder

gameFiles is the folder that contains all the assets, saved scenes, and other files and folders the game may interract with. the name doesn't have to be gameFiles, see `conf.json` for further detail.

```
gameFiles
    resources
        animations
            missing.json
            [Any animation file].json
        textures
            error.png
            missing.png
            [Any texture].png
        sounds
            [Any sound].mp3
        [Any custom file].[Any file extention]
    scenes
        [Any scene].bin
    [Any file].[Any file extention]
    [Any folder]
```