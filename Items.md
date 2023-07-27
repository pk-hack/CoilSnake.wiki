_List of files used:_
- `condiment_table.yml`
- `consolation_item_table.yml`
- `item_configuration_table.yml`
- `timed_delivery_table.yml`
- `timed_item_transformation_table.yml`

## Item Configuration

The standard properties for items are all set in `item_configuration_table.yml`. Let's look at the entry for the Super plush bear.

```yml
3:
  Action: 1
  Argument:
  - 17
  - 1
  - 1
  - 0
  Cost: 1198
  Help Text Pointer: $c53761
  Misc Flags:
  - jeff can use
  - ness can use
  - paula can use
  - poo can use
  Name: Super plush bear
  Type: 4
```

Again, a great deal of this should seem familiar.

- `Action` - The ID of the action (from `battle_action_table.yml`) that this item should take.
- `Argument` - A list of options, the meaning of which varies depending on the effect of the item:
  - `1st entry:` Stat increase. **NOTE:** You can make this actually _decrease_ a character's stats, but the vanilla game never does this.
    - `Weapons:` Offense increase. Values between 1-127 is an increase, 128-255 is a decrease
    - `Body:` Defense increase. Values between 1-127 is an increase, 128-255 is a decrease
    - `Arms:` Defense increase. Values between 1-127 is an increase, 128-255 is a decrease
    - `All food and condiments (Type 32, 36, 40, 44):` Subtype that determines what the other three arguments do
      - `0` - Restore HP
      - `1` - Restore PP
      - `2` - Restore HP+PP
      - `3` - Increase random stat (rock candy)
      - `4` - Increase IQ
      - `5` - Increase Guts
      - `6` - Increase Speed
      - `7` - Increase Vitality
      - `8` - Increase Luck
      - `9` - Healing Alpha
      - `10` - Cure poison
    - `Teddy bears:` Entry number on the playable_char_grx_table + 1. They're normally entries 15 and 16 on that table, so they have 16 and 17 for this argument.
  - `2nd entry:` 4th Character Stat increase/decrease. 
In case the item can be equipped to all members, if the item is equipped to Poo, he gets different stats for said item. This is what "4th Character" means.
    - `Weapons:` Offense increase/decrease. Values between 1-127 is an increase, 128-255 is a decrease
    - `Body:` Defense increase/decrease . Values between 1-127 is an increase, 128-255 is a decrease
    - `Arms & Others:` Defense increase/decrease. Values between 1-127 is an increase, 128-255 is a decrease
    - `Broken items:` IQ value needed to fix the item
    - `All food and condiments (Type 32, 36, 40, 44):` Amount to increase from previous argument. HP uses multiples of 6 only, while PP and all stats use the listed number. Having an argument value of 0 gives full recovery in the case of HP and PP, however, setting this value to 0 makes the item non-sellable.
  - `3rd entry:` Secondary Stat.
    - `Weapons:` Guts increase
    - `Body:` Speed increase
    - `Arms & Other:` Luck increase
    - `Broken items:` Item number it turns into after the item has been fixed
    - `All food and condiments (Type 32, 36, 40, 44):` Amount to increase/decrease from argument 1. HP uses multiples of 6 only, while PP and all stats use the listed number. Having an argument value of 0 gives full recovery in the case of HP and PP, however, setting this value to 0 makes the item non-sellable.
  - `4th entry:` Special argument
    - `Weapons:` Miss Rate. e.g. Having "-3" means the item can miss 3/16 of times (~18% chance of missing the attack).
    - `Body & Others:` Resistance to Paralysis, Flash, Freeze, Fire, etc. Each level of resistance has a separate number, and it adds those together. Fire resistance uses 1, 2 or 3 for level 1-3 of protection, Freeze resistance uses 4, 8, or 12, Flash uses 16, 32, 48, and Paralysis uses 64, 128, 192. e.g. If you want a level 3 protection item for fire and freeze, the value should be 15 (Fire 3 + Freeze 12).
