## Disable the robot walking sound effect

    ROM[0xC40BDE] = 0

You can change 0 to be any sound effect you want to play. By default it's 0x0F, which results in the game playing sound effect 15 (and thus instrument 0x1A) when the party takes a step if they are in robot form.