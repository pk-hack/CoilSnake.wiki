In order to be able to expand the maximum number of PSI animations that you can use in the game, you need several things:

* [Expanded PSI Animations.ccs](https://gist.github.com/D-Programming-Man/0cefeecebe037ed1d440c73bad1c4df2) hack by D-man
* [PSI Animation Editor](https://github.com/jeffman/EbPsiAnimationEditor/releases) by Jeffman
* [Editing PSI Animations](https://github.com/jeffman/EbPsiAnimationEditor/blob/master/additional-animations.md) tutorial by Jeffman

Additionally, there's a more in depth modification of the [Expanded PSI Animations hack by ShadowOne333](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/Project/ccscript/expansion/Extended_PSI_Animations.ccs), but that one requires the user to update the pointers and data manually based on Hex data, so it is not recommended for use, only for analysis and a plausible CCS-only implementation down the road.

It is possible to update or change the addresses mentioned in Jeffman's tutorial, but bare in mind that doing so would also mean changing those addresses within the PSI Animation Editor and the CCS file as well.

Finally, when you are about to compile the project with the modifications explained in Jeffman's tutorial, remember to change the CCScript address by going into Settings -> Configure CCScript -> Input CCScript Offset and changing it from F10000 to F31000. Otherwise, Coilsnake will complain about that specific range already being used for compilation in some cases. If you change the addresses for the PSI Animations from Jeffman's tutorial, make sure to also update this CCScript address setting accordingly.

### New PSI Animations:

Here you can find some new animations that the community has made so far.
Each animation is made up of two files, one being its .anim file to be used in the PSI Animation Editor, and the 2nd being the Tileset needed for the animation.
In the case of animations that use vanilla tilesets, simply specifying which tileset it is should work for importing the .anim file into the PSI Animation Editor.

* Bazooka / Bomb animation:
    * [Anim file](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/Bazooka.anim)
    * Uses vanilla Tileset 3

* Heavy Bazooka / Super Bomb animation:
    * [Anim file](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/HeavyBazooka.anim)
    * Uses vanilla Tileset 3

* Lifeup animation based on Mother 3:
    * [Anim file](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/Lifeup.anim)
    * [Tileset](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/LifeupHealingTileset.smc)

* Healing animation based on Mother 3:
    * [Anim file](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/Healing.anim)
    * [Tileset](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/LifeupHealingTileset.smc)

* Offense Up animation based on Mother 3:
    * [Anim file](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/Offense.anim)
    * [Tileset](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/OffenseDefenseTileset.smc)

* Defense Up / Defense Shower animation based on Mother 3:
    * [Anim file](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/Defense.anim)
    * [Tileset](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/OffenseDefenseTileset.smc)

* Quick Up animation based on Mother 3:
    * [Anim file](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/Quick.anim)
    * [Tileset](https://github.com/ShadowOne333/MaternalBound-Redux/blob/main/M3Anims/OffenseDefenseTileset.smc)