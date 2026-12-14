## Welcome to the Library
Here is your complimentary [Town Map](https://www.openstreetmap.org).

Put links to the best CCScript creations here. 

Please upload them to [Gist](https://gist.github.com) using your GitHub account, and then edit this page and add the link.

## Table of contents
* [Essentials](#Essentials)
* [Assembly macros](#Assembly-macros)
* [Bonuses](#Bonuses)
* [Expansion scripts](#Expansion-scripts)
* [Convenience](#Convenience)
* [New gameplay features](#New-gameplay-features)
* [Experimental](#Experimental)
* [Debugging and bug fixes](#Debugging-and-bug-fixes)

## Essentials
Lots of scripts here rely on these, so you should include them in every project.
### [asm65816.ccs](https://gist.github.com/HS39/860d79169459dc256acfbeecdb3e2281) by Mr. Accident
* Reference this in your ccs files to do ASM magic
### [jsl_rts.ccs](https://gist.github.com/tolmar/1d4c73349d4404791e0ea82369b08fdc) by Catador
* Macros that allow asm code to JSL into functions that return via RTS
### [ASMRef](https://gist.github.com/HS39/32436ae8b27aac7fb956bc03cf4c8244) by H.S
* A collection of labels/shortcuts to various ASM functions in the ROM
* (Not really essential anymore, but a lot of older assembly patches require it.)

## Assembly macros
Make tedious ASM tasks less tedious.
### [attack_script](https://gist.github.com/tolmar/605cf2ad11dc4456cd0cb12f432cf9bc) by JTolmar
* Macros that allow making custom attacks without assembly knowledge
* Looks like weird Lisp
### [menu_macros](https://gist.github.com/tolmar/e0e7bfa431b95456d0c9e59edadf343f) by JTolmar
* Macros to make custom menu assembly easier (still not that easy)
* Still looks like weird Lisp
### [battle_menu](https://gist.github.com/tolmar/b19f795a6a153740ed0860bb40f8b395) by JTolmar
* Macros to make it easy to edit the main battle menu (the bash/goods/psi/spy/pray/mirror menu)
* Also edits the autofight AI!
* Requires menu_macros.ccs
* I sure hope you like weird Lisp

## Bonuses
Things that aren't necessarily CCScript, but are still very useful.
### [Notepad++ Syntax Highlights for CCScript](https://gist.github.com/Supremekirb/0f6b1566094cb71b3c40114e9254db50) by JTolmar (additions by Supremekirb)
* If you're using Notepad++, this adds syntax highlighting for .ccs files to it. Add it from Language -> User Defined Language -> Open User Defined Language folder.

### [VSCode Syntax Highlights for CCScript](https://marketplace.visualstudio.com/items?itemName=joelday.coilsnake-vscode) by Joel Day
* If you're using VSCode, this adds syntax highlighting for .ccs files to it. Add it in the Extensions panel.

### [Vim Syntax Highlights for CCScript](https://github.com/pk-hack/ccscript_vim) by kiij
* If you're a turbo nerd, this adds syntax highlighting for .ccs files to Vim. If you're using Vim then you probably know how to add it.

### [RAM defines](https://gist.github.com/Supremekirb/33089ef23ef1e3677d80f38479e4cb2e) by SupremeKirb
* Now that ebsrc doesn't have pointers commented, it's hard to get RAM values.
* This file defines the pointers for all RAM labels from ebsrc.
* It's also got all the unused space documented.

### [VSCode Build & Run](https://gist.github.com/Supremekirb/4e58babe60279f7908823da88cec2699) by SupremeKirb
* For VSCode users, build and run your hacks with keyboard shortcuts.
* You will need the source version of CoilSnake on your system.
* Works for Windows and Linux.
* Place in the `.vscode` folder and fill in `settings.json` to use it!
  * You will need to install [this extension](https://marketplace.visualstudio.com/items?itemName=discretegames.f5anything) for running the hack.
  * By default, Ctrl+Shift+B to build and F5 to run.
#### IMPORTANT INFORMATION FOR USING IN A GIT REPOSITORY
* After adding the files, `settings.json` should be ignored as every user will configure it for their own system.
* To do so, run the following in the project folder: `git update-index --skip-worktree .vscode/settings.json`

## Expansion scripts
These scripts make it so you can add new entries to several tables! Please note that they will overwrite their `.yml` cousins. (There are EB++ related scripts here as well.)

### [Six letter names](https://gist.github.com/Vittorioux/0c49a1ae1ef14d948050fcab857df147) by Vittorio, Chaz, and D-Man
* One of the most sought after modifications since the PK Hack community started. This script lets you have 6 letter names without any cheating or faking.
* It works by sticking the characters in the HP/PP boxes closer, which may not look the best for certain names or combinations of symbols.
* Since this script shares a portion in RAM with the `expand_flags` script, make sure to set up the right block inside this file, depending on whether you're also using `expand_flags` or not (thanks, cooprocks123e!).
* Get a naming skip patch compatible with six letter names [here](https://gist.github.com/Vittorioux/6465c51c8d59b99ff95fe4cf4909dd6d)!

### [CCExpand](https://github.com/charasyn/CCExpand/) by cooprocks123e
* Use this to write your own control codes in ASM
* To use, write an ASM function and then add it as a new control code in the `CodeTable` section in the `ccexpand.ccs` file
* Alternatively, use the version with cc_asmcall under `quick-start` - then you can do `cc_asmcall(LabelOfAsmFunction, RET_NONE)` without having to add your ASM function to the `CodeTable`

### [expand_flags.ccs](https://gist.github.com/charasyn/629e9fa8ed7d6bbb6fa90b2e7745530a) by cooprocks123e
* Add more event flags (up to 0x8e8) to the game without including EB++

### [Extended Battle Action Table](https://gist.github.com/D-Programming-Man/57f4ba1d3f8a8ff84d2bd19871afe869) by D-Man
* The game normally has 317 battle actions, but this script lets you add even more (in addition to editing the existing ones).
* Please note: This script overwrites the `battle_action_table.yml` file in your project folder.
* Special thanks to **the_kirby** for finding all of this table's ASM addresses.

### [Extended Movement Script Table](https://gist.github.com/CataLatas/76700c2781bcfade26953ef4cc827862) by Catador
* The game normally has 895 movement scripts, but this script lets you add even more.
* This script defines commands for creating custom movement scripts from scratch, with a syntax _vaguely_ resembling ASM.
* This includes a big documentation detailing every "instruction", along with useful concepts like callbacks, tasks, variables and the "result" register. It also includes 3 fairly simple example movement scripts that you can use as a starting point to build more complex, custom ones.
* Please note: Movement scripts are very different from CCScript and ASM (even though their syntax is _vaguely_ similar to ASM). For this reason, it might take time until you get used to writing custom scripts without causing a catastrophe (i.e., a crash).
* This link has the files `movement_reloc`, `movscr_codes`, and `movscr_examples`
* It may be useful to refer to the game's original scripts in this format: [link](https://gist.github.com/Vittorioux/9d7ff0e33f16e78f70432d084e95364d)

### [Extended Naming Screen Character Table](https://gist.github.com/PhoenixBound/3ea18b40de28a6fde6768b22e7d1563b) by PhoenixBound & ShadowOne333
* The game normally only uses 4 rows of characters in the Naming screens for both the beginning of the game and the Player's name, and the 5th one for switching between capital and small. With this script, you can now have an additional 5th row, and the CAPITAL/small row will be the 6th one, just above "Don't care".
* The script explains in detail, under the LAYOUTS comment, how to add a 5th row of characters to both the small and capital boxes in comments. Usually, the 5th row will take values from B0-B9 and C0-C9 from the font layout image (0.png).
* If you want to add your own custom letters/characters, be sure to read properly the CHARACTER CONVERSION TABLE comment detailed also in the script.

### [Extended Playable Char GFX Table](https://gist.github.com/D-Programming-Man/9d0561fb438d8279e8e3bec1b1a6ecae) by D-Man
* The game normally only supports 17 sprites for playable characters, but this extends that table to allow for more!
* This script was created to implement having alternate sprites that give all four party members new costumes, enabled and disabled via event flags.

### [Extended PSI Ability Table](https://gist.github.com/D-Programming-Man/0cefeecebe037ed1d440c73bad1c4df2) by D-Man
* The game normally has 52 PSI Abilities, but this script lets you add even more (in addition to editing the existing ones).
* Please note: This script overwrites the `psi_ability_table.yml` file in your project folder.
* Special thanks to **the_kirby** for finding all of this table's ASM addresses.
* (If interested in _expanding_ the PSI animations, JeffMan made a tutorial on how to do so [**here**](https://github.com/jeffman/EbPsiAnimationEditor/blob/master/additional-animations.md). _Just keep in mind it's a pretty advanced thing in hacking_).

### [Extended Enemy-Perspective Battle Animations](https://gist.github.com/Rickisthe1/8548ec9a286420cd44c49f1736d1ffb0) by Vittorio
* Makes it possible to have additional enemy-perspective battle animations that can either be swirls or ASM scripts for miscellaneous battle animations, like PSI attacks and assigning them to an argument for the `[1C 13 XX YY]` Control Code.
* If you're going to be using extended battle actions and PSI abilities, you're going to want to use this.
* RGB values must be divided by 8 in hex. `0 - 1F`

### [Extended PSI Letter Table](https://gist.github.com/tolmar/2569dd414ed3f128724f5ff60bd99220) by JTolmar
* Extends how many letters PSI can use (alpha, beta, gamma, etc), so you can add your favorite Greek letters
* Requires D-Man's Extended PSI Ability Table

### [Extended Window Table (expand_text_windows.ccs)](https://gist.github.com/charasyn/26027b350fd9dd84c0420f7de469c616) by cooprocks123e
* Normally, there are 53 different window types in the game, with different locations and sizes on screen.
* This expands it so that there can now be 106 different window types.
* No longer will you have to overwrite a pre-existing window type!

### [Extended Flyover Text Table + Tools](https://gist.github.com/Supremekirb/331f1992fd5deba4035e1797b4c0bf42) by Supremekirb
* *NOT A TOOL FOR EDITING THE INTRO CUTSCENE.* 
* The game normally has 8 flyover text pointers, but this script lets you add more.
* It also includes a movscr command to summon flyover text whenever you like, as well as an example script you can use.
* Requires asm65816 and movscr_codes.

### [Extended Enemy Groups Table](https://gist.github.com/Vittorioux/d40c24bc1aafd8545b0fbdbd64f985ea) by Vittorio
* The game normally has 484 enemy groups, this script lets you add more.
* You still edit groups 0-483 normally through `enemy_groups.yml`.
* This script doesn't expand the Map Enemy Groups table!
* If you want to be able to mark each group individually as a normal or boss one (instead of what the game does, i.e. groups 448 and higher marked as bosses), use [this script here](https://gist.github.com/Vittorioux/b9e1b3c62e60988b68c8c7c04212e648).

### [Extended Presents](https://gist.github.com/tolmar/e6e890ce6d38d002c6fc23b2776d4bbd) by JTolmar and phoenixbound
* Provides an easy macro for making a new present type script.
* You know, like how it says different stuff for trash cans, chests, and actual presents.
* This way you only need to put in three bits of text, instead of thinking about all the edge cases.

### [Warp Styles DX](https://gist.github.com/Supremekirb/09f9f7843d87d6ebd3086eb3a673f559) by Supremekirb
* The game normally has 34 warp styles (the way the screen fades and what sounds play when warping). You can now add more.
* Also, this script adds support for fading the screen to a colour besides black or white!

### [EB++ Disassembly v1.1](https://gist.github.com/D-Programming-Man/a5f0ceea5a8ff52905a436ff048f9d93) by the_kirby
* EB++ does various things:
  - adds more event flags to the game
  - create sprite with movement script pointer, and similar commands
  - a "window title" command that might erase your save
  - a whole bunch of pseudo-registers for doing basically ASM programming but it's actually CCScript
  - asmcall
* This file compliments the `ebpp.ccs` file below. It contains all the commands that make it work.

### [ebpp](https://github.com/pk-hack/mobile-sprout/blob/master/lib/ebpp.ccs), [ebpp_mem](https://github.com/pk-hack/mobile-sprout/blob/master/lib/ebpp_mem.ccs), and [ebpp_std](https://github.com/pk-hack/mobile-sprout/blob/master/lib/ebpp_std.ccs)
* `ebpp` _defines_ all the commands that are in EB++ (the disassembly above) so you can actually use them. It might be a good idea for the community to merge these two files in the future.
* `ebpp_mem` creates a system for storing data using a heap data structure using those pseudo-registers, for if you want to start trying to write C++ code for fake ASM but it's actually CCScript
* `ebpp_std` creates more functions that would be useful for trying to write C++ code for fake ASM but it's actually CCScript, and a random number generator for that system

## Convenience
Scripts that make it easier to edit things and replicate vanilla behaviours in your own scripts.
### [Edit EarthBound's Introduction](https://ssl-forum-files.fobby.net/forum_attachments/0035/5575/intro.ccs) by H.S
* Allows easy access to editing EarthBound's introduction (flyover scene, meteor crash).
* You can still change the intro without this; this just re-creates the vanilla flyovers and provides macros to change them.
* There is an [updated version here](https://gist.github.com/charasyn/d102e6e9a170766c1452dc5de0175b3d) by cooprocks123e which allows you to set flags before the map loads - this is useful if you want Onett to be daytime, for example.

### [Skip Logos](https://gist.github.com/Anonymous941/89745447d96ac6b69212d1b5f2b853f7) by Anonymous941
* Changes the screen that appears immediately after resetting
* This can be used to automatically skip the 3 logos (Nintendo, Ape, Hal), start directly at the title screen, and more

### [Naming Screen Character Animation Changer](https://gist.github.com/PhoenixBound/7ec3362ac8e6465b35330d59f885243d) by PhoenixBound and Tzepish
* Changes the sprites that show up on the naming screen, the sprites on the summary for the naming screen, and the movements the sprites all execute.

### [File select window flavor](https://gist.github.com/Anonymous941/20dc32bbb5d442b76d7f360dea14908d)
* Lets you edit which window flavor is used on the file select menu
* "Naming Screen Character Animation Changer" can be used to also select it by default

### [Multiple BGs for the new game setup](https://gist.github.com/Vittorioux/70791ee919cf82f77e2e88f45d3917e2) by Vittorio
* Lets you have three different backgrounds during the file select menu at the start of the game, with a fade out and fade in.
* One for the file select menu, one for the new game setup, and one for the naming screen.
* asm65816.ccs is needed for this script to work.

### [Edit the Time Spent on the Three Logos](https://gist.github.com/Ari3s220/f2a90d8882272ee4dc530d46099ac178) by Ari3s
* As the title entails, this script makes changing the time spent on each of the three logos much more accessible via ROM overwrite commands and simple ASM.
* asm65816.ccs is needed for this script to work.

### [Editable Misc Battle Text](https://gist.github.com/Ari3s220/c7c770ec092f098bfe30f0412b661a2a) by Ari3s
* Allows for easy editing of text pertaining to the Mirror command, for when a party member goes down, when you or an enemy is/are ambushed, etc.

### [File Menu Rewrite & Difficulty Selection](https://gist.github.com/tolmar/6153e507d3ef521d6de524fdc9cead2c) by jtolmar
* Rewrites the file setup menus with enough macros that it should be relatively easy to edit them without a great grasp of assembly. The example adds a difficulty selection menu.

### [Warp anywhere easily](https://gist.github.com/Vittorioux/bf516667a3e3f9db9a8dd322f4cee917) by Vittorio
* Warps in EarthBound normally work following the teleport destination table which has a limited number of entries, this script adds a cc_asmcall macro (`cc_warp`) so you can warp to arbitrary coords without having to use that table.
* asm65816.ccs, CCExpand and cc_asmcall are needed for this script to work.

### [CCS Effects](https://gist.github.com/Vittorioux/073c5e0b1eddf9f432e631e79ed2dadf) by Vittorio
* This script adds a few cc_asmcall macros for effects, like fades, a letterbox for cutscenes, ellipses and brightness changes.
* asm65816.ccs, CCExpand and cc_asmcall are needed for this script to work.

### [Easier hotsprings](https://gist.github.com/Vittorioux/b09f3e4eff7df7d977a7a1f13931310b) by Vittorio
* Hotspring movement scripts (683 and 684) normally work by checking if the player is in a certain area, this script changes it so instead it checks if the player is in shallow water.
* This should make it easier to add new hotsprings by having water tiles and an NPC with movement 683 or 684 nearby. It also means the hotspring's should be the only water tiles in the area.
* asm65816.ccs is needed for this script to work.

### [Font Changer](https://gist.github.com/ShadowOne333/d081d29731f421c9fd24be532bd9b91a) by D-Man
* Modifies the CC_1F control code tree
* This will add [1F 32], [1F 33], and [1F 34] so that you can switch fonts. This will mirror what you will see in the Font folder.

- Usage:
  - `[1F 30] = Normal Font`
  - `[1F 31] = Saturn Font`
  - `[1F 32] = Big Font`
  - `[1F 33] = Battle Font`
  - `[1F 34] = Small Font`

### [Easy Boss/Battle Phases](https://gist.github.com/danisbravely/74d39b16e80484563e2512cc61499510) by DanSora
* Adds a new command for transitioning and switching enemies, music, and backgrounds at the end of battle
* This makes it possible to create "Phases" for boss fights or other battles, similar to the Carbon/Diamond Dog or Giygas.
* Might be a bit buggy or weird (usually depending on what BGs you use.)
* Requires asm65816, asmref, and JSL_RTS

### [Branching Dialogue System](https://gist.github.com/ShadowOne333/159191bececdae6ef6ab331aaf355984)
* An implementation of branching dialogue via EB++
* [general.ccs](https://gist.github.com/ShadowOne333/159191bececdae6ef6ab331aaf355984#file-general-ccs) of this contains a bunch of other miscellaneous useful commands too

### [Reset Routine](https://gist.github.com/D-Programming-Man/d7b7e108000804bb701384afbbcd6d5d) by D-Man
* An ASM routine that resets the game when executed.

### [Item Auto Revive Party](https://gist.github.com/IamRifki/58e112ba0ec7885b80a2e69d85d6a636) by D-Man
* Makes an item revive one of your party members automatically.

### [Title Window](https://gist.github.com/D-Programming-Man/03866662811d14787c01bf6056da924f) by D-Man
* A simple rewrite of an old script I made for [MaternalBound Redux](https://github.com/ShadowOne333/MaternalBound-Redux/tree/7e56545e91581afc872d3ae61f0ac7fd4358d9a7). With this you should be able to title windows with names or whatever text you want.
* Requires JTolmar's [menu_macros](https://gist.github.com/tolmar/e0e7bfa431b95456d0c9e59edadf343f) and Catador's [cc_asmcall](https://github.com/charasyn/CCExpand/blob/main/quick-start/cc_asmcall.ccs) scripts.

### [Fast Overworld Movement](https://gist.github.com/tolmar/e4dddab489033215a134695103f53311) by jtolmar
* Allows normal movement speed in swamps and the Lost Underworld, and makes skip sandwiches work on stairs and ladders.

### [Switch Text Windows](https://gist.github.com/HS39/b9d0477b9dff45bf3961c620fa6aecc5) by H.S
* This script gives you the ability to change what a text window does whether it be for dialogue or showing stats.
* If you want a version that uses the same text window for the PSI menu and the PSI use text you can use [this version](https://gist.github.com/HS39/0604acc1b901a7c5e89b80443d2be11f).

### [Custom Text Windows](https://gist.github.com/charasyn/994cd5a5ea4f0f90c7880288514027fe) by cooprocks123e
* This script allows you to set the window size and position from CCScript when creating a window.
* Requires the [extended window table](https://github.com/pk-hack/CoilSnake/wiki/CCScript-Library#extended-window-table-by-cooprocks123e) from above.
* If you don't want to expand the text window table, you can use [this version](https://gist.github.com/charasyn/64cecb2634c6420d14eabca4a7da6b09).

### [Lucky Sandwich Revamp](https://gist.github.com/ShadowOne333/255b96f2e50df610495ee46639cbe948)
* The original game randomizes which one out of 6 Lucky Sandwich items you get when purchasing it from a shop. This script modifies the default Battle Action for the Lucky Sandwich (item ID 226) to use a custom battle action which randomizes its effect on use, randomizing between 1 out of the 6 possible effects from all the Lucky Sandwiches.
* Frees up 5 items slots that were originally used by the other 5 Lucky Sandwich item entries (227-231) in item_config_table.yml
* Requires [asm65816.ccs](https://gist.github.com/HS39/860d79169459dc256acfbeecdb3e2281) file as well as the [ASMRef.ccs](https://gist.github.com/HS39/32436ae8b27aac7fb956bc03cf4c8244) file in order to compile correctly, as well as the [Extended Battle Action Table by D-man](https://gist.github.com/D-Programming-Man/57f4ba1d3f8a8ff84d2bd19871afe869) in order to add the new battle action for the Lucky Sandwich.
* Make sure to read the two additional modifications listed at the beginning of the file for proper implementation of this code.

### [Expanded Shops](https://gist.github.com/ShadowOne333/a99bc53cc5e035933831a5f4ef7d1a28) by ShadowOne333
* Normally, there are 65 different shops entries in the game, each with 7 different items.
* This expands it so that there can now be 255 different shop entries.
* No longer will you have to overwrite a pre-existing shop entry, like Shop 49.
(Shops 64 and 65 might be unused too, but with this hack we don't need to worry about those two).
* Requires the [item_definitions.ccs](https://gist.github.com/ShadowOne333/33609e621e82fa7896b740bf6f9e7c73) file as well as the [asm65816.ccs](https://gist.github.com/HS39/860d79169459dc256acfbeecdb3e2281) file in order to compile correctly
* Could probably work alongside the New Shops+Bulk buying script below.

### [New Shops + Bulk-buying (V2)](https://gist.github.com/Supremekirb/2cc0fb5aee338a7c4c3ccc11b5d99025) by Supremekirb (w/ cooprocks, based off old scripts from the forums)
* Makes adding custom shops to the game very easy.
* Now has full feature & code parity with vanilla shops.
* Adds the feature of bulk-buying items! Can also be disabled if you don't like it.
* Requires asm65816 and CCExpand. Follow the instructions in the file for installation.

### [Integrated Bulk-buying](https://gist.github.com/EpicSignal/81cc232ad7133119ed69502d05dd2b35) by Atlantixa and EpicSignal
* Adds the option to bulk purchase items into EarthBound's default shops.
* Built off of SupremeKirb's original New Shops + Bulk-buying [script](https://gist.github.com/Supremekirb/2cc0fb5aee338a7c4c3ccc11b5d99025) and modifications done by Atlantixa.
* Requires asm65816 and CCExpand. Check out the setup instructions in the file.

### [Easy deaths](https://gist.github.com/tolmar/3edffb0cff9f842acb3f23fc2dc177f4) by JTolmar ###
* Makes it so dying doesn't halve your money.
* Makes it so all the kids revive with full HP/PP on death. (There's a comment near the bottom of the file that says how to disable this.)

### [Change the AI of Temporary Party Members](https://gist.github.com/doublepluscrafty/4d3b51b7ca5548c9fdf99716d3d45df4) by Crafty++
* Lets you change the properties of temporary party members like Tony, the Flying Men, or Teddy Bears

### Modify Overworld Animated Tiles by Crafty++
* Made up of two tables: the [Animated Tile Graphic Table](https://gist.github.com/doublepluscrafty/6d241253a0ac4e0acf5647778d55dfd9) and the [Animated Tile Configuration Table](https://gist.github.com/doublepluscrafty/ab9aa147ea4f9b5b2121c0269ccf0301).
* Requires asm65816

### [Edit the EarthBound logo's letters' movement](https://gist.github.com/Supremekirb/6b9ba5e28403178b8b0ed9f088581d57) by JTolmar and SupremeKirb
* Lets you change the positioning and movement of the letters.
  * For ActionScript experts, you can also make brand new scripts for them.
* Requires movscr_codes and movscr_reloc.

### [Edit the Gender/Pronouns of Playable Characters](https://gist.github.com/PhoenixBound/d99c81f05ada574cf061401868d3f727) by PhoenixBound
* Changes whether Ness/Paula/Jeff/Poo are referred to as he/she/it in battle actions and in the low HP overworld message
* Useful for hacks with a completely different cast of four playable characters.
* Other overworld messages containing dynamic pronouns are handled in script logic instead, with the party member's ID held in a script register. This file doesn't touch those, since it wouldn't even work in projects that decompile the script. You have to make the changes to those utility scripts/make brand new utility scripts yourself, using `result_is` or the \[09 ...\] control code or similar.

### [`stdext` - Commands Missing from the CCScript Standard Library](https://gist.github.com/PhoenixBound/1cbd84af035c7395911559e349a729a3#file-stdext_only_new_commands-ccs) by PhoenixBound
* Normally, there are many control codes in EarthBound that are difficult to write out in CCScript, because you need to manually write out hex for them. This can be error-prone and difficult to read, especially when dealing with numbers split across multiple bytes (like needing to write `23 01` for 0x0123, or 291 in decimal).
* This script contains CCScript `command`s representing every control code in the game. So instead of `[03]`, you can say `promptw`, and instead of `[19 22 01 02 64 00]`, you can say `get_dir_from_char(1, TO_NPC, 100)` ("get direction from party character 1 to NPC 100").
* There are two download options. You probably only want the second one, `stdext_only_new_commands.ccs`, for your own hack.

### [Fade tools](https://gist.github.com/Supremekirb/1c527b3798b91cadf2b996c238170fde) by Supremekirb
* Adds CCScript commands to fade the screen in and out at any point.
* The duration, palette masking, if Actionscripts should run, and even the colour can be specified.
* Also, adds some standardised ASM functions to perform fades, which are equally configurable.
* You can also use its documentation as a reference and write your own fade logic.

### [Better Battle Swirls](https://gist.github.com/PinkSwitch/516204ad9f96ee4544c603dc5c770b18) by Pink Switch
* Allows enemy groups to have specifically set pre-battle swirls instead of boss swirls being hardcoded to entries above 448.
* The swirl type will be determined by the Sound value of the first enemy in the battle group.

### [Fallible Money Giving Commands](https://gist.github.com/PhoenixBound/6da220aa0eda7a26442ad519d0800b5c) by PhoenixBound
* This script adds commands that make it possible to give money to the player (as with the `givemoney` command) in more reliable/complex ways.
* For example, you can refuse to give the player money unless they can receive the whole sum, or send the part they can't hold to their bank account.
* Requires asm65816 and CCExpand. See the Setup Instructions at the top of the file for details.

### [Check for Character in Party](https://gist.github.com/Supremekirb/a7ed2d3285a164cf957ce4133b012fa4) by SupremeKirb
* Adds a control code to check for a character's presence and position in the party.
* Normally, the game relies on flags to check if somebody is present. This can get out of sync if you're not careful. This addresses the problem by adding an explicit check.
* Requires CCExpand. See file for setup instructions.

### [Get Item Quantity](https://gist.github.com/Supremekirb/2c5e729dc67a8d8a36a7744c5c84ab5a) by SupremeKirb
* Adds a control code that gets the total amount of a particular item that all current party members are carrying.
* Requires CCExpand. See file for setup instructions.

### [Variable Commands](https://gist.github.com/LocalcallStudio/014f2a638f2ac3d52a324a7c70828342) by Local call Studio
* Adds a LOT of control codes (and macros) that allow you to control variables without any assembly knowledge
* Requires CCExpand and expand_flag (it's not really needed but recommended)
* For more info look into the file

## New gameplay features
The coolest section. Possibly.

### [Multiple Character Bicycle](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/Project/ccscript/redux/multichar_bike.ccs) by ShadowOne333
* Ride the bike even when there's two or more characters in your party.
* Adds a little side-car to the bike when there's 2 or more characters in the party, after all they need to go somewhere when using the bike.
* Requires [asm65816.ccs](https://gist.github.com/HS39/860d79169459dc256acfbeecdb3e2281) to compile
* Make sure to read the start of the file for further information and changes needed to be made in the CCScript dump for it work properly.
* The following sprites are needed in your Project inside SpriteGroups. They're numbered 477-480, but they can be renamed/replace any existing Sprite inside SpriteGroups. They use the same dimensions as sprite 7 inside sprite_groups.yml. (If you want to use them as-is, you need a specific version of Coilsnake that allows for expanded sprite groups to be used past sprite 463, you can get it here [Coilsnake-Next](https://github.com/ShadowOne333/MaternalBound-Redux/raw/refs/heads/main/CoilSnake%20(Py3.8-win32).zip) )

    <img width="128" height="192" alt="477" src="https://github.com/user-attachments/assets/4f3054bc-bea8-4816-baed-70b177e937a3" />   <img width="128" height="192" alt="478" src="https://github.com/user-attachments/assets/8f1e8e0a-8c5a-4dd8-be19-6415b62a15f9" />   <img width="128" height="192" alt="479" src="https://github.com/user-attachments/assets/4b9096ba-9d86-479f-81a3-c71613d79c41" />   <img width="128" height="192" alt="480" src="https://github.com/user-attachments/assets/55177a1e-4434-42ad-bdc1-7404779b584e" />

### [Multiple Bosses in a Single Battle](https://github.com/Messianic/Schtuffz/blob/main/Boss_Check.ccs) by Messianic & vittorio
* Now you can have more than one boss enemy in battle and killing one will not destroy the other!

### [Per level message](https://gist.github.com/tolmar/bb4d2161ad6555fa79b4b65a16188e60) by JTolmar
* Gives each character/level its own unique CCS message that plays right after the "is now level X" message

### [Checkable People](https://gist.github.com/tolmar/f56d9db4222afcc9d18f9d3adbc9b854) by JTolmar
* Makes it so specific NPCs can be both "check"ed and "talk to"ed.

### [Repel Sandwiches](https://gist.github.com/tolmar/c51c6f6449e0aaa4f469a5defcbd4b04) by jtolmar
* Makes it so the Skip Sandwich flag also turns off spawns. Because everyone and their Mother 2 uses a run patch these days, why not make the sandwich useful?

### [Toggle-able run button](https://gist.github.com/tolmar/5ba0d264c4e4f9fbdf89f9957e584d9c) by jtolmar
* Makes "Y" the run button, and adds an event flag that controls whether you run when the button is pressed, or run when it's not pressed. Unlike the standard run button patch, this one also leaves the skip sandwich flag alone. Useful if you're using the "repel sandwiches" patch above.

### [Mute music flag](https://gist.github.com/tolmar/6e4b02ceba64d983451d290a17728cf1) by jtolmar
* Adds an event flag to the game that mutes all music, but allows sound effects to play normally.
* Unlike music_stop, this persists across doors, screen reloads, cutscene music playing, and battles.

### [Learn PSI with event flags](https://gist.github.com/Vittorioux/21470f34d14f40cd33b1656b63c13676) by Vittorio
* This script lets you make PSI moves available based on the state of event flags, in addition to level (default).
* Doesn't use EB++, only `asm65816.ccs` is required.
* Included PSI sort order fix by cooprocks123e.

### [Blue Magic with Level Ups](https://gist.github.com/ShadowOne333/38c184c39014ec19843805996f84acff)
* Allows character to learn PSI on levelup but also dependent on a flag. Uses EB++

### [Run Button script](https://github.com/ShadowOne333/MaternalBound-Redux/raw/master/ccscript/asm_run.ccs) by ShadowOne333
* Reworks the Y button to work like a Run Button in-game, similar to the Run Button in Mother 1/Mother 3.

### [GoodsMenuEquip](https://gist.github.com/livvy94/c96b5ef781b9cba2226e515d1498e440) by Chaz (On Livvy's Github.)
* Lets you Use equippable items in the Goods menu to equip them, a la EarthBound Zero!

### [Colored Text](https://gist.github.com/PhoenixBound/79acfd7fc77736c8e37cfa22514f0ecc) by PhoenixBound
* Adds support for changing the text color to any RGB color. See the beginning of the file for setup instructions and limitations to keep in mind.

### [Easy Portraits](https://gist.github.com/felixrodent/dbff8cc1cb9ba9fbac79e337a48ad7f0) by felix.rodent
* This file makes it extremely easy to add dialogue face portraits to your romhack. 
* You are encouraged to edit and create new windows to experiment with, but for basic use, this file should be rather simple to setup.
_(Encouraged that you download the [zip file](https://drive.google.com/file/d/1LAtJvPBbsM8f3MJRJYbzekX1ovkRjGos/view?usp=sharing) for faster 'drag n' drop' capabilities.)_

### [4 Digit HP/PP Window](https://gist.github.com/D-Programming-Man/cf3995628253b430d30cd920f98abf6d) by D-Man
* Extends HP and PP odometers to have four digits!
* Created for Mother Tensei, for some of that trademark Shin Megami Tensei difficulty
* NOTE: read the comments in the version 1.2 in the file (scroll down, you'll see it), they are important.

### [Animating and Floating Enemy Battle Sprites](https://github.com/D-Programming-Man/AnimateEnemy) by D-Man
* IMPORTANT: This is a rewrite of an old enemy sprite animation script. If you do happen to have my old `Animate_Enemy_...` and `Enemy_FLoat_...` files from this [repo](https://github.com/D-Programming-Man/Battle-Hack-Scripts), I **HIGHLY RECOMMEND** you delete them and use this one instead.
* This repo contains scripts to animate enemy battle sprites as well as making them float, if you want to.
* Contains a folder with template images on how the enemy sprite animation flows.

### [New Status Window](https://gist.github.com/ShadowOne333/ad907d18c16e2b29cbb7ab674e590203) by D-Man
* **NOTE:** If you want to use this with the ["Extended Window Table"](https://gist.github.com/charasyn/26027b350fd9dd84c0420f7de469c616) by cooprocks123e, use this version instead: [New Status Window compatible with Extended Window Table](https://gist.github.com/ShadowOne333/f2026fc1e8525d8b9ca1da212edc5f6a)
* [Original/Old script](https://forum.starmen.net/forum/Community/PKHack/CCScript-Commands-and-Techniques/2040050) made by The Kirby
* Adds the rest of the Status (Speed, Guts, Luck) to the Equip menu.
* Shows changes to all Status when equipping a new item.
* Adds a new window showing the Resistances and which ones are modified when equipping a new item.

_Note - The following changes are required in order for this script to work properly:_
1. Windows 7, 45 and 52 require the following changes inside `window_configuration_table.yml`:

| 7:  | 45: | 52: |
| --- | --- | --- |
| Height: 12 | Height: 12 | Height: 14 |
| Width: 13 | Width: 14 | Width: 16 |
| X Offset: 18 | X Offset: 1 | X Offset: 15 |
| Y Offset: 1 | Y Offset: 13 | Y Offset: 13 |

2. In Fonts/0_widths.yml, change entry #111 to the following:  `111: 7`

3. Download the following image, rename it to `0.png` and place it inside the "Fonts" folder.

![0.png](https://ssl-forum-files.fobby.net/forum_attachments/0047/1768/0.png)

### [New Controls](https://github.com/ShadowOne333/MaternalBound-Redux/blob/a4d4df72c99a1b5ea098295ee516a7c1b449ee5a/Project/ccscript/asm_controls.ccs) by Herringway, ShadowOne333, and cooprocks123e.
* [Original/Old hack](https://www.romhacking.net/hacks/1111/) made by Herringway, rewritten for CoilSnake by ShadowOne333
* Script reworked by cooprocks123e for CoilSnake's new Expanded NPC Config Table.
* A Button can now check objects and talk to people. The L Button can also be used for this.
* Attempting to interact with the uninteractable (nothing in front) no longer produces a “No problem here.” message.
* "Check" and "Talk to" have been removed from the menu to clean it up, since now the A Button does both functions.
* Start Button will now open up the Town Map, while pressing Start, A or B will close it down.
* X Button now opens the inventory menu.

_Note - The following changes are required in order for this script to work properly:_
1. Modify Windows #0 height from 8 to 6.

2. Modify the "Out of Battle" texts inside _text_misc.yml_ to match the following:

`  Out of Battle Menu:`

`  Check: Check`

`  Equip: Status`

`  Goods: Equip`

`  PSI: PSI`

`  Status: Status`

`  Talk to: Goods`

3. Additionally, every reference to the 'X' or 'Y' buttons found within the game's script **should** be changed accordingly.

### [Name-Printing Commands](https://gist.github.com/PhoenixBound/30b90b46d155076aebb47773932dc4ca) by PhoenixBound
* A collection of commands to deal with the names of playable character names and other strings character-by-character.
* Effects include printing names slowly, making them randomly "corrupt" like in the final boss fight with the player name, and finding how long they are.

### [Enable/Disable all NPCs](https://gist.github.com/charasyn/07cefcbea5827995a8b21828553095f3) by cooprocks123e
* This is actually in the vanilla game but is not easily usable. This corrects that!
* Requires asm65816, CCExpand and cc_asmcall. [Quick link to dependencies](https://github.com/charasyn/CCExpand/tree/main/quick-start).

### [Bowspr: Use map sprites in battle](https://github.com/charasyn/bowspr/blob/main/Bowspr.ccs) by cooprocks123e
* This script allows you to show any arbitrary spritegroups during battle.
* In order to use this, you will need to be comfortable with writing new movement scripts (to control the generated sprites).
* Requires asm65816, cc_asmcall, and movscr_codes (see example folder in repo).
* This is outdated and needs to be edited to use the latest movement script stuff.

### [Palette tint fix](https://gist.github.com/tolmar/f748339da8482ba35a11c35352293e39) by JTolmar
* Changes the sprite palette tint system so that sprite colors don't depend on map palette 1 (Twoson)
* You probably want this if you're using a normal Earthbound art style and have edited the maps.
* The explanation is a lot longer than just dropping the file in:
  * Earthbound automatically tints all sprite palettes based on how different the map palette is from map 1, Twoson.
  * This makes the sprites darker in caves, have a gold tint in Dalaam palace, etc
  * If you've edited map 1 to be a cave though, then everywhere else will be lighter than it, and your sprites will be tinted brighter outside of caves.
  * That's probably not what you want, so this change makes it based on the original Twoson rather than whatever you have in map 1.

### [Y Mash](https://gist.github.com/tolmar/1c8fcc0dbe5181eaa85ea9baa0bcccec) by JTolmar
* Holding the Y button automatically mashes through text.

### [Teleport anywhere](https://gist.github.com/tolmar/49c802ed3eb0f68ce8a41f65f6a74f63) by JTolmar
* Turns off all the checks that disable teleporting indoors, during a delivery, etc.

### [Optimize text rendering](https://gist.github.com/tolmar/70e8628f9c25ae49716614393e74e8c1) by Catador, cooprocks123e, and JTolmar
* Removes a boatload of lag during menus
* Very cool
* A tour de force of assembly prowess

### [Item modes](https://gist.github.com/PhoenixBound/f6d19ab63f7bbed28960be5cc2d57c03) by PhoenixBound
* With this, present boxes can give you more than just items and money.
* Party members, funky music, status effects, dumb jokes, even the secret of a diorama world! If you can script it, it can appear in the box!
* **Breaks the game's existing money presents** -- see the beginning of the file for instructions on how to fix this

### [Better text speeds](https://gist.github.com/charasyn/3801d7cd6a10ab43b78c85b1e0a60b00) by cooprocks123e
* This patch allows you to configure text speeds in units of 1/256 characters per frame. Also allows for conveniently changing the HP/PP roll-down speed and the delay when `wait` is used in battles.
* This can be used to allow for a faster text speed, without using instant text.

### [Full Heal Level Up](https://gist.github.com/EpicSignal/08d9bcdfd762ab3cc88a5a5c93460872) by EpicSignal
* This script fully restores a party member whenever they level up. (Both HP and PP)
* Built off of JTolmar's original Per level message [script](https://github.com/pk-hack/CoilSnake/wiki/CCScript-Library#per-level-message-by-jtolmar).
* Requires asm65816.ccs and jsl_rts.cc.

### [Item Determiners](https://gist.github.com/Supremekirb/458f454f046d17666b3fd4e5aed46ab0) by SupremeKirb
* Adds support for items to have words such as "an", "the", and "some", instead of just "a".
* This is done via a table matching the order of the item configuration table.
* Also conveniently patches the present-opening text to use the new control codes, as that's where you'll see it the most.
* Requires CCExpand. See file for instructions.

### [Improved Condiment Search](https://gist.github.com/Supremekirb/27cdceeb056692ebd3292593bc6716a9) by SupremeKirb
* Condiments are kind of useless in vanilla EB because it just grabs the first condiment in your inventory, even if it's a bad match.
* Adds a new algorithm for searching for condiments: Good condiments first, then delisauce, then bad condiments.
* Also hardcodes delisauce to be always considered good, freeing up a second good match slot in the condiment table!

### [Illegal Names](https://gist.github.com/Supremekirb/f15d4d96fa793c712726b29f44b0f5c7) by SupremeKirb
* Adds the feature of making it illegal to input certain names for player characters.
* A customisable message will be displayed when an illegal name is chosen.

### [Battle Scripts](https://gist.github.com/PhoenixBound/8eb6236df4612d9245a55a9f62b81c88) by The_Kirby (reupload)
* Adds programmable battle action selection logic to the game, which can be customized as granularly as per-enemy.
* Give enemies smarter AI and more than 4 actions, based not only on RNG, but also on the enemy's current HP, status effects it has, and even event flags.
* Of course, the old way of doing action turn order using the "enemy extender" action is still available, if you don't want to write an AI for every single enemy in your hack right away.

## Experimental
Scripts that might even function properly.
### [MSU-1 patch script](https://gist.github.com/ShadowOne333/3010dd7433332f2d1cbda673bfcc20d9) by ShadowOne333
* Transcription of the MSU-1 patch into CCScript for use in CoilSnake project files
* [Original patch](https://www.zeldix.net/t1695-earthbound-msu) created by Conn on zeldix.net
* Some files are required to be in the same directory as the game for it to work. You can get them [here](http://bszelda.zeldalegends.net/stuff/Con/eb_msu_patch.zip).

### [Max hp modifier](https://gist.github.com/Romualdo666/7d714f39ab2603f708c35a2ebce2e096) by Romualdo666
* Finally an easy way to modify main character's max hp!
* You can modify them to your liking. (Note that if you put a very huge number, there might be some crashes)

### [Autosave feature](https://gist.github.com/Supremekirb/e6c719f0301062b746521d56b86da339) by SupremeKirb
* A simple script which saves the game every time you go through a door.
* Includes the ability to disable it by setting a flag.
* Automatically disables itself when you are in a dungeon.
* Will still run the original refresh script (which only serves to spawn the Buzz Buzz sprite if he is with you.)

### [Redistribute Map Tilesets](https://gist.github.com/esorth/7443d116d1c56b4acc2977329337eedf) by esorth
* Redistributes tileset character (minitile) graphics data between foreground and background to effectively allow cramming more usable graphics into a tileset.
* Configurable on a per-tileset basis.
* Not currently compatible with EbProjEdit, so generally only useful to modders willing to hand edit map data.

### [Platformer script](https://gist.github.com/Supremekirb/3430bf3b9548d685558c9d86f560b3ae) by SupremeKirb (based off JTolmar's work)
* The scripts that made EarthGround! Rewrite of the player movement, collision, and animation code to create a 2D platformer out of the game.
* There are two files: one with the actual logic and another which handles the animation side of things.
* This conflicts with Warp Styles DX! If you are using that script, download this [compatible version](https://gist.github.com/Supremekirb/ab5ea12a78997458e4c2f48c4d5bada5) and follow the instructions in platformer.ccs to comment out the conflicting parts.

### [Four frame animations](https://gist.github.com/Vittorioux/6938bac8c2f75865e60308f8369737eb) by Vittorio
* This script allows you to have 4 frame animations for party members, creating an extra sprite table that is checked half of the time instead of the default one. All of your sprites should share the same size or palette to avoid glitches.
* You can find a version that is compatible with running sprites [here](https://gist.github.com/Vittorioux/8166376f7cc05d45acef7e768ce8a209); to use it you need to make the run button patch toggle an event flag depending on whether you're running or not.
* To change the vanilla animation speeds use [this other simple script](https://gist.github.com/Vittorioux/f7776ef361ed73678f5a9bcfe7d346e5).

## Debugging and bug fixes
Debug your own issues and debug vanilla bugs too!
### Y Button Spawn Control Patch by Chaz
* This tiny patch puts control of all enemy spawn plates on your Y Button. When the Y Button is not held, all spawn plates are treated as 0%. If the Y Button _is_ held, all plates are treated as 100%. 
* Include this single line in any CCS file: `ROM[0xc0282E] = "[AD 65 00 29 00 40 D0 03]"`

### [Debug Menu Enabler](https://gist.github.com/ShadowOne333/51d0a1a1e6c61d594fce4fd876fba389) by Catador
* Allows the player to enable the Debug Menu in-game with a simple button combo (L+R)

### ["Attacker's guts" bugfix](https://gist.github.com/tolmar/2ef52b967123ad607724ada307fe3545) by jtolmar
* Fixes a bug in the game where the chances of a guts save are based on the attacker's guts rather than the defender's.
### [Lumine Hall simplifier](https://gist.github.com/tolmar/a7cc4cf5a6d48e67516266a5e5238c2b) by jtolmar
* Removes the hard-coded length and Ness's name from the Lumine Hall text scroll. With this patch, you can use text_misc.yml to edit the text normally (but it doesn't support ccscript)

### [Condiment use during battle bugfix](https://gist.github.com/ichee/65e7ac735143887c0b159e360aa9476e) by ichee
* Fixes the condiment glitch (aka the rock candy glitch) when food is used during battle, but only the condiment is used instead of both when a condiment is located above the food item in the inventory sorting order.
* Requires asm65816.ccs
* AI assisted in the creation of this patch. I tested every unique use case I could think of. 

### [Stunlock nerf](https://gist.github.com/tolmar/a96f14a0419af9825a9e738fccc35d34) by jtolmar
* Makes it so bosses have a 50% chance of escaping the "solidified" status and still acting on their turn.

### [Fix OSS Gameover bug](https://gist.github.com/tolmar/76aaf0541295a3656f082a3a9b43711f) by Catador
* Fixes bug where the game goes to a black screen if you game over in a scripted fight while the OSS flag is on
* (Best known version of the bug is the Shattered Man glitch in the ending, but you can also do it a few other places.)

### [Fix teleport hardlock](https://gist.github.com/tolmar/3d9c8918f86c23df773e27d483b6503f) by Catador
* Fixes bug where the game hardlocks if you teleport through an area with too many sprites in it
* (Most common in vanilla by teleporting out of Burglin Park)

### [Fix graphical corruption when only 1x 2BPP battle BG is used](https://gist.github.com/charasyn/d778caa0df3b90f96558b32f5394ab99) by cooprocks123e
* Fixes bug where there can be graphical corruption when displaying a battle with only a single 2BPP background.
* This will eventually be integrated into CoilSnake.

### [CCScript Debug Symbol Generator](https://gist.github.com/Supremekirb/5d04ed76455eec7976557f78320572aa) by SupremeKirb
* For Mesen users, generates debug symbols from summary.txt which can be used in the debugger.
* Run after building your hack, providing the path to summary.txt and the output file location.
* Mesen will automatically load the symbols if the filename (excluding extension) is the same as the ROM, or you can do it manually.

### [Fix the Check Area Glitch](https://gist.github.com/PhoenixBound/4f023e4a845452f0ccf74a64da34b1c7) by PhoenixBound
* Fixes a bug where trying to check out of bounds leads the game to search for "map objects" or "triggers" at impossible positions, and sometimes find some and go crazy displaying their text
* This glitch is also known as the "Threed tent glitch," since that corner of the tent in Threed is one of the easiest locations to trigger the glitch in for a casual player.
* If you're reading this, tell PhoenixBound to work on his writeup for this bug.

### [Make the Brain Stone Useful](https://gist.github.com/PhoenixBound/475aee86c44bc4a4f673325a0f1d26f2) by PhoenixBound
* The Brain Stone does nothing in the vanilla game, despite its "Help!" description claiming that it prevents its holder from being "unable to concentrate." This script splices a check for the Brain Stone item into the code for inflicting that status effect.
* If you're making your own battle action that inflicts that status, with its own custom code, then this script might not be helpful to you.

### ["Other" Category PSI Fix](https://gist.github.com/Supremekirb/535743462c313f15cc31677ba1c9b85e) by SupremeKirb
* PSI in the "Other" category is normally hardcoded to trigger PSI Teleport's effects when selected.
* This script allows PSI to exist in the "Other" category without this happening.

### [Diagonal Running Fix](https://gist.github.com/Supremekirb/d3db27d0ef45cc47f92d88a15aa19d3b) by SupremeKirb
* If you use the run button (or a skip sandwich) while moving diagonally, you'll notice that the party's spacing does not always update.
* This implements a new algorithm for calculating when to update spacing while moving diagonally that addresses the issue.

### [Fix Sneaking Up on Enemies Without Ness](https://gist.github.com/PhoenixBound/b644ca34137a00f20e35abdfcd88a210) by PhoenixBound
* When you play as Jeff in Winters, sneaking up on enemies and getting a green or red swirl (representing player and enemy advantage at the beginning of the battle, respectively) is broken when you're the one to walk into the enemy, rather than the enemy walking into you.
* This script fixes it to use the position of someone in the party every time, instead of always using Ness's position.

### [Enemy crying check](https://gist.github.com/DMXrated01/aa6d7295bcfe9f531913cf9ee9720ec6) by The Kirby (hosted here by Economy)
* Makes sure to actually reduce a crying enemy's accuracy whenever it attacks.

### [Decompression speed improvement](https://github.com/d0sboots/ebsrc/blob/decomp_speed/decomp_speed.ccs) by D0SBoots
* Speeds up the decompression routine (used in lots of places, noticeable in battle animations) by 2-3x

---

Before the CCScript library, there was [this thread](https://forum.starmen.net/forum/Community/PKHack/CCScript-Commands-and-Techniques/first) on the forums! You can find some useful stuff here as well.