# Staff credits text

Besides from the Cast sequence (which is a compressed graphic) you can also modify the Staff sequence text.

Thankfully, this sequence is all handled by mere text, so we don't have to screw around with compressed graphics for this part! (Phewww...)

Before you start, you might want to have the [list of the Staff sequence credits.](http://starmen.net/credits/snes.php) so that you know how the text is arranged with the HEX file.

Let's start then.

-------------------------------------

-------------------------------------


**1. Finding the CCS file that handles the Staff text.**

First off, you need to a quick search through your data_XX.ccs files to find which one of them has the Staff text in it. You should look for the following text:

    l_0xe1413f:

And it should be immediately followed by a bunch of HEX code.
This is the text for the Staff sequence.

----------------------------------

**2. Knowing the HEX code.**

Now that you found where the Staff sequence text is, you need to know what each HEX code does in this part.

* [ 03 XX ]

First of all, you have the [ 03 XX ] control code, which basically determines how much vertical space you will leave between each line of text.
For example, [ 03 02 ] is the basic separator between the purple (small) letters of the sequence and the white (large) letters that go before the purple letters, while [ 03 06 ] is a large separator, like the space between the word STAFF and it's underline and the first purple letters (Produced and Directed by).
There are others like [ 03 0C ] and [ 03 0E ] which are also used during the end of the sequence, but those are just variants of the space that you get between each line. 

The bigger the HEX value, the bigger the space between each line.
Remember that this control code must be used in the same line that you want to have moved.

    "[ 03 06 ][ 01 ][ 40 40 5B 7A 4B 54 6C 44 7B 4B 7A 40 6E 40 54 48 7A 45 44 7B 4B 7A 40 40 ][ 00 ]"	// Productor y director	
    "[ 02 ][ A3 88 89 87 85 A3 81 A4 8F 40 89 A4 8F 89 ][ 00 ]"	// Shigesato Itoi

In this example, [03 06] is the space that separates the STAFF text from the ''Produced and Directed by'' text.
So take into consideration that the spacing control code goes in the line after your wanted space, and not in the one where you want the space to start!

For consequent credits; like listing several people inside one category, i.e. Sound, you just need to specify [ 00 ] at the end of a single name (or text) to specify the end of the line.
Marking [00] tells the game that the current line has ended and it should now parse new text in the next tile.

    "[ 02 ][ 82 8F A5 40 8E 81 8B 81 8A 89 8D 81 ][ 00 ]"	// Bou Nakajima
    "[ 02 ][ A3 85 89 8B 81 40 81 82 85 ][ 00 ]"		// Seika Abe

In this example, you can see how we don't use the [03 XX] control code and we only specify the end of line at the end of the HEX code, which means that we will get the next name printed right below the current line without the need to add the spacing control code.

* [ 0X ]

This isn't really a control code, but more of a value to let the game know which font it will use.

[ 01 ] uses the small 8x8 font (purple letters) found in the credits.png file inside the /Fonts/ folder of your CoilSnake decompiled project, while [ 02 ] uses the big 8x16 font (while letters and white symbols) inside the same credits.png file.

So just remember to set this part after the [ 03 XX ] control code, or at the beginning of the line if you are using names in a list form like this example:

    "[ 02 ][ 82 8F A5 40 8E 81 8B 81 8A 89 8D 81 ][ 00 ]"	// Bou Nakajima
    "[ 02 ][ A3 85 89 8B 81 40 81 82 85 ][ 00 ]"		// Seika Abe

Also, don't forget that [00] is the value to end the current line!

----------------------------------

**3. Credits.png Font HEX values.**

Now that you understand what each HEX code in between square brackets does, the only thing left for you to to is to start writing text.

![credits.png](http://i.imgur.com/egSCloP.png?1)