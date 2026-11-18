Enemies are spawned via enemy tiles that, when they come on-screen, the game has a chance to spawn an [[enemy group | Tutorial: Enemies#enemy-groups]] on. In this mode you can both place enemy tiles on the map and edit what groups can spawn on that tile and under what conditions. The basic controls are similar to [[Tile]] mode: select the enemy tile you want to place from the sidebar, then left click on the map to paint it. You can also Ctrl+click to pick an enemy tile. To clear a tile, scroll back up to the top, select the eraser icon, and then paint with that.

EBME only lets you edit the enemy tile data, not the enemy groups or enemies themselves, so please make sure this is configured before using Enemy mode. If you edit this data while EBME is open, you will need to save and reload in EBME to see it update.

## Properties of enemy tiles (aka map enemy groups)

### Flag

When the flag is set, enemy groups to spawn will pick from Subgroup 2. Otherwise, Subgroup 1 is used. This can be used to disable enemy spawns after a specific event (eg. the Sharks) or to toggle between two sets of enemies that can spawn in the same area (eg. Onett being invaded). The flag logic can be inverted too.

### Colour

This is just for use within the map editor and it determines what the background colour of the tile is. EBME will pick default colours from a healthy variety of shades, but you can set your own here.

### Subgroup data

As mentioned above, enemy tiles can toggle between two sets of spawn data, known as subgroups.

#### Spawn rate

The chance that a spawn attempt will succeed. Note that due to a bug, even a 100% spawn rate will not actually guarantee enemy spawns, as if players approach from specific directions the spawn attempt may be skipped. More on that later.

#### Group and weight table

After a successful spawn attempt, the game will choose one of up to seven enemy groups to spawn, specified in this table. The weight is how likely each enemy group is to be chosen. The total weight of every row in this table must be 8, and EBME will warn you if it isn't. You don't need to use all 7 rows; just leave unused ones zeroed.

## Reading enemy tiles on the map

![Enemy tile screenshot](https://github.com/user-attachments/assets/c8ad667a-cd74-4353-9465-35dd4225e527)

- Top left: Tile ID
- Top right: Flag
- Bottom left: Subgroup 1 spawn rate
- Bottom right: Subgroup 2 spawn rate

Enemies on the left side are from Subgroup 1 and enemies on the right are Subgroup 2. If the enemy's overworld sprite doesn't really show what it is (like those octahedron enemy sprites), then you can switch to battle sprites in the View menu or by pressing <kbd>Ctrl+E</kbd>.

## Spawn lines

![Spawn lines screenshot](https://github.com/user-attachments/assets/987667ea-3a1b-4869-a245-5c3ed3a9124c)

In the View menu you can enable "Show enemy spawn lines in Enemy mode", which will reveal the lines that, when the player crosses them heading towards the enemy tile, the game will attempt to spawn that tile. Ideally this would form a square, but a number of bugs causes it not to be! This is useful for checking if players may accidentally avoid your enemies. You can right-click to set a preview down (coloured blue) and remove it with the same. You can also change which of the four lines are shown in the View menu.

Note that this is just an approximation based on our best understanding of this issue. It might not be totally accurate.

## Unused enemy tiles

Some entries are defined but are either unused or permanently inactive.  

### Completely unused
- **9:** Unused Winters invasion plate
- **31:** Unused Insane Cultist plate
- **38:** Unused New Age Retro Hippie plate
- **52, 149, 195, 196:** Empty and unused

### Present but inactive
> [!WARNING]
> Remove the original plates before reusing these. The Find tool (<kbd>Ctrl+F</kbd>) will help.
- **131:** Two plates under Dept. Store Spook
- **151:** Multiple plates near the bathroom on the first floor of Dungeon Man
- **158:** Several plates on the third floor of Dungeon Man
- **159:** Plates on the top floor of Dungeon Man near exit holes
- **194:** Two plates in a Fourside tunnel

### Other:
- **97:** A Giant Step plate in an invalid location off Titanic Ant’s room

![Enemy mode](https://github.com/user-attachments/assets/d0b9131e-707f-4df5-a321-c767eb309551)