In bit/byte terms, the resistance is represented by a byte long bitfield. Bits 0-1 are fire resistance, 2-3 are freeze resistance, 4-5 are flash resistance and 6-7 are paralysis resistance. These can be combined together.
    - `Arms:` Resistance to Hypnosis. Resistance for Hypnosis uses 0, 1 or 2 for level 1-3 of protection.
    - `All food and condiments (Type 32, 36, 40, 44):` Skip Sandwich timing
- `Cost` - The monetary cost of this item in shops. If you are able to sell the item in a shop, it will sell for half of this amount.
- `Help Text Pointer` - Accepts either a pointer or a CCScript label for the text to be displayed as an in-game description for the item.
- `Misc Flags` - Accepts zero, one, or more flags which have self-explanatory properties. The possible options are:
  - `ness can use`
  - `paula can use`
  - `jeff can use`
  - `poo can use`
  - `item can change`
  - `cannot be given away` - Used when moving an item from one character's inventory to another.
  - `cannot be stored with Escargo Express`
  - `item disappears when used`
- `Name` - The display name of this item.
- `Type` - Indicates what kind of item it is. This option also dictates what the "Argument" option does. Some possible values are:
  - `0` - A special type used for the Franklin badge
  - `4` - Teddy bears
  - `8` - Broken objects which Jeff can fix
  - `16` - Weapon with "Bash" command (Melee weapon)
  - `17` - Weapons with "Shoot" command (Ranged weapons like guns, yo-yos, beams...)
  - `20` - Items that can be equipped in "Body" section
  - `24` - Items that can be equipped in "Arms" section
  - `28` - Items that can be equipped in "Other" section
  - `32` - Food items
  - `36` - Beverages and capsules
  - `40` - Condiments
  - `44` - The Large pizza
  - `48` - Items with special properties
  - `52` - One-use items
  - `53` - Items which boost/lower stats in battle
  - `56` - Miscellaneous items which don't fit elsewhere,
  - `58` - Items which will only work if a sector property is set
  - `59` - Game items that aren't directly used

## Item Configuration (proposed new explanation)

The standard properties for items are all set in `item_configuration_table.yml`. Let's look at the entry for the Super plush bear.

```yml
3:
  Action: 1
  Argument:
  - 17
  - 1
  - 1
  - 0
  Cost: 1198
  Help Text Pointer: $c53761
  Misc Flags:
  - jeff can use
  - ness can use
  - paula can use
  - poo can use
  Name: Super plush bear
  Type: 4
```

Again, a great deal of this should seem familiar.

- `Action` - The ID of the action (from `battle_action_table.yml`) that this item should take.
- `Argument` - A list of options, the meaning of which varies depending on the type of item. We'll come back to this.
- `Cost` - The monetary cost of this item in shops. If you are able to sell the item in a shop, it will sell for half of this amount.
- `Help Text Pointer` - Accepts either a pointer or a CCScript label for the text to be displayed as an in-game description for the item.
- `Misc Flags` - Accepts zero, one, or more flags which have self-explanatory properties. The possible options are:
  - `ness can use`
  - `paula can use`
  - `jeff can use`
  - `poo can use`
  - `item can change`
  - `cannot be given away` - Used when moving an item from one character's inventory to another.
  - `cannot be stored with Escargo Express`
  - `item disappears when used`
- `Name` - The display name of this item.
- `Type` - Indicates what kind of item it is. This option also dictates what the "Argument" option does.

Because `Type` and `Argument` depend on each other, let's deal with them together.

### Item type 0 - Franklin Badge

The arguments do nothing.

### Item type 4 - Teddy bears

1st argument - Determines what character follows you while you have the bear. The game subtracts one before looking it up in playable_char_grx_table. The bears are normally entries 15 and 16 on that table, so they have 16 and 17 for this argument.

### Item type 8 - Broken objects which Jeff can fix

