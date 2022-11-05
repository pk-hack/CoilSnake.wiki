### Note
* This tutorial will not teach you how to design. That's _your_ job buddy-o! _:)_
* It's _recommended_ to edit the title screen last, since your main priority in creating a big hack is changing gameplay. If you aren't making a big hack, ignore this. 

_List of files and folders used:_
- `TitleScreen` contains main folders.
- `Background` has the background frame and palette frames.
- `Chars` are the letter sprites and palettes that slide into frame.

# Title Screen
**The title says it all...**

![](https://media.discordapp.net/attachments/788839194872119349/1036782599642808421/Reference.png)
![](https://media.discordapp.net/attachments/788839194872119349/1036782600087408750/00.png)

_(By BigSharkZ)_

![](https://media.discordapp.net/attachments/788839194872119349/1036784599344357418/8114B9F5-F3CB-4E62-9F63-54D0496B2BA8.jpg)

_(By Crafty++)_

![](https://media.discordapp.net/attachments/1029240378869678141/1037002123755401317/unearthed-001.png)

_(By Gabbi)_
### Getting started
Open your preferred sprite/image editing software (in this tutorial, it's GraphicsGale) and open the "Reference.png" file inside the "background" folder. This is the only frame you should care about when first making changes. Since ver 4.1, more VRAM space is available for unique tiles.
![](https://media.discordapp.net/attachments/1029240378869678141/1036999660839116860/unknown.png?width=1246&height=676) 

_(`8x8` grid for mini tile reference.)_

***
## Background
1. Once you have the Reference.png open, you can start designing and changing its colors. (Just don't make any letters or characters yet.) _Whatever you wanna do._
2. When you're satisfied with your result, ask yourself:
* Do I want my title screen to flash?
* Do I want my title screen to have sliding letters?
* Do I want my title screen to be skippable?

These are all important questions to ask because they all affect how your title screen will present itself.

## Chars
* Open the "Chars" folder and "Initial.png." ![](https://media.discordapp.net/attachments/1029240378869678141/1036999327962366053/unknown.png?width=1245&height=676) 
Each letter has a `24x48` grid. You can either remove all the letters by changing every color in the palettes for **ALL** the pngs to RGB values `0,0,0` (so you can have all your letters on the background instead,) or you can change the letters to your liking. It is possible to add more letters, but there isn't an ASM script for that _yet._

## Patches
Add these to a .ccs file in your ccscript folder. They'll be applied automatically when compiling your ROM.
* Gas Station Skip (Disables Letter Slide Animation) - `ROM[0xC4DB33] = "[4C F9 DB]"`
* To keep the Letter Slide Animation, add this - `ROM[0xc3f3d0] = STZ_a(0x9f75)`
* Attract Mode Skip - `ROM[0xC422E4] = "[09]"`