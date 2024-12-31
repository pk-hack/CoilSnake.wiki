![](https://media.discordapp.net/attachments/1124548029974839368/1323629609895596092/image.png?ex=677535a2&is=6773e422&hm=a425de0e88fb44b50cf40d47213ec4bcc350df467dbabd4bae2a96f8c7a86705&=&format=webp&quality=lossless)  

In EarthBound/MOTHER 2, each 32x32 map tile allows for individual configuration of collision properties for its constituent 8x8 tiles. These collision properties, also referred to as "surface flags" in certain contexts, are represented as *bit flags*. This means that the individual bits within a single collision entry in binary correspond to specific functions. Below is an explanation of each bit and its associated functionality. (Numbers are shown in hexadecimal format, as used in EB Project Editor, followed by their binary equivalents.)  

```
  0x80 (10000000) = Solid collision (impassable tile)  
  0x40 (01000000) = Unused, functions the same as solid collision  
  0x20 (00100000) = Unused, no observable effect  
  0x10 (00010000) = Allows placement of a "map object" (e.g., door, ladder, stairs)  
  0x08 (00001000) = Water tile (alters sprite appearance and movement)  
  0x04 (00000100) = Causes sunstroke when walked on  
  0x02 (00000010) = Hides the upper half of sprites behind the tile's foreground  
  0x01 (00000001) = Hides the lower half of sprites behind the tile's foreground  
```  

By combining these bits using a programmer’s calculator in hexadecimal mode, you can create a single 8x8 collision tile that incorporates multiple effects simultaneously. Below are a few examples of how these combinations work:  

1. **Blocking access around a door:**  
   Combine `0x10` (map object placement) with `0x80` (solid collision):  
   `0x10 + 0x80 = 0x90`.  
   This creates a collision tile for a door that cannot be walked over or around.  

2. **A hidden door in the trees:**  
   Combine `0x01` (hide lower sprite halves), `0x02` (hide upper sprite halves), and `0x10` (map object placement):  
   `0x01 + 0x02 + 0x10 = 0x13`.  
   This setup creates a concealed door, obscuring the player as they move through the tile.  

3. **An "anti-tree" effect causing sunstroke in its shade:**  
   For a short tree that partially hides the player, combine `0x01` (hide lower sprite halves) with `0x04` (sunstroke effect):  
   `0x01 + 0x04 = 0x05`.  
   Walking on this tile hides the lower half of the player sprite and induces sunstroke.  

### Notable Combinations and Unique Interactions:  

- Combining `0x80` (solid collision) with `0x02` (hide upper sprite halves) creates a "countertop" effect, allowing interaction with NPCs on the other side. If this behavior is not desired, use `0x40` instead of `0x80`.  
- Combining `0x08` (water) with `0x04` (sunstroke) results in `0x0C`, which creates "deep water" that causes HP loss rather than sunstroke.  

### Common Collision Presets:  

```
  00 = Walkable tile  
  01 = Tile with an object obscuring the lower part of sprites (e.g., fence, mailbox)  
  03 = Tile that fully obscures sprites  
  04 = Desert terrain (causes sunstroke)  
  08 = Shallow water (alters sprite appearance to waist-deep)  
  09 = Shallow water with partial sprite occlusion  
  0B = Shallow water with full sprite occlusion  
  0C = Deep water (causes HP loss, fully submerges sprites)  
  0D = Deep water with partial sprite occlusion  
  0F = Deep water with full sprite occlusion  
  10 = Allows map objects (e.g., doors, stairs)  
  80 = Impassable tile (e.g., walls)  
  82 = Solid, interactable tile (e.g., countertops or desks)  
  90 = Non-walkable tile with map object placement  
```  

Select the preset you want to use, then click-drag across the map and apply to your liking. Use vanilla map collision as a reference when making custom maps from scratch. Do know that the more reused a tile is, the more optimized the map's tileset is, so be wary that any changes you make to it applies to all instances its used. 

### Visual Reference for Collision Presets:  
![](https://media.discordapp.net/attachments/1124548029974839368/1323629983750422538/image.png?ex=677535fb&is=6773e47b&hm=cfdcdb88e59b35776955a6d39fdfaf2806b3dce8dff8a105c807acdf8dbe36f1&=&format=webp&quality=lossless)  