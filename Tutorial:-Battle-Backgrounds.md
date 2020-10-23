# Battle Backgrounds

EarthBound is unique in that, unlike other RPGs of its time, enemy sprites are displayed in front of a variety of psychedelic shifting and twisting backgrounds, referred to by the original development team as "Video Drugs" aka "Video Relaxants." CoilSnake allows you to customize these backgrounds to your liking in a surprisingly easy manner, with no need for frame-by-frame animation.

_List of files used:_
- `BattleBGs/`
- `bg_data_table.yml`
- `bg_distortion_table.yml`
- `bg_scrolling_table.yml`

## Base Images

All of the images are extracted to the `BattleBGs/` directory as PNG files, where their filename serves as an ID to identify them for CoilSnake. Each image is used as a base for a battle background defined in bg_data_table.yml (e.g. you can have one image referenced in multiple backgrounds), and depending on the settings of the background, it can go from being hardly modified to being changed almost beyond recognition, using the configuration settings described below.

To edit them, use a program that supports indexed palettes, such as GraphicsGale, Aesprite, or Photoshop in indexed mode.

Additionally, battle backgrounds can either have 4 or 16 colors. If you plan on having two backgrounds layered on top of each other, they both have to be 4 colors. 

## Configuration in bg_data_table.yml

Each entry describes the effects which should be applied to the image of the same ID in `BattleBGs/`. There are essentially three types of modifications which can be applied:

- **Distortion** - Determines how the base image will be bent and stretched. The game engine will cycle through each distortion specified. The numbers correspond with `bg_distortion_table.yml`.
- **Colour depth** - The depth of color and the palette can both be customized. This number determines the number of bits per pixel used to represent the image in the ROM. 4 stands for 4-bit (16 colors) and 2 stands for 2-bit (4 colors)
- **Scrolling Movement** - Determines how the game will scroll the image in both vertical and horizontal directions, as specified. The numbers correspond to `bg_scrolling_table.yml`.

Every property in this file, and the corresponding files, are pretty self-explanatory. A later edition of this guide might cover these in more detail, but for now know that the IDs specified in the Distortion fields reference the entries in `bg_distortion_table.yml` and that the IDs in the Scrolling Movement fields reference the entries in bg_scrolling_table.yml.

In conclusion, this page has a few things that could use some more research/specific explanation, but this should be a good enough guide to get you experimenting.

## CAST SCREEN

- It has been discovered (by Messianic) that battle background 279 is the black background connected to the Cast Screen at the end of the game. Modifying its data in the bg_data_table.yml has shown to cause the game to show a black screen at the Cast Screen and basically play the music with no graphics and then hang there. It is unable to progress beyond this. It is likely that modifying the battle background itself could also cause issues.

- It is not currently know if other backgrounds and their data that are used for particular things like the Tea and Coffee scenes would cause the same error, but it is likely.