2nd argument - How much IQ Jeff needs before fixing this

3rd argument - Item number it transforms into after Jeff fixes it

### Item type 16 - "Bash" weapons, and Item type 17 - "Shoot" weapons

1st argument - Offense increase for Ness, Paula, and Jeff. Values between 1-127 is an increase, 128-255 is a decrease.

2nd argument - Offense increase for Poo. Values between 1-127 is an increase, 128-255 is a decrease.

3rd argument - Guts increase

4th argument - Miss rate, in 16ths. A 1 is a 1/16 chance of missing, a 2 is a 2/16 chance of missing, and so on.

### Item type 20 - "Body" equipment

1st argument - Defense increase for Ness, Paula, and Jeff. Values between 1-127 is an increase, 128-255 is a decrease.

2nd argument - Defense increase for Poo. Values between 1-127 is an increase, 128-255 is a decrease.

3rd argument - Speed increase

4th argument - Resistance to Paralysis, Flash, Freeze, Fire, and Paralysis Each level of resistance has a separate number, and it adds those together. Fire resistance uses 1, 2 or 3 for level 1-3 of protection, Freeze resistance uses 4, 8, or 12, Flash uses 16, 32, 48, and Paralysis uses 64, 128, 192. e.g. If you want a level 3 protection item for fire and freeze, the value should be 15 (Fire 3 + Freeze 12).
In bit/byte terms, the resistance is represented by a byte long bitfield. Bits 0-1 are fire resistance, 2-3 are freeze resistance, 4-5 are flash resistance and 6-7 are paralysis resistance. These can be combined together.

### Item type 24 - "Arms" equipment

1st argument - Defense increase for Ness, Paula, and Jeff. Values between 1-127 is an increase, 128-255 is a decrease.

2nd argument - Defense increase for Poo. Values between 1-127 is an increase, 128-255 is a decrease.

3rd argument - Luck increase

4th argument - Hypnosis and Brainshock resistance. 0, 1, and 2 are increasing levels of Hypnosis resistance and decreasing levels of Brainshock resistance. Numbers above 2 are 0% resistance to both.

### Item type 28 - "Other" equipment


1st argument - Defense increase for Ness, Paula, and Jeff. Values between 1-127 is an increase, 128-255 is a decrease.

2nd argument - Defense increase for Poo. Values between 1-127 is an increase, 128-255 is a decrease.

3rd argument - Luck increase

4th argument - Resistance to Paralysis, Flash, Freeze, Fire, and Paralysis. This works the same as it does for Body equipment, check there for details.

### Item types 32, 36, 40, and 44 - Foods

Type 32 has the "eat" command when you use it from the menu, type 36 has the "drink" command. There's no difference besides the words.

Type 40 is for condiments. Actually using condiments is a different table (below), but the stats here are what you get if you drink the ketchup packet.

Type 44 is for the Large pizza, which applies the same food to all characters.

1st argument - Determines what the 2nd and 3rd argument do
  - `0` - Restore HP
  - `1` - Restore PP
  - `2` - Restore HP+PP
  - `3` - Increase random stat (rock candy)
  - `4` - Increase IQ
  - `5` - Increase Guts
  - `6` - Increase Speed
  - `7` - Increase Vitality
  - `8` - Increase Luck
  - `9` - Healing Alpha
  - `10` - Cure poison

2nd argument - How much to do the thing specified in the 1st argument, for Ness, Paula, and Jeff. HP changes are multiplied by 6, while PP and stat gains use the number directly. Setting this to 0 makes both HP and PP max out instead.

3rd argument - The same as the 2nd argument, but for Poo instead.

4th argument - Skip sandwich timer increase. This is measured in 10ths of a second (6 frames) for some reason.

### Item types 48, 52, 53, 56 - Misc

The arguments don't do anything for these. The behavior is entirely determined by the action.

It's not clear if there's any actual difference between them. Type 48 is mostly but not all single-use revive items. 52 is multi-use. 53 is multi-use stat changing items. 56 are even more miscellaneous.

