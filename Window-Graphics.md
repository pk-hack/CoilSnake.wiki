The appearance of EarthBound's various flavors of textbox are defined by the PNG files in the `WindowGraphics` folder. 

![](https://i.imgur.com/6eyhJ3f.png)
![](https://i.imgur.com/l3My5Cn.png)

Note that only `Windows1_0.png` and `Windows2_0.png` are used for the layout of the windows. The other files are used purely to get the color for the other flavors. This means you can't edit the Dead color scheme to look all busted up...believe me, I've tried. 

These tiles are all put together into actual windows by the game, using the dimensions in `window_configuration_table.yml`. You probably won't need to edit this file, but here's a breakdown of how this file is structured:

```yml
0:
  Height: 8
  Width: 13
  X Offset: 1
  Y Offset: 1
```

- `Height` and `Width` define the height and width of your window. Shocking, wouldn't you say?
- `X Offset` and `Y Offset` define the window's position from the top left corner of the screen
- All four of these numbers represent units of 8 pixels.

The numbers in this file correspond to [the numbers you can use in CCScript's window-related commands](http://starmen.net/pkhack/ccscript/Reference.html#2.2)! (This link also contains a list of what each window is used for in the game, and which ones are unused.)
