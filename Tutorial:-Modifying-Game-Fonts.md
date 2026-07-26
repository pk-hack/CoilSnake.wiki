# Modifying Game Fonts
First off, you are going to need to get a graphics editor. Photoshop works perfectly fine, but you can also use [GraphicsGale](https://graphicsgale.com/us/) or [Aseprite](http://www.aseprite.org/), which were made with editing pixel graphics in mind.

## Preparing Your Font Images
The first step to expanding your font is making more space for fonts in your images. Luckily, CoilSnake does this for you! Here are some things to keep in mind:
* The main three fonts (fonts 0, 1 and 2) are made up of 16 x 16 pixel tiles
* Font 3 is made up of 8 x 16 pixel tiles
* Font 4 is made up of 8 x 8 pixel tiles
* The normal fonts are made up of 6 rows of 16 characters, making a total of 96 characters
* The credits font doesn't follow this pattern, and we will not be expanding it
* CoilSnake 2.1 will expand the font images to allow for an additional 32 characters in each of the main fonts (0-4)

## Editing Your Fonts:
Okay, so, you're using CoilSnake and your font images all have some extra space on the bottom. Using the information I provided just above, map out where all the tiles are in each of the different images.

This can be done in Photoshop by going to Edit > Preferences > Guides, Grides & Slices
* Under the Grid section, set Gridline Every: to the size that fits your font
* For fonts 0, 1, and 2, that's going to be every 16 pixels
* For fonts 3 and 4, I used every 8 pixels, just remember that font 3 the characters are 16 pixels tall, so two 8 pixel boxes represent a single character
* Set the color to something easy to see. I usually use red

In GraphicsGale, you can do this with the Custom Grid menu.
* For fonts 0, 1, and 2 I use the 16x16 custom grid
* For fonts 3 and 4 I use the 8x8 custom grid
* Remember that font 3 is 8x16, so each character will be 2 8x8 blocks tall, and 1 block wide

![GraphicsGale's grid menu](https://i.imgur.com/k7W2640.png)

Now that you can see where each tile is, edit the tiles with your language's characters. If you plan on using the original 96 characters in EarthBound, simply leave them as they are and draw your new characters in the 32 new font tiles.

You can also edit the entire font if you'd like by filling in all the original characters with the background color and drawing in your own custom font.

The ONLY thing you should remember is that EVERY FONT needs to follow the same pattern. The same position in each of the fonts should all have the same character in them for the sake of consistency. 

**So... Why do I have to make all the fonts follow the same order?**

Not doing so can cause quite a bit of headache, especially because font 0,1, 2 and 3 can be used to display character names, fonts 0 and 1 are going to show item names, and font 4 is going to be used for some UI stuff, mainly headers for some windows in the game. So a lot of these fonts display shared text, and if the order of your characters is different between the fonts you can get some funky results where you aren't expecting them.

There has been a lot of discussion about using portions of the Mr. Saturn font for additional characters. I tried this, and it just didn't work out. Basically I was using the lowercase letters in the Saturn font (because they are identical to the uppercase letters) and re-purposing them for other characters. The problem is, if you go to a Mr. Saturn to sell it an item, it will confirm the item you want to sell using the saturn font. And item names have lowercase letters. So the lowercase letters would all come out as my additional characters and that's ugly.

Additionally, if you have any names for enemies and items that need characters from the Mr. Saturn font, you're out of luck. You cannot use these characters outside of the main game text, so that REALLY limits this option. If after adding 32 new characters you still find you need more space, contact me and we'll try and find a solution for you.

## Updating Font Widths
Okay! So you've changed the font! Now you need to update your character widths!

Do this by going into your Fonts folder and opening the font widths file for each of your fonts, such as 0_widths.yml. These files contain the width values for each of the characters in your variable width fonts (Fonts 0, 1, and 2). How do you know your character widths, you ask? Simply look at how wide the character is in pixels and put that value in the corresponding spot in your widths file.

The order in the widths file goes from left to right. The very first tile is usually reserved for the space character (' '), so I would keep that tile blank if your language uses spaces to separate words.

You don't need to worry about adding an extra pixel to your characters to keep them separate, either. EarthBound automatically inserts a single pixel between each character.

>### Remember
> * AGAIN, every single font needs to follow the same pattern. If you add a character in one spot on one font, that same character needs to be in the same spot in all your other fonts (except for credits, because that one is different)
> * You can replace every single character in the whole font if you need to, allowing you to have up to 128 custom characters for your translation.

## Using Your Expanded Fonts
Assuming you haven't changed the original 6 rows of your fonts, you can use them normally.

The expanded area in your text can be used by adding the code for each expanded character.
* The codes run from b0 until cf
* The whole font is technically all represented by codes, and the normal font codes run from 50 until af
* A code will always need to be surrounded by square brackets [  ]

For example, if I wanted to type out "Olá!" using my expanded font, I would first need to check which tile in my font the á character is in:  
![](http://local-static1.forum-files.fobby.net/forum_attachments/0038/7641/EXPANDED_0.png)

So! The á character is on the last row. It's in the [c0] spot, so to write Olá!, it would be written like this:
Ol[c0]!

So, the codes for each of the characters in the entire font, with the rows and columns corresponding to each tile in your image file, would look like this:
```
50 51 52 53 54 55 56 57 58 59 5A 5B 5C 5D 5E 5F  
60 61 62 63 64 65 66 67 68 69 6A 6B 6C 6D 6E 6F  
70 71 72 73 74 75 76 77 78 79 7A 7B 7C 7D 7E 7F  
80 81 82 83 84 85 86 87 88 89 8A 8B 8C 8D 8E 8F  
90 91 92 93 94 95 96 97 98 99 9A 9B 9C 9D 9E 9F  
A0 A1 A2 A3 A4 A5 A6 A7 A8 A9 AA AB AC AD AE AF  
B0 B1 B2 B3 B4 B5 B6 B7 B8 B9 BA BB BC BD BE BF  
C0 C1 C2 C3 C4 C5 C6 C7 C8 C9 CA CB CC CD CE CF
```

The easiest way to do this, or at least the way I did, was to write all the translation normally, and then do a search and replace for each of the special characters in my expanded font. So, in my original ccs files I would have written "Olá!", but then I would have done a find and replace and replaced all occurrences of á with [c0] when I was done.

If you are having troubles with figuring out what letter correspond with to which ID here is this thing that tells you the widths of letters AND tells you what letter it's for, if you did not change your font in anyway you could just replace 0_widths.yml with it
TODO: make one for other fonts (Font 1 and 2)

```
0: 2 # the space
1: 2 # the !
2: 3 # the "
3: 2 # the upper dot? prbly a mother 2 thing
4: 5 # the $
5: 9 # the %
6: 7 # the cent icon looks like an emoji :| 
7: 2 # the '
8: 3 # the (
9: 3 # the )
10: 3 # most likely the * but as an x
11: 5 # the +
12: 2 # the ,
13: 2 # the small minus - or a dash
14: 2 # the .
15: 4 # the /
16: 5 # the 0
17: 5 # the 1
18: 5 # the 2
19: 5 # the 3
20: 5 # the 4
21: 5 # the 5
22: 5 # the 6
23: 5 # the 7 lol
24: 5 # the 8
25: 5 # the 9
26: 2 # the :
27: 3 # the ;
28: 3 # the " but has a pixel to the right
29: 5 # the =
30: 3 # the " but has a pixel going to the left
31: 4 # the ?
32: 5 # the new line dot or @
33: 6 # the A
34: 5 # the B
35: 5 # the C
36: 5 # the D
37: 4 # the E
38: 4 # the F
39: 5 # the G
40: 5 # the H 
41: 1 # the I 
42: 4 # the J
43: 5 # the K
44: 4 # the L
45: 7 # the M
46: 5 # the N
47: 5 # the O
48: 5 # the P
49: 5 # the Q
50: 5 # the R
51: 5 # the S
52: 5 # the T
53: 5 # the U
54: 6 # the V
55: 7 # the W
56: 5 # the Y
57: 5 # the X
58: 4 # the Z
59: 5 # the ALPHA
60: 4 # the BETA
61: 6 # the sigma?
62: 4 # the backward 3 or more like ع 
63: 5 # the OMEGA
64: 1 # another space? i think?
65: 4 # the a
66: 4 # the b
67: 4 # the c
68: 4 # the d
69: 4 # the e
70: 3 # the f
71: 4 # the g
72: 4 # the h
73: 1 # the i
74: 2 # the j
75: 4 # the k
76: 1 # the l
77: 7 # the m
78: 4 # the n
79: 4 # hot dame this is still going the o
80: 4 # the p
81: 4 # the q
82: 3 # the r
83: 4 # the s
84: 3 # the t
85: 4 # the u
86: 5 # the v
87: 7 # the w
88: 4 # the y
89: 4 # the x
90: 4 # the z
91: 2 # the [
92: 5 # the musical note
93: 2 # the ]
94: 6 # the ~
95: 7 # the big O thingy
96: 255 # custom letter with no gfx
97: 255 # custom letter ...
98: 255 # custom letter ...
99: 255 # custom letter all the way to letter ID number 127
100: 255
101: 255
102: 255
103: 255
104: 255
105: 255
106: 255
107: 255
108: 255
109: 255
110: 255
111: 255
112: 255
113: 255
114: 255
115: 255
116: 255
117: 255
118: 255
119: 255
120: 255
121: 255
122: 255
123: 255
124: 255
125: 255
126: 255
127: 255
```