### Textbox
A simple textbox with a border that animates and displays text. Keep in mind that the text wrapping is made for monospaced fonts only and breaks with other fonts. 

data:
```
{
    "text": String,
    "textSpeed": Int,
    "pos": List,
    "hColor": List,
    "bColor": List,
    "size": List
}
```
Variables:
- `text` String. The text
- `textSpeed` Float. How fast the text should scroll. Keep in mind that 1 is already really fast.
- `pos` A list of 2 ints. Where the top left of the textbox should be.
- `hColor` A list of 3 ints. RGB values of the box border out of 255.
- `bColor` A list of 3 ints. RGB values of the box background out of 255.
- `size` A list of 2 ints. The size of the textbox.

Functions:
- `setText(text)` Displays the text `text`
- `getTextSize()` Returns a tuple of two ints that is the size of the textbox in characters.

Events:
- `TextboxTextComplete`: Indicates that the textbox with the ID of `data[0]` has finished writing text.
- `TextboxTextSkipped`: Indicates the the player skipped the text of the textbox with ID `data[0]`.
- `SetText`: Sets the text of the textbox with ID `data[0]` to `data[1]`.

### SoundPlayer
A game object that manages the Pygame mixer and plays sounds.

data:
```
{
// This object takes no saved data
}
```

Functions:
-`setSoundLevel(soundLevel, newVal)` Sets the sound level of the sound type `soundLevel` to the value `newVal`.

Events:
- `SoundPlayerPlaySound` Play sound `data[1]` which is under category  `data[3]` for `data[2]` times. This request is by game object with the ID of `data[0]`.
- `SoundPlayerStopSound` Stop sound `data[1]` which was requested by game object with the ID of `data[0]`.
- `SoundPlayerStopAllSounds` Stops all sounds.