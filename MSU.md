<html>
<body>
<!--StartFragment--><html><head></head><body><h3>List of Files and Folders Used:</h3>
<ul>
<li><code inline="">msu1.ccs</code>: The Earthbound CCS file needed to allow MSU playback.</li>
<li><code inline="">[romname].msu</code>: Dummy file that lets the emulator/flashcart know this is an MSU-compatible game.</li>
<li><code inline="">[romname]-[musicID#].PCM</code>: The file that lets the CCS file know which MSU file will play over the Earthbound correlated music ID (in Decimal)</li>
<li><code inline="">wav2msu.exe</code>: The file that actually converts 44khz (or lower) wavs to PCM.</li>
</ul>
<h3>What is MSU? Is it EBMused 2?</h3>
<p>Nope, since ebmused is pretty much irreplacable. However, you can just make music in whatever dinky program you want, and then convert it to PCM and have it playback on real hardware!</p> 
<p>Documentation is admittedly scarce, and has led to confusion on how to properly use MSU in earthbound, which is the reason for the creation of this page.</p>
<!--StartFragment--><html><head></head><body><h3>Notable Examples of MSU Romhacks:</h3>
<ul>
<li><code inline="">Rootbound</code>: The one to use them exclusively over EBMused tracks.</li>
<li><code inline="">Ericbound</code>: ..yeah. That one.</li>
<li><code inline="">That one Earthbound Hip-Hop hack</code>: I can't find where that's at, but it's pretty nice from what I remember.</li>
</ul>
<p>Let’s start by editing Ness's sprite, <code inline="">001.png</code>. Your screen should look like the following:</p>
<p><img src="https://github.com/pk-hack/CoilSnake/assets/13182187/0f687ce9-0ecd-486c-a19b-9169bf80cffc" alt="Ness's sprite open in GraphicsGale"></p>
<p>Feel free to edit this sprite as needed. If you're working on a playable character, make sure to add diagonal sprites. Note that NPCs do not require diagonal sprites.</p>
<p>It’s important to stick to the predefined color palettes for sprites. CoilSnake does not use the palette information stored in the PNG files themselves. Instead, the colors are defined in <code inline="">sprite_group_palettes.yml</code>. While it’s possible to modify these palettes, doing so can be cumbersome, as changes require you to update all corresponding PNG files to avoid any inconsistencies during compilation. (A future tutorial will cover how to make this process easier.)</p>
<h3>Changing Sprite Dimensions</h3>
<p>The valid canvas sizes for sprites are as follows: <code inline="">(16x16)</code>, <code inline="">(24x16)</code>, <code inline="">(32x16)</code>, <code inline="">(48x16)</code>, <code inline="">(16x24)</code>, <code inline="">(16x32)</code>, <code inline="">(24x24)</code>, <code inline="">(16x32)</code>, <code inline="">(32x32)</code>, <code inline="">(48x32)</code>, <code inline="">(24x40)</code>, <code inline="">(16x48)</code>, <code inline="">(32x48)</code>, <code inline="">(48x48)</code>, <code inline="">(64x48)</code>, <code inline="">(64x64)</code>, and <code inline="">(64x80)</code>.</p>
<p>To demonstrate, let’s make Ness’s sprite taller. To save time, we’ll use an existing sprite, such as the tree in a pot, and overwrite Ness’s sprite.</p>
<p>Here’s the tree sprite (<code inline="">266.png</code>), which we’ll save as <code inline="">001.png</code> to replace Ness’s sprite:</p>
<p><img src="https://github.com/pk-hack/CoilSnake/assets/13182187/0dbbce15-0fa8-4554-9fff-dc3247104b52" alt="The tree sprite open in GraphicsGale"></p>
<p>Notice that the palette in this sprite is different—it uses one of the palettes defined in <code inline="">sprite_group_palettes.yml</code>.</p>
<p>Now that we’ve edited the sprite, open the <code inline="">sprite_groups.yml</code> file. Locate the data for the tree sprite (<code inline="">266.png</code>) and copy relevant properties into the data for <code inline="">001.png</code>.</p>
<p>Here’s what the data for <code inline="">001.png</code> should look like:</p>
<pre><code class="language-yml">1:
  East/West Collision Height: 8
  East/West Collision Width: 8
  Length: 16
  North/South Collision Height: 8
  North/South Collision Width: 8
  Size: 16x24
  Swim Flags: [false, false, false, false, false, false, false, false, false, false,
    false, false, false, false, false, false]
</code></pre>
<p>Modify the <code inline="">Size</code> property to <code inline="">16x48</code> without changing the other values.</p>
<p>After saving and compiling the changes, this is how it should appear in-game:</p>
<p><img src="https://github.com/pk-hack/CoilSnake/assets/13182187/dd5a71ee-3df2-40f1-9856-139ee48c905e" alt="The tree sprite appearing instead of Ness on the naming screen"></p>
<h3>Battle Sprites</h3>
<p>For battle sprites, you are free to use any 15 colors, plus one transparent color. For more detailed information, refer to the <a href="https://github.com/pk-hack/CoilSnake/wiki/Battle-Sprites">Battle Sprites tutorial</a>.</p>
<h3>Unused Sprites</h3>
<p>Currently, CoilSnake does not support adding new sprites, so you must overwrite existing ones. Fortunately, there are several unused sprite groups in the game that can be safely overwritten without causing any side effects. Here’s a list of completely unused sprite groups, which you can overwrite:</p>

Number | Description
-- | --
31 | Tiny underworld Escargo Express Man
32 | Tiny underworld Gonzales (Mach Pizza delivery guy)
38 | Tiny underworld Ness Photo Pose
42 | King climbing ladder
43 | King climbing rope
191 | Mr. Saturn Pu-pu emote
192 | Black Zzz emote
193 | Smoke/Thought bubbles emote
196 | Question mark emote
247 | Cracked tile
250 | Steam
251 | Whirlpool
275 | Mother 1 Starman capsule
321 | Friendly mole (not in a hole)
338 | Poo jumping
339 | Ness ghost jumping
340 | Paula ghost jumping
341 | Jeff ghost jumping
342 | Poo ghost jumping
345 | Unused Teddy Bear duplicate 1
351 | Heart emote
354 | Ness' Mom sitting (unique to English game, Japanese game is simply an X instead)
355 | Unused Venus poses
358 | Top left door corner
366 | Smiley face flag emote
379 | Unused Teddy Bear duplicate 2
380 | Unused Teddy Bear duplicate 3
383 | Ness sleeping with hat on
400 | Sparrow
408 | Money box
431 | Small Monotoli secret door
445 | Everdred ghost
452 | Cheering Sanchez brother
453 | Ness sleeping sitting up
454 | Paula sleeping sitting up
462 | Upper water wake
463 | Lower water wake


<h3>Palettes</h3>
For guidance on adding a new sprite palette, refer to the tutorial on <a href="https://github.com/pk-hack/CoilSnake/wiki/Adding-a-New-Sprite-Palette">Adding a New Sprite Palette</a>.