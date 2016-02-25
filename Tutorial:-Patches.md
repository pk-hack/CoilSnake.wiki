# Patches

Over the years, a series of patches useful for EarthBound development have been developed by various people; CoilSnake can apply some of these patches automatically, using the patches.yml file.
EB++, for example, which lets you store variables and perform arithmetic on them; switch it to enabled if you wish to make use of it.

List of patches:

* `Blue Magic`: This patch lets you learn PSI by having an enemy use it on you. E.g., Giygas does PSI Rockin' β on you, and you will learn PSI Rockin' β.

* `EB++ Version 0.999`: This patch expands EarthBound capabilities, like adding approximately 12 000 flags. **WARNING**: 6MB ROMs can’t save with this patch. However, it's recommended to use the 4 MB ROM.

* _Note: There's an improved version of EB++ which contains less bugs (no known bugs at all!) and is improved! It's in the form of CCScript file. Remember to change the file extension to .ccs. [Download](https://files.slack.com/files-pri/T0535DMD8-F0FFWSTUG/download/EBPP_Disassembly_ccs.txt)_

* `General Movement Hack`: Lets you edit movement of NPCs. _Note: EB++ can also do it, and EB++ does it better, so you can just use EB++._

* `Run Button`: Exactly what it says on the tin. Hold the Y button and run!
* `Run Button (Alternate)`: Run Button, but stored on the different place of the game.

_Note: Both of these Run button patches have two particular bugs in-game._

_1. Whenever you try to teleport and such teleport fails, the burnt sprites for the characters will be replaced by the walking animation._

_2. If you die to the Starman DX at Stonehenge and continue from the last saved place being Andonut's lab, the lab will have some tiles (mostly floor tiles) blacked up. This fixes itself once you re-enter the area._

_To add a proper Run button patch to your hack without these bugs/glitches, put this .ccs file made by ShadowOne333 into your ''ccscript'' folder and *DISABLE* both Run button patches from the patches.yml file in order for this to work properly:_

*[asm_run.ccs](https://ssl-forum-files.fobby.net/forum_attachments/0040/5792/asm_run.ccs)

* `Show Sprites Without Flyover`: Exactly what it says on the tin. 