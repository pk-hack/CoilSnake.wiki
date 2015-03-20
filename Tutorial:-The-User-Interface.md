# The User Interface

The User Interface is what allows the user to actually control the game, and is an obviously important component. CoilSnake provides some degree of control over it, mostly over the appearance of window elements and text labels.

List of files used:
- `Fonts/`
- `Logos/`
- `WindowGraphics/`
- `text_misc.yml`
- `window_configuration_table.yml`

## Windows, Fonts, and Logos

EarthBound uses windows to interact with the user; their appearance is defined in the `Windows1_X.png` files in `WindowGraphics/`, where the color palette is provided, along with the special images (such as “SMAAAASH!!”), the status icons, the HP/PP icons... Additionally, the `Windows2_X.png` files provide window borders and corners. The images 0 through 4 are used for the flavors listed in `flavor_names.txt` (in order), whereas 5 is used when a character is dead.

_**Note:**_ CoilSnake does not actually use anything but `Windows1_0.png` and `Windows2_0.png` for the layout of the windows. The other files are used purely to get the color for the other flavors.

The individual window elements are all put together into actual windows in `window_configuration_table.yml`, using the following format:

```yml
0:
  Height: 8
  Width: 13
  X Offset: 1
  Y Offset: 1
```

- `Height` and `Width` - Defines the height and width of your window (shocking, wouldn't you say?).
- `X Offset` and `Y Offset` - Defines the position of the top left corner of the window.

All four numbers represent units of 8 pixels.

Another important element is the font library, which is available under `Fonts/`; each font is represented by two files: the first file (with the `.png` file extension) defines the actual font characters, whereas the
`.yml` file sets the individual width of each character in the font file. The 0th font is the
standard font, the 1st font is the Mr. Saturn font, the 2nd font is the flyover font (used at the beginning
of the game), the 3rd font is for HP and PP display, and the 4th font is for window titles. The credits font is monospace, and therefore there is no associated `.yml` file.

Finally, CoilSnake also allows you to edit the logos displayed at the beginning of the game; they are
all available in the `Logos/` directory, and can be edited like any other image file in EarthBound.

## Interface Text

There is one main file for editing the interface test: `text_misc.yml`. It contains a great number of miscellaneous strings for you to edit.

## Conclusion

Modifying the interface might be useful for major changes to EarthBound (for example, a complete redesign of the menu interface). Looks aren’t everything, though – sound matters too, which is why we’ll look at music in the next chapter.