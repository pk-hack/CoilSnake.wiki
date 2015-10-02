# Translating "THE END... ?" compressed text

The overall method for changing this compressed text is similar to the [Export and Modify Compressed Graphics tutorial](https://github.com/kiij/CoilSnake/wiki/Tutorial%3A-Export-and-Modify-Compressed-Graphics) previous to this page.

However, the tileset is arranged in a particular fashion which will require you to flip and mirror certain tiles from the graphics.

Head over the [Export and Modify Compressed Graphics](https://github.com/kiij/CoilSnake/wiki/Tutorial%3A-Export-and-Modify-Compressed-Graphics) page and download the required tools if you haven't already.

Let's start:

-------------------------------------

-----------------------------------


**1. Decompressing the graphics.**

First off, you need to get EXHAL/INHAL and follow the instructions of the programs to decompress the data bank in 0x0C2EE1. If you have an unheadered ROM, it should be 0x0C2CE1 instead. The file should be around 4 kB in size.

----------------------------------

**2. View the graphics**

Now that you have your EndGraphics.smc file, download Tile Molester and open such file in it. Go to Vew -> Codec -> 2bpp planar. You should end up with something like this:

![Open graphics](https://camo.githubusercontent.com/534faa731c6494c77a4caa1dfab618dc5bff9d17/68747470733a2f2f73736c2d666f72756d2d66696c65732e666f6262792e6e65742f666f72756d5f6174746163686d656e74732f303033392f373739312f556e7469746c65642e706e67)

Can you see the form of the letters? If not, don't worry, we are going to work our way to do so. :)

--------------------------------

**3. Decreasing the graphic's width**

Use the "Decrease Width" option that the top of the image, it's the one with the arrow pointing to the left, until you get something similar to this in Tile Molester:

![Aligning graphics](https://camo.githubusercontent.com/119f49a2097769e6a4395d72f2e01f70c079cce9/68747470733a2f2f73736c2d666f72756d2d66696c65732e666f6262792e6e65742f666f72756d5f6174746163686d656e74732f303033392f373739342f556e7469746c6564322e706e67)

As you can see, we are slowly getting the letters aligned to each other. We are getting there...

-----------------------------

**4. Now here's the tricky part.**

For some odd reason, the graphics for this compressed data have flipped and mirrored tiles between each other. We are going to have play a little bit with each tile... But not you, I already did that part for you. :P

If you use the Rectangle selection provided by TM, you will notice that such tool grabs a huge chunk of pixels, this a tile.

![Chunk of pixels](https://camo.githubusercontent.com/84281cb542487eed66ee96627e196b4ce821b0a5/68747470733a2f2f73736c2d666f72756d2d66696c65732e666f6262792e6e65742f666f72756d5f6174746163686d656e74732f303033392f373739372f556e7469746c6564332e706e67)

We are only going to focus on the first 3x7 tiles of the graphics, the rest is better left untouched.

-------------------------------------

**5. Tile Map for Flipping/Mirroring**

I made a little Tile Map of the graphics so that you can see exactly how Tile Molester handles the tiles. We are going to use the "Flip" and the "Mirror" tools for this task, so I added the Flip and Mirror icons to the tiles that SHOULD be flipped or mirrored. The Flip icon is represented by the Vertical Arrows in the tile map, and the Mirror icon is represented by the Horizontal Arrows in the tile map.

![Tile Flip/Mirror Map](https://camo.githubusercontent.com/366f2e0738e456bdfed114c5faf90572548d8752/68747470733a2f2f73736c2d666f72756d2d66696c65732e666f6262792e6e65742f666f72756d5f6174746163686d656e74732f303034302f303235312f556e7469746c6564352e706e67)

NOTE: Please note that both the tile 2x4 and the tile 3x4 (the ones at the exact middle of the columns, and the 2nd and 3rd row tiles to avoid confusion) must be both flipped AND mirrored. Those are the only two tiles so far that must have both applied to them.

------------------------------

**6. Presto!**

You should now have a nice looking graphic file that you can edit at your extent! :D

This is the final result:

![Human form](https://camo.githubusercontent.com/29f89755144e5e9f0291f9cc4a50a194d7cd8129/68747470733a2f2f73736c2d666f72756d2d66696c65732e666f6262792e6e65742f666f72756d5f6174746163686d656e74732f303033392f373830332f556e7469746c6564342e706e67)

Be aware that the horizontal pixels at the beginning are the last part of the letter "D" from "END", followed by the little dots that end up in the question mark. So take that into consideration when you try to edit the graphics.

----------------------

**7. Wait, wasn't step 6 the last one?**

Heck no, there is still a little trick remaining.

After you have edited your graphics to whatever thing you want it to say, you should now UNDO the mirroring and flipping you previously did to make the tiles "view-able".

If you don't do this, the game will salute you with a nice mess of graphics at the end of your game! :D Just open up the Tile Map I uploaded a few images above and you should be fine, just follow the map to undo whatever flipping and mirroring you have done. :) If you flipped a particular tile, at the end of your edit, simply flip it again, that's it.

If you, by whatever reason, still end up with moved tiles in-game, just do some trial and error with the tile flipping/mirroring, and you will eventually get it.

-------------------------

------------------------

That's it!

That pretty much covers the whole editing of the END graphics. It was pretty rough, indeed, but once you get the letters and tiles lined up and correctly switched, it's quite easy.