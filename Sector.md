A sector is an 8x4 tile area (256x128 pixels) that defines various attributes of a map, such as its music, tileset, palette, and more.  
When entering a sector via a warp (e.g., doors) or when refreshing the screen (e.g., by using the Sound Stone), any sectors that do not match the current sector’s tileset information will be hidden. These mismatched sectors will display filled with tile 0, with no NPCs visible. Be careful with the design of tile 0, as it should be perfectly tileable. If you can't guarantee that tile 0 will work as background everywhere in the area (eg. in Winters in the vanilla game), then add a buffer space that the player can't access, and use [[View Game]] to make sure the boundaries are hidden.

## Properties of sectors
### Palette data
The three fields here define the tileset, palette group, and palette of the sector. If you need this to change at various points in the game, that's a job you can do in the Palette Editor, as the data for this is stored in the palettes themselves.

### Item
If an item's type is 58, then it can only be used in sectors where this field matches that item's ID. This is used for the Piggy nose, for example. For more info on item types, see [[Items]].

### Music
This isn't a song ID, it's an ID of the map music configuration entry to use. You can hit "Edit" next to this field to see what it's all about. Read more about it on the [[Map Music]] page.

### Properties
Defines some other behaviours of the sector.
* None: Used for outdoor areas. Bicycle can be ridden when Giygas is defeated (flag 73 set), even if the sector item config doesn't say so. Magic butterfly spawn attempts have a 2% chance
* Indoors: Used for indoor areas. Magic butterfly spawn attempts have a 0% chance
* Exit mouse usable: Used for dungeons. Exit mice can be used, obviously. Magic butterfly spawn attempts have a 1% chance
* Lost underworld sprites: Used for the Lost Underworld. Party uses tiny sprites and you walk slower. All deliveries (Escargo Express, Mach Pizza, etc.) will be cancelled. Magic butterfly spawn attempts have a 0% chance
* Magicant sprites: Used for Magicant. Ness uses his Magicant sprite, and sound effect 21 plays as you walk around. Magic butterfly spawn attempts have a 5% chance
* Robot sprites: Used for the Cave of the Past. Party uses robot sprites, and sound effect 15 plays as you walk around. Magic butterfly spawn attempts have a 1% chance
* Butterflies: Shouldn't use. Internally used when the player is on the bicycle. Might be deprecated eventually
* Indoors and butterflies: Shouldn't use. Bad value. Might be deprecated eventually

### PSI Teleport
Pretty simple - just if you can or can't use PSI teleport in this sector. Usually disabled in caves and buildings.

### Town Map Data
Eventually there will be a tool to automate all this.
#### Properties of
This defines what set of icon placements that the town map shown here will use. This is an index of an entry in TownMaps/icon_positions.yml.
#### Image
This is the image to use for the town map. The images are named and not numbered for some reason, but that's a CoilSnake thing.
#### Arrow
If anything other than None, it displays an arrow instead of the usual Ness head. This is used for when you can explore an area that goes off the edge of the map. The icon won't be positioned automatically; you still need to specify this.
#### Icon position
The location of the Ness or arrow icon on the map. I \*think\* it's pixel coordinates.

### Sector User Data
See [[Sector User Data]]

***

> [!TIP]
> * Unlike tile mode, you use *left* click to select a sector. All the usual shortcuts - Ctrl and double click - still apply the same, just with this mouse button instead. This behaviour can be changed in the settings.
> * When you right click, it opens a context menu. This lets you copy various attributes of the sector:
>   * Copy entirety - Copies tileset/palette data, tiles, and properties
>   * Copy data - Copies tileset/palette data and properties
>   * Copy palettes - Copies tileset/palette only
> * When you paste, it will paste starting from the top-leftmost sector in the group you selected.

***

![sector](https://github.com/user-attachments/assets/8f0cbd79-179c-48cb-b40a-ea7e54a0acfe)
