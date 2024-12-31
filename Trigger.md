![](https://media.discordapp.net/attachments/1124548029974839368/1323619252586024990/image.png?ex=67752bfd&is=6773da7d&hm=c2c4b3765565c97987c55ecb934fcdd3cf97c50c7c79c30f2f88fb967886b192&=&format=webp&quality=lossless)

Triggers, aka Doors, are special 8x8 plates that kind of work like NPCs, but are more collision based and have multiple types.

![](https://media.discordapp.net/attachments/1124548029974839368/1323619586960134174/image.png?ex=67752c4d&is=6773dacd&hm=e4c3ca4c950a6438ad6037cafac2c1b8157300f74428122ccb2e0e046d40259c&=&format=webp&quality=lossless)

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

_**Pay attention to the collision data wherever you're placing a trigger!**_
