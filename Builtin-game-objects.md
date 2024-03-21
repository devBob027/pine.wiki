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
