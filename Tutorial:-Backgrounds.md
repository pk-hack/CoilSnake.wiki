# Backgrounds

One of EarthBound's most noticeable features is that, unlike other RPGs which display animated enemies on static backgrounds, EarthBound displays a variety of shifting and twisting backgrounds behind the enemy sprites. CoilSnake allows you to customize your battles' backgrounds to your liking in a surprisingly easy manner, without even requiring manual animation.

_List of files used:_
- `BattleBGs/`
- `bg_data_table.yml`
- `bg_distortion_table.yml`
- `bg_scrolling_table.yml`

## Background Images

The images are all stored in the `BattleBGs/` directory, where their filename serves as an ID to identify them for CoilSnake. Each image is used as a base for the battle background, and depending on the settings of the background, it can go from being hardly modified to being changed almost beyond recognition, using the settings which we will now study.

## Configuring Backgrounds

Each entry in `bg_data_table.yml` describes the effects which should be applied to the image of the same ID in
`BattleBGs/`. There are essentially three types of modifications which can be applied:

- **Distortion** - Determines how the game will bend and stretch the background image. EarthBound will cycle through each distortion specified.
- **Color** - The depth of color and the palette can both be customized. This number determines the number of bits per pixel used to represent the image in the ROM.
- **Scrolling Movement** - Determines how the game will scroll the image in both vertical and horizontal directions, as specified.

Every property is self-descriptive in `bg_data_table.yml`, `bg_distortion_table.yml` and `bg_scrolling_table.yml` (assuming you understand how background animations are generated). A
later edition might cover these in more detail, but for now know that the IDs specified in the Distortion fields reference the entries in `bg_distortion_table.yml` and that the IDs in the Scrolling Movement fields reference the entries in bg_scrolling_table.yml.

## Conclusion

This chapter does not dwell in specifics for now; however, assuming you have a general grasp of how
battle animations are generated, this should be enough to get you started.