### Item type 58 - Requires a sector property to be set

The arguments don't do anything for these. The behavior is entirely determined by the action.

When using these items, the game will check if the map sector's item attribute is set to the item's ID. If it is, it allows the item to be used. Otherwise, it tells you the item can't be used here. This is used by the zombie paper, bicycle, and hawk eye to determine where they're allowed. If event flag 73 (Giygas defeated) is set, the sector attribute is ignored and always set to bicycle.

### Item type 59 - Items that can't be used

These have no action, and can only be used by giving them to someone or reading their help text.

## Condiments

Condiments get a special treatment, since they allow for "upgrading" of food items. The food items which can get upgraded are defined in `condiment_table.yml`. Each block corresponds to one item in `item_configuration_table.yml`; let's look at the one applied to Luxury jerky:

```yml
40:
  bad recover: 2
  condiment 1: 126
  condiment 2: 118
  effect: restore hp
  food: 245
  good recover: 100
  run time: 0
```

It might not be immediately obvious what all of these do, so let's take a look at them.

- `food` - The ID of the food item defined in `item_configuration_table.yml`.
- `condiment 1` and `condiment 2` - Indicates the two condiments' IDs from `item_configuration_table.yml` which can be applied to this item.
- `effect` - The type of effect the condiment will have on the food item. This can either be `restore hp`, `restore pp`, `restore hp/pp`, `increase random stat`, `increase iq`, `increase guts`, `increase speed`, `increase vitality`, `increase luck`, or `no visible effect`.
- `good recover` - The statistical gain any character but Poo will receive.
- `bad recover` - The statistical gain Poo will receive.
- `run time` - The duration for which the item will have an effect on the player (for Skip Sandwiches for
example).

## Special Items

There are two other files used in conjunction with items. The first is `timed_item_transformation_table.yml`, which is used for items like chicks, which eventually grow into chickens.

```yml
0:
  Delay: 50
  Item ID: 92
  New Item: 168
  Sound Effect: 0
  Sound Frequency: 0
```

- `Delay` - The time it takes for the item to transform into the next item.
- `Item ID` - The ID of the current item as defined in `item_configuration_table.yml`.
- `New Item` - The ID of the item to transform into.
- `Sound Effect` - The sound effect, if any, to play if the item is in any playable character's inventory. It shall repeated with the frequency set by `Sound Frequency`.

Additionally, the Li'l UFO and the Cute Li'l UFO have a special property whereby they might drop a
random "consolation item". The consolation_item_table.yml file lists all the possible items they can drop. The file is completely self-explanatory: `Enemy ID` points to the appropriate UFO in `enemy_configuration_table.yml`, and the `Item ID`s are the ones defined in `item_configuration_table.yml`.

## Timed Deliveries

Escargo Express and Mach Pizza can both deliver items to you when you require it, but they do take a
certain time to arrive; these times are defined in `timed_delivery_table.yml` as follows:

```yml
0:
  Delivery Failure Text Pointer: $c64cf8
  Delivery Success Text Pointer: $c64bbf
  Event Flag: 0xb4
  Sprite Group: 151
  Timer: 180
  Unknown:
  - 6
  - 0
  - 15
  - 0
  Unknown2:
  - 0
  - 2
  - 0
  - 2
```

This is the definition for a delivery by Mach Pizza.

- `Delivery Failure Text Pointer` - Indicates the text to be displayed when the delivery couldn't
be made (because the area is unreachable).
- `Delivery Success Text Pointer` - Indicates the text displayed upon a successful delivery of the requested item.
- `Event Flag` - The flag which, once set, schedules the delivery, and is unset once the delivery is
completed.
- `Sprite Group` - The ID of the sprite group of the delivery person.
- `Timer` - The time it takes for an item to be delivered.
- `Unknown` and `Unknown2` - (Obviously) unknown properties. Can you figure them out?