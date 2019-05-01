## Enemy Editor

An RPG would not be an RPG without enemies. The game would go by too fast and would be too easy, bad guys have to be in the story too you know!

## At a Glance

If you've switched to Enemy Mode, you'll notice a whole bunch of big squares on the map's grid with numbers on them, scattered all over the place. These are Map Enemy Groups. They contain groups of enemies and where they spawn on the map. Now here's something to keep in mind, Enemy Groups and Map Enemy Groups are completely different from each other, so don't get them mixed up. Map Enemy Groups contain Enemy groups and tells the game where they spawn on the map. Enemy groups are what actually contain enemies. Let's take a deeper look:   

## Map Enemy Groups

As mentioned before, Map Enemy Groups contain enemy groups and spawn them in the game. When you open `map_enemy_groups.yml` in your project, this is what the layout would be. (Example would be group 167.) 
```  
  167:
  Event Flag: 0x7e
  Sub-Group 1:
    0: {Enemy Group: 360, Probability: 3}
    1: {Enemy Group: 361, Probability: 5}
  Sub-Group 1 Rate: 64
  Sub-Group 2: {}
  Sub-Group 2 Rate: 0
```

- `Event Flag` what flag will be activated when enemies are encountered.
- `Sub-Group 1:` (Unknown to me, someone else with more knowledge can edit here.)
- `0:` and `1:` are the set enemy groups that will be spawned. (I'm not too sure on how many enemy groups can be in a Map Enemy Group.)
- `Probability:` sets the chance of the groups being spawned.
(The rest below is unknown to me. For now, it's best we don't mess with them yet.)

## Enemy Groups

Enemy groups (as I mentioned previously) are what actually contain set enemies. They're located in the `enemy_groups.yml` file. 

```
360:
  Background 1: 286
  Background 2: 0
  Enemies:
  - {Amount: 1, Enemy: 67}
  - {Amount: 1, Enemy: 68}
  Fear event flag: 0
  Fear mode: run away if flag is unset
  Letterbox Size: 1
```

- `Background 1:` and `Background 2:` are what sets the background behind the enemy(ies)
- `Amount:` is what sets how many set number of enemies are in battle. 
- `Enemy:` is what the enemy will be in battle.
- `Fear event flag:` sets what level the enemy will run away from the party. (Party's level - 0 turns the flag off completely.)
- `Fear mode` is when the enemy will run away from the party whether the party is a high enough level or not.
- `Letterbox Size:` (Not sure what this does yet.)

## Conclusion

Now that you have some knowledge of how enemies are spawned, will you show mercy on the player?