# Translating "THE END... ?" compressed text

The overall method for changing this compressed text is similar to the [Export and Modify Compressed Graphics](https://github.com/kiij/CoilSnake/wiki/Tutorial%3A-Export-and-Modify-Compressed-Graphics) tutorial previous to this page.

However, the tileset is arranged in a particular fashion which will require you to flip and mirror certain tiles from the graphics.

Head over the [Export and Modify Compressed Graphics](https://github.com/kiij/CoilSnake/wiki/Tutorial%3A-Export-and-Modify-Compressed-Graphics) page and download the required tools if you haven't already.

Let's start:

----------------------------------

-------------------------------

**1. Decompressing the graphics.**

First off, you need to get EXHAL/INHAL and follow the instructions of the programs to decompress the data bank in 0x0C2EE1. If you have an unheadered ROM, it should be 0x0C2CE1 instead.
The file should be around 4 kB in size.

------------------------------------------

**2. View the graphics**

Now that you have your EndGraphics.smc file, download Tile Molester and open such file in it.
Go to View -> Codec -> 2bpp planar. You should end up with something like this:

![Open graphics](https://ssl-forum-files.fobby.net/forum_attachments/0039/7791/Untitled.png)

Can you see the form of the letters?
If not, don't worry, we are going to work our way to do so. :)

----------------------------------------

**3. Decreasing the graphic's width**

Use the "Decrease Width" option that the top of the image, it's the one with the arrow pointing to the left, until you get something similar to this in Tile Molester:

![Aligning graphics](https://ssl-forum-files.fobby.net/forum_attachments/0039/7794/Untitled2.png)

As you can see, we are slowly putting the letters aligned to each other. We are getting there...

------------------------------------------------------------

**4. Now here's the tricky part.**

For some odd reason, the graphics for this compressed data have flipped and mirrored tiles between each other.
We are going to have play a little bit with each tile... But not you, I already did that part for you. :P

If you use the Rectangle selection provided by TM, you will notice that such tool grabs a huge chunk of pixels, this what we call a tile.

![Chunk of pixels](https://ssl-forum-files.fobby.net/forum_attachments/0039/7797/Untitled3.png)

We are only going to focus on the first 3x7 tiles of the graphics, the rest is better left untouched.

-----------------------------------------

**5. Tile Map for Flipping/Mirroring**

I made a little Tile Map of the graphics so that you can see exactly how Tile Molester handles the tiles.
We are going to use the "Flip" and the "Mirror" tools for this task, so I added the Flip and Mirror icons to the tiles that SHOULD be flipped or mirrored.
The Flip icon is represented by the Vertical Arrows in the tile map, and the Mirror icon is represented by the Horizontal Arrows in the tile map.

![Tile Flip/Mirror Map](https://ssl-forum-files.fobby.net/forum_attachments/0040/0251/Untitled5.png)

*NOTE:* Please note that both the tile 2x4 and the tile 3x4 (the ones at the exact middle of the columns, and the 2nd and 3rd row tiles to avoid confusion) must be both flipped AND mirrored.
Those are the only two tiles so far that must have both applied to them.

--------------------------------------

**6. Presto!**

You should now have a nice looking graphic file that you can edit at your extent! :D

This is the final result:

![Human form](https://ssl-forum-files.fobby.net/forum_attachments/0039/7803/Untitled4.png)

Be aware that the horizontal pixels at the beginning are the last part of the letter "D" from "END", followed by the little dots that end up in the question mark. So take that into consideration when you try to edit the graphics.

--------------------------------------------------

**7. Wait, wasn't step 6 the last one?**

Heck no, there is still a little trick remaining.

After you have edited your graphics to whatever thing you want it to say, you should now UNDO the mirroring and flipping you previously did to make the tiles "view-able".

If you don't do this, the game will salute you with a nice mess of graphics at the end of your game! :D
Just open up the Tile Map I uploaded a few images above and you should be fine, just follow the map to undo whatever flipping and mirroring you have done. :)
If you flipped a particular tile, at the end of your edit, simply flip it again, that's it.

If you, by whatever reason, still end up with moved tiles in-game, just do some trial and error with the tile flipping/mirroring, and you will eventually get it.

------------------------------------------

-------------------------------------------

That's it!

That pretty much covers the whole editing of the END graphics.
It was pretty rough, indeed, but once you get the letters and tiles lined up and correctly switched, it's quite easy.