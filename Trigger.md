Triggers, formerly known as doors, are objects that exist on an 8x8px grid and allow you to create interactions when the player steps on them and/or checks them, such as doors, stairs, ladders, and signs. You can add new triggers by right-clicking and selecting "New trigger".

## Trigger types
### ![triggerDoor](https://github.com/user-attachments/assets/f3c96296-f347-41fc-b053-7e5ee2cc4832) Door
Optionally executes a script and then warps the player somewhere else. Can be "locked" with a flag, preventing the warp but not the script. For information on warp styles, see [[Warp & TP]]. 
To execute a script after warping the player use the [1F 63 xxxxxxxx] control code where xxxxx is a label.

alternatively if you have imported the [stdext_only_new_commands](https://gist.github.com/PhoenixBound/1cbd84af035c7395911559e349a729a3#file-stdext_only_new_commands-ccs) file you could use the command like this
```
PutThisScriptOnTheDoor:
    // (any checks to see whether or not we'll run the cutscene should go here)
    queue_text(MyCutscene)
    eob

MyCutscene:
    window_open(1)
    "@Hello world!" wait
    window_closeall
    eob
    // yes This was ripped directly from PhoenixBound's script on starmen
```

### ![triggerEscalator](https://github.com/user-attachments/assets/3708733c-f1a0-4f0b-93b8-e13f6654c269) Escalator
When the player steps on these, they'll begin moving in the specified direction until they hit another escalator trigger. The terminus should have its direction set to "Nowhere".
### ![triggerLadder](https://github.com/user-attachments/assets/084c8dcf-5170-44f7-ac03-0d85a9bfca36) Ladder
If your map has a ladder, stack these vertically on the left side of the ladder.
### ![triggerObject](https://github.com/user-attachments/assets/af77d731-ab48-4094-9d92-04f8af647632) Object
These can be checked. Often used to make signs and stuff.
### ![triggerPerson](https://github.com/user-attachments/assets/e36d41b5-f3e9-47f5-a411-b08c6c1b3d41) Person
Like an object, but you use "Talk to" instead of checking them. Very situational, because usually an NPC is what you'll talk to instead.
### ![triggerRope](https://github.com/user-attachments/assets/c0c0b561-0a9a-4618-8138-087088c37216) Rope
Works exactly like ladder, but for rope climbing animations.
### ![triggerStairway](https://github.com/user-attachments/assets/dad2ee8f-317e-4cd4-9da8-519e31ce6dda) Stairway
Works exactly like escalator, but the player must walk up or down manually. Also, they're not usually one-way, unlike escalators.
### ![triggerSwitch](https://github.com/user-attachments/assets/c7b59c05-ea8d-4b42-b306-3ab2f7e78b0d) Switch
Will set a flag when walked on and can also trigger a script.

***
> [!TIP]
> * Some trigger types require certain collision flags, or they won't work. EBME will notify you if they aren't placed on the correct collision and provide a button to quickly fix the problem.
> * You can set a door's destination by clicking on the map when you use the "Set destination" button. You can also jump to it.
> * When you right-click, you can quickly add a generic trigger, rope, or ladder by pressing T, L, and R respectively.
> * The vanilla game gives doors inverted flag 340 when they should always be locked. The attached script will still run.

***
![image](https://github.com/user-attachments/assets/00bd1fc7-c0ba-4c2f-8d7f-3b83bf49dd94)

