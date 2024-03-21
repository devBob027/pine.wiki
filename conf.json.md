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
