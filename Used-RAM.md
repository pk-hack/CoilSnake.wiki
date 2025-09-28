More advanced scripts may need to make use of RAM. Luckily, there is some free space available that isn't used by the game. You can find the layout of RAM [here](https://github.com/Herringway/ebsrc/blob/6bbfbfe9998ac1e406cca53e8fc22557570d65c9/src/bankconfig/US/ram.asm) and in CCS format [here](https://gist.github.com/Supremekirb/33089ef23ef1e3677d80f38479e4cb2e).

If you are making a script that utilises RAM space, here are locations that are already in use by other scripts. If you make a distributable script, add your locations here for future programmers, and make sure to update "Next free space".


* `0x31C2` through `0x31CF` - [BowSpr](https://github.com/charasyn/bowspr/blob/main/Bowspr.ccs)
* `0x31D0` through `0x3247` - [movscr_codes](https://github.com/charasyn/bowspr/blob/main/movscr_codes.ccs), a fork of the [original](https://gist.github.com/CataLatas/76700c2781bcfade26953ef4cc827862#file-movscr_codes-ccs)
* `0x0720` through `0x07FF` and `0x3248` through `0x3298` - [batscr_codes](https://github.com/D-Programming-Man/AnimateEnemy/blob/main/batscr_codes.ccs)

***

* Next free space in this block: `0x3299`
* Last byte of free space: `0x3329`

***

* Unused RAM documentation available [here](https://gist.github.com/Supremekirb/33089ef23ef1e3677d80f38479e4cb2e)