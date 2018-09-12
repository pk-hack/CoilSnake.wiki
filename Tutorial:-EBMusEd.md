The EarthBound Music Editor is a weird relic of a program, with a pretty bad learning curve. However, it can be used to turn EarthBound into a versatile musical instrument, and I'm here to help you practice! (wip, incomplete, far too silly by seven eights)

## Loading a ROM
To load a copy of the game into EBMusEd properly, you'll need an identical copy of it, named something like Reference.smc. This is required to let you save your changes.

You can (or can't??? I've been meaning to get to the bottom of this once and for all) use CoilSnake to expand the base ROM. It has to be [size] bytes, and make sure you've got a header 'cause even the latest build freaks the frick out if there's no header. You can add a header to your ROM with [NSRT](https://www.romhacking.net/utilities/400/). 

## Instrument packs

**[Here is a list of all of the instrument packs in EarthBound and what they contain.](https://gist.github.com/vince94/cb70ddd4c5309c0c52e662f985d6648b)**

So the SPC700 has some pretty restrictive limitations. The note data, instrument samples, and the echo buffer (if you use it) all have to fit into the same 58K (citation needed) of memory. EarthBound has loads of long samples with big filesizes, so the way it gets around it is that it only loads certain ones into memory at a time. Think of the SNES like a makeshift recording studio in a small apartment. You can't fit an upright bass player, an organist, a guitar player, a flute player, and three violinists all in that small room for the entire recording session!
After you click on a song, look at this part of the screen:

![(The instrument pack part of the screen)](https://i.imgur.com/Z1xi2qj.png)

So there's a lot to unpack here.
The group of textboxes on the right show which packs will be used if you play back the song in EBMusEd itself. When you're making a song from scratch, use this to experiment and listen to various instrument packs to decide which one would sound cool/be appropriate for your song.

The group of textboxes on the left show what's currently saved in the ROM. If you want to listen to your song in an emulator and you want to use a different instrument pack, type it in and hit save. This is seperate from File -> Save, which saves the note data you edit in the Edit Song tab.

The Song Address dropdown controls which song is currently loaded into EBMusEd/displayed in the Edit Song tab, and ready to play (and save). It corresponds with information on the SPC Packs tab, which is going to be a massive pain to explain. heck. more on that later??

The noise generator-based instruments don't work properly in the program itself, but you can save your changes and listen in an emulator if you want to use and fine-tune them. They make excellent shaker sounds, or cymbals if combined with volume fade. They also sound pretty cool if you use pitch bend on them.

## Editing note data
explain what note lengths are

explain about how you can add a staccato/note volume code after a note length code, and how this is required for you to hear anything if you're starting from scratch

Use the keyboard to enter notes if you want... The keys are supposedly divvied out like a piano, with white keys and black keys

If you're used to doing things by ear and this infuriates you, use [PK Piano](https://github.com/vince94/pkpiano/releases)! It provides auditory feedback so you don't have to play the song back every time you add a note to tell if it's sour or not

You might want to gain experience with other tracker-like programs like OpenMPT if you're having trouble understanding the program's layout, they're pretty similar and OpenMPT is much less obtuse/a lot easier to have fun with

This part isn't technical advice, but you might want to brush up on music theory, or practice making arrangements of things in other music programs to get t h e   f e e l for it. I've been through piano lessons in elementary school and choir in high school, but all anyone needs is practice! [This tutorial](https://wildmatsu.xyz/ripguide4/) touches on a few concepts relating to this, though it's about a different topic in general.

Now you can be a SOUND  PROGRAM just like those folks in end credits sequences! 

## Special effects
Set channel Volume

Don't set global volume to be FF, the vanilla game uses D0 (iirc. double-check that)

Use the help menu, PK Piano, or make your own TXT file for syntax clarification. For the longest time I used a HALP.TXT file, ordered by how often I found myself using each command

Things like pitch bend last until you explicitly turn them OFF

If you abuse the pitch bend commands, weird stuff happens like in the underground/cave theme

Set echo information!

You might not necessarily want echo in the song you're making, though... If you don't turn it off at the beginning [insert code here] and don't include any commands to _set_ it, it'll inherit the previously-playing song's echo settings, which can make for some weird-sounding glitches

Setting feedback to [FF] is fun

## Saving your changes
explain the SPC Packs tab and how all of that works
explain the offset dropdown

## Import and Export
You can use File -> Export to save a backup of your work, in case the base ROM you're building breaks from too much mucking about with the SPC Packs tab

To import, first choose which song you want to import over

Then use Song -> Clear to clear it

Now go to the song tab (so you can see the empty song) and go to File -> Import

Now go to the SPC Packs tab and look at that mess. eugh

Look for the one that's just 21 bytes. That's the empty song you imported over, delete it and take note of what offset the thing you imported starts

Go to the first tab and use the dropdown to choose that offset. 

Hit CTRL-S to save the song data and the save pack info button to save pack info

Check the song tab one last time to see if it plays back properly!

## Custom Instrument Packs
i dunno ask pinci or h.s, this is pretty unexplored territory

Pinci made [this tutorial](https://www.dropbox.com/s/coch12g7cyejn1x/MrPinci%27s%20Custom%20Sample%20Tutorial.html?dl=0) a while back, try it if you dare

## Listening to your masterpiece
Load up the ROM in SNES9X, BSNES Plus, or whatever you like using! Not zsnes though. zsnes sucks

Use [game genie code] to invoke the debug menu, or change [ROM offset] to [value] to get the game to always load the debug menu on initialization. 
You can also use the debug menu accessible through the ATM Card's help text (explain how to set this up, and again, figure out why ebm likes certain ROMs and can't stand others)

Do you like how the echo sounds?

Do you hear any signs of low Audio RAM? (instruments cutting out, screeching, the SPC700 having a heart attack) If so, you probably used too much echo

