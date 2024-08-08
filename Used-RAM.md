More advanced scripts may need to make use of RAM. Luckily, there is some free space available that isn't used by the game. You can find the layout of RAM [here](https://github.com/Herringway/ebsrc/blob/6bbfbfe9998ac1e406cca53e8fc22557570d65c9/src/bankconfig/US/ram.asm) and in CCS format [here](https://gist.github.com/Supremekirb/33089ef23ef1e3677d80f38479e4cb2e).

If you are making a script that utilises RAM space, here are locations that are already in use by other scripts. If you make a distributable script, add your locations here for future programmers, and make sure to update "Next free space".

* `0x31C2` through `0x31C9` - BowSpr
* `0x31CA` through `0x3241` - Movscr

***

* Next free space in this block: `0x3242`
* Last byte of free space: `0x3329`

***

* Unused RAM documentation available [here](https://gist.github.com/Supremekirb/33089ef23ef1e3677d80f38479e4cb2e)