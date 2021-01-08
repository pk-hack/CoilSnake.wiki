# Translating text_misc.yml
Text_misc.yml is difficult to translate because the text in this file will all be inserted back into the same place the text was originally pulled from. This is problematic because it means you cannot make the text any longer than it was originally. So, if a string was originally seven characters in English, it will only be able to be seven characters in your target language.

So, how do you fix this? To understand, we'll first go over the concept of pointers and memory addresses. If you already understand this, feel free to skip over the next section.

## Memory and Pointers
The EarthBound ROM is made up of bits of information, binary values represented by 1s and 0s. To keep things nice and simple, these 1s and 0s are represented by hexadecimal values. Sounds complicated, I know, but believe me. It really does make things much simpler. So! Hexadecimal is pretty simple! It's a method of counting that has 16 values. Where the normal way we count has 10 values (0 1 2 3 4 5 6 7 8 9), hexadecimal has another 6 values for a total of 16 (0 1 2 3 4 5 6 7 8 9 A B C D E F).

So, why is this important? Remember when we setup a font, and we represented each character in the new characters we added with a value like B0? B0 is a hexadecimal value, and when the game sees it in the right context, it knows to print out a character from your expanded font! Very cool. While hexadecimal is used for things like the font, it is also used to indicate locations in the EarthBound ROM. Each byte in the ROM is represented by an address. For reference, a byte is two hexadecimal digits, such as C0, which means each letter in the game text takes up a byte!

When CoilSnake writes all the text you translated into the game, it converts each character into a byte and puts it into the EarthBound ROM. Most of this text is added to a portion of the ROM known as Expanded Memory. It's called this because we made the EarthBound ROM a little bigger so we could add more stuff to it. And since we added things to the game, it means that the original game has no idea that any of that stuff is there. Because of this, we have to change a few things in the original ROM space to let it know where to find our new text.

Luckily, in the original ROM for EarthBound there are thousands of memory locations that contain what is called a pointer. A pointer tells the game where to find a specific value. There are pointers that tell the game where to find sprites, pointers that tell the game where to find strings of text, and much more. By changing these pointers so they point to new locations in our expanded memory, we can let the game know where all the new stuff we've made is.

Changing a pointer is particularly valuable when we have something that is bigger than it was in the original EarthBound ROM.

Modifying pointers can be pretty complicated, but luckily CCScript makes it pretty easy!

## Misc Text
Here is a list of all the different text_misc.yml values. This is a list of links, and each link leads to a downloadable file you can put in your ccscript folder to be able to use a string longer than in the English version of the game. If the translated string for any of these is the same size or smaller than the original English value, then you don't need to use the file for that text. BUT, if your translation is bigger at all, you should put the file for that string in your ccscript folder. If any of these do not currently have a link, it's because I haven't looked into how to make a fix for that text. Send me a message and I'll look into getting a file for it!

Also, for all of these files to work, grab my copy of [asm65816.ccs](https://gist.githubusercontent.com/ShadowOne333/a1220d9d864420194f50598380653a3e/raw/0802c0f5313d782debfdad0754c6152c90cee9a9/asm65816.ccs) and put it in your ccscript folder. It has some extra commands I added for pointers.

**Ailments**  
  * Ailment 01  
  * Ailment 02  
  * Ailment 03  
  * Ailment 04  
  * Ailment 05  
  * Ailment 06  
  * Ailment 07  
  * Ailment 08  
  * Ailment 09  
  * Ailment 10  

**Battle Menu**  
  * Auto Fight  
  * [Bash](https://gist.githubusercontent.com/ShadowOne333/a1220d9d864420194f50598380653a3e/raw/bb10471f91519af34ccb583ee7e0ecd254d00141/bash.ccs)  
  * Defend  
  * Do Nothing  
  * Goods  
  * Mirror  
  * PSI  
  * Pray  
  * Run Away  
  * Shoot  
  * Spy  

**Equip Menu**  
  * Arms  
  * Arms Window Title  
  * Body  
  * Body Window Title  
  * Defense  
  * No Equip  
  * Offense  
  * Other  
  * Other Window Title  
  * To  
  * Unequip  
  * Weapon  
  * Weapon Window Title  

**Item Menu**  
  * Drop  
  * Give  
  * Help  
  * Use  

**Menu Action Targets**  
  * Where  
  * Where 2  
  * Which  
  * Who  
  * Whom  

**Other**  
  * Lumine Hall Text  
  * Player Name Prompt  

**Out of Battle Menu**  
  * Check  
  * Equip  
  * Goods  
  * PSI  
  * Status  
  * Talk to  

**PSI Menu**  
  * PP Cost  
  * Row Back  
  * [Row Front](https://gist.githubusercontent.com/ShadowOne333/a1220d9d864420194f50598380653a3e/raw/bb10471f91519af34ccb583ee7e0ecd254d00141/Row_Front.ccs)  
  * Row To  
  * To all enemies  
  * To all of us  
  * To all of us 2  
  * To enemy  
  * To one enemy  
  * To one enemy 2  
  * To one of us  
  * To one of us 2  
  * To row of foes  
  * himself  

**PSI Types**  
  * Assist  
  * Offense  
  * Other  
  * Recover  

**Starting Text**  
  * Ask Name 1  
  * Ask Name 2  
  * Ask Name 3  
  * Ask Name 4  
  * Ask Name Food  
  * Ask Name PSI  
  * Ask Name Pet  
  * Confirm All  
  * Confirm All No  
  * Confirm All Yes  
  * Confirm Delete  
  * Confirm Delete No  
  * Confirm Delete Yes  
  * Confirm Food  
  * Confirm PSI  
  * Continue  
  * Copy  
  * Copy to where?  
  * Delete  
  * Select Sound  
  * Select Sound Mono  
  * Select Sound Stereo  
  * Select Speed  
  * Select Style  
  * Set Up  
  * Start New Game  
  * Text Speed  
  * Text Speed Fast  
  * Text Speed Medium  
  * Text Speed Slow  

**Status Window**  
  * Defense  
  * Exp. for next level  
  * Experience Points  
  * Guts  
  * Hit Points  
  * IQ  
  * Level  
  * Luck  
  * Offense  
  * PSI Prompt  
  * Psychic Points  
  * Speed  
  * Vitality  

**Window Titles**  
  * Escargo Express Window Title  
  * Phone Window Title  