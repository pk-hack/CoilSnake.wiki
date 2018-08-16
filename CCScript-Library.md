# Welcome to the CCScript Library

Put links to the best CCScript creations here.

Please upload them to [Gist](https://gist.github.com) using your GitHub account, and then edit this page and add the link.

# The Library

* [EB++ Disassembly v1.1](https://gist.github.com/D-Programming-Man/a5f0ceea5a8ff52905a436ff048f9d93) by various authors
    * A version of EB++ that compliments the ebpp.ccs file. 
    * Adds more event flags to the game (up to 0x668)
    * Should be compatible with actual SNES hardware!
* [Branching Dialogue System](https://gist.github.com/mrtenda/8f2a01792defac742040db516eeed664) by mrtenda
    * An implementation of branching dialogue via EB++
    * [general.ccs](https://gist.github.com/mrtenda/8f2a01792defac742040db516eeed664#file-general-ccs) of this contains a bunch of other miscellaneous useful commands too
* [Extended Battle Action Table](https://gist.github.com/D-Programming-Man/57f4ba1d3f8a8ff84d2bd19871afe869) by D-Man
    * The game normally has 317 battle actions, but this script lets you add even more (in addition to editing the existing ones).
    * Please note: This script overwrites the battle_action_table.yml file in your project folder.
    * Special thanks to **the_kirby** for finding all of this table's ASM addresses.
* [Extended PSI Ability Table](https://gist.github.com/D-Programming-Man/0cefeecebe037ed1d440c73bad1c4df2) by D-Man
    * The game normally has 52 PSI Abilities, but this script lets you add even more (in addition to editing the existing ones).
    * Please note: This script overwrites the psi_ability_table.yml file in your project folder.
    * Special thanks to **the_kirby** for finding all of this table's ASM addresses.
* [Extended Playable Char GFX Table](https://gist.github.com/D-Programming-Man/9d0561fb438d8279e8e3bec1b1a6ecae) by D-Man
    * The game normally only supports 17 sprites for playable characters, but this extends that table to allow for more!
      This script was created to implement having alternate sprites that give all four party members new costumes, enabled and disabled via event flags. 