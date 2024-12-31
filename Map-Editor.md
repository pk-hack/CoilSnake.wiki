![](https://media.discordapp.net/attachments/1124548029974839368/1323346289257091112/image.png?ex=67742dc5&is=6772dc45&hm=678c6094707149b5fd0e10e6c3d1f34a1d39e942ee82dd72f21b1f83d2505156&=&format=webp&quality=lossless&width=925&height=676)

This is the tab you will likely be using the most. This is how you actually change your loaded project's map data! Want to change where an NPC is? Or make a custom map? All here in this tab. 

# Modes
* Tile
* Sector
* NPC
* Trigger
* Enemy
* Hotspot
* Warp & TP
* Collision
* View All
* Game View

## Trigger (Doors)
Triggers, aka Doors, are special 8x8 plates that kind of work like NPCs, but are more collision based and have multiple types.
- Door
> These are what warp the player to specific pixel-based coordinates.
- Escalator
> These work by having two escalator triggers somewhere on the map and assigning where their target positions should be (to each other.) Then assign the directions each one should have the player face.
- Ladder
> If your map has a ladder, stack these plates vertically on the left side of the ladder.
- Object
> If you want to have signs, use this and attach your desired text pointer.
- Person
> This is very situational, but if you have a person in your map's tileset data and want them to have dialogue, you attach one of these to it and give it a text pointer. It's functionality is making the text pointer call if you use "Talk to".
- Rope
> Works exactly like ladder, but for rope climbing animations.
- Stairway
> Works exactly like escalator.
- Switch
> Will set a flag when walked on and can have text pointers. 

These settings under "Tile Data" apply within the yellow highlighted area. It's called the Sector Highlighter. Right click a sector to highlight it when applying changes with these settings:

## Enemy
## Hotspot
## Warp & TP
## Collision
## View All
## Game View