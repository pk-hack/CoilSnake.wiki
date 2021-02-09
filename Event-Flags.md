Flags are a collection of on-off switches the game stores to your save file to mark plot progress, presents opened, and things of that nature. You can set or unset them, and the game will remember the last of these you did. They all start out unset.

Most flags don't have any inherent meaning in the game's engine (see below for exceptions), they just mean however the script uses them. A collection of how the original game uses flags is [listed on Data Crystal](https://datacrystal.romhacking.net/wiki/EarthBound:Flags). These are in little-endian format, so when it says "2B 01 = Eraser Statue in Stonehenge Base," that's flag 0x012B = 299 (you can convert hex to decimal by searching "0x12B to decimal" in most search engines).

Several of the yml files that Coil Snake produces use flag controls:
* enemy_groups.yml has "Fear Event Flag" which controls when enemies run away from you
* map_changes.yml has an Event Flag that controls when the map change happens. You can add 0x8000 to instead have the change apply when the flag is unset.
* map_doors.yml has an Event Flag that controls when the door is impassible. If the specified flag is set, you can't use the door. You can add 0x8000 to instead make the door impassible when unset. Unfortunately, Coil Snake dumps these flags in decimal, so they instead have added 32768, which is a lot harder to read.
* map_enemy_groups.yml uses an Event Flag to control which sub-group is used
* map_music.yml uses Event Flags to determine which music is played. The music associated with the first flag that's unset is used. You can add 0x8000 to make it whether the music is set, instead.
* map_palette_settings.yml uses Event Flags to determine which palette a map has. If an event flag is unset, it'll instead use the Event Palette (an entire extra palette entry). You can add 0x8000 to make it when the event flag is set, instead.
* npc_config_table.yml has an Event Flag for when the NPC is visible. The "Show Sprite" setting determines how this flag is read.
* photographer_cfg_table.yml has an Event Flag that is set by the photographer once the photo is taken. This makes the photo visible in the final slideshow, but does not control when the photographer itself appears
* psi_teleport_dest_table.yml has an Event Flag that controls whether that teleport destination is available
* telephone_contacts_table.yml has an Event Flag that controls whether that contact appears when you use a phone. (Ness's phone unsets some of these flags, and his door sets them back.)

TODO: Talk about making a flags.ccs file to reduce confusion

TODO: Example usage in dialog


These flags have inherent meanings:

* flag 1 (0x1) through flag 10 (0xA) are temp flags, which are reset whenever you enter a door.
* flag 11 (0xB) is "peaceful mode" and prevents enemies from appearing
* flag 74 (0x4A) is set when you beat Ness's Nightmare, and in addition to its plot affects, also doubles Ness's PP
* flag 475 (0x1DB) sends you to the title screen after death, when you don't want to continue the game
* flag 749 (0x2ED) puts Ness in his pajamas (except in Magicant and the past)
* flag 754 (0x2F2) prevents you from teleporting
* flag 775 (0x307) prevents Dad from calling you

While exactly not hard coded into the engine, some flags are referenced in unusual places:

* flag 18 (0x12) is "Buzz Buzz in party" is referenced in the global "door refresh" script. (You can change this with the [on_refresh](https://starmen.net/pkhack/ccscript/Reference.html#c_on_refresh) command in ccscript.
* Many movement scripts check and set flags, which can be surprising since movement scripts are rather opaque. For example, Lier X. Aggerate in his basement has a bunch of movement scripts that set flags 0x20, 0x21, 0x132, and 0x133 as he runs around.
* flag 73 is "beat Giygas" and referenced just about everywhere (changes music and lots of NPC scripts)
* flag 146, "Runaway Five free from Topolla" is also referenced in the Clumsy Robot's death action





