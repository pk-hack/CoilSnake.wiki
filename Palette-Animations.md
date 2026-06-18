EarthBound maps use 6 different sub-palettes (16 colors each) at once that all make up one main palette (96 colors). Palette animations are how the game animates colors on maps. The water in the Sea of Eden, the flickering maze in the Stonehenge base, Moonside, etc.

![alt](https://i.imgur.com/7keLx9o.png)

Like tile animations, all of the palette animations are compressed somewhere in EarthBound's ROM and you will need exhal/inhal to extract vanilla animations and recompress your custom ones. Each palette animation is made up of multiple frames. Every 96 colors equates to one single frame. If your animation has 4 frames, that would make 384 colors in the entire animation sequence. 

![alt](https://i.imgur.com/B8z29Z5.png)

This example will make it so Twoson will have an animated palette that makes its grass swap between different colors.

1. Figure out how many frames you want your map's palette to animate through. Let's say we make it four frames like the example above.
2. Create a png (preferably 24-bit full color) the size of 16x24 (6 x 4 = 24).
3. Find a method to add in all the colors within the image for each pixel all in the same order as the reference map palette in the editor.
4. Duplicate the 96 colors three times until the image is full. 
5. Edit the colors in the three sets you just pasted to how you'd like. The first set should always stay unmodified (Unless you change the colors in the map editor), otherwise the original palette will never return to what it was once the animation starts playing. 
6. When you're done with the png, you will need a tool that converts pngs into snes palette data. If you are using Super Palette Imager, you will need to divide the png into parts (separate pngs) as the program limits you to having 255 colors per image. import your pngs one at a time into Super Palette Imager, export them into separate bins in the same order, then use HxD to combine them together in one main bin file.
7. Use inhal to compress the bin
8. Put the bin in your project's ccscript folder, preferably a sub folder named animated_palettes.
9. Add the [animated_palette_configuration_table.ccs](https://gist.github.com/gabblstack/9e19d0ce584de16fe6aaa954317dc0e9) to your project's ccscript folder and configure it to how you'd like.
10. Edit the map this new palette animation is meant for to use palette animation 9. 


## This info was on the Tile Animations page and I haven't read through to see if there's anything here that's not already on this page so I'm pasting it here real quick to save it cause I'm deleting it from the animated tile page ok thanks bye

Each event palette has the option of choosing one of 32 different palette animations to display after the map has faded in, numbered 1 to 32. (Only 8 of these contain anything interesting.) A table of 32-bit pointers to every palette animation can be found at `$DFE4E1` in the ROM.
A palette animation consists of a 32-bit pointer to compressed palette data, made of (96 * number of animation frames) colors, followed by a byte specifying the number of animation frames, followed by one byte for each animation frame, used as a duration. A palette animation may contain up to 10 animation frames using the RAM layout of the vanilla game.
CoilSnake and EB Project Editor currently do not have any built-in support for editing palette animations, but as mentioned before, it is easy to choose which animation a given event palette uses in `map_palette_settings.yml`.