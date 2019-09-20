# Cast Credits

The Cast sequence text is stored into the ROM as a compressed graphic, located in the data bank 21DA35-21E6E6.
Thankfully though, thanks to recent features in CoilSnake 4.0, you can now easily edit the Cast sequence without having to deal with all the compressed graphics stuff!

Although, there's one part of the Cast sequence that is nor encapsulated as a compressed graphic, and that is the text for Paula's mom, Paula's dad and Poo's master.

These are taken into account in the `dynamic_names.yml`, so how do we translate the remaining three names in the Cast credits for Paula's mom, Paula's dad and Poo's master?
Well, let's start!

-------------------------------------

**1. Editing the Dynamic Names.**

The Dynamic Names (as they were labelled) are the three particular instances in the Cast Credits where the names themselves are not taken from a compressed graphic, but rather as direct text from the game's data.

The three names that depend on this are `Paula's mom`, `Paula's dad` and `Poo's master`.
Thanks to some ASM trickery, we are able to format these three names in whatever order we want.

To begin with, first we need to figure out if the language you are translating the game to uses the name first for genitive forms. For example, English does the following:

* "Paula's mom"

While other languages, like Spanish, have the Paula name AFTER:

* "Mamá de Paula"

To edit these three, we need to focus our attention to the `dynamic_names.yml` file inside the `Cast` folder.
Once opened, you will notice the three previously mentioned entries with two settings.

```
Entry:
  mode: none/suffix/prefix
  text: Your text
```

Let's explain each one:

* Entry: Simple as that, this specifies which text will be replaced. This should *NOT* be modified
* mode: `none`, `suffix` or `prefix`. This setting establishes whether or not the text will use Paula or Poo's name in it (`none`), or if the name of the character will appear first or after your custom text. 
* text: Self explanatory. Your own text goes here.

The original game has the following:

```
Paula's dad:
  mode: suffix
  text: '''s dad'
Paula's mom:
  mode: suffix
  text: '''s mom'
Poo's master:
  mode: suffix
  text: '''s Master'
```

As you can see, it doesn't include neither Paula's nor Poo's name in there. That's because those names are taken from the game's RAM, and only the `'s dad` and the rest are taken as plain text.

So, to make full us of the `mode` setting, let's explain what each option for it does, alongside a clear example using `Paula's dad` as the base for each mode:

* `suffix`: Using the `suffix` setting will make it so that Paula/Poo's name appears first, or in other words, _before_ your text. So it will appear in game like "Paula (your text)" or "Poo (your text)". The original game uses this for all three, so that it can print "Paula" and "Poo" first, and then the `'s dad` after. Original EarthBound prints the text with Paula's dad with Paula's name being printed first as a `suffix`, and then the rest of the text:

```
Paula's dad:
  mode: suffix
  text: ''s dad'
```

* `prefix`: Using the `prefix` setting will make it so that Paula/Poo's name appears last, or in other words, _after_ your text. In-game it will appear like "(Your text) Paula" or "(Your text) Poo". This is useful for certain languages that tend to place certain things last in a sentence. In Spanish, the genitive form requires the name to go last in the sentence. In this case, the `prefix` form will be of great help:

```
Paula's dad:
  mode: prefix
  text: 'Pap[B0] de '
```
(Don't forget to leave a space so that Paula's name doesn't start immediately after the last letter you write)


* `none`: This will make it so that neither Paula's/Poo's name appears on the text when the Cast appears, meaning _only_ the text you write in `text` will show up, nothing else.  Let's say youu don't want to include Paula's name anywhere in there, or you want to give her dad a proper name, then you use the `none` setting:

```
Paula's dad:
  mode: none
  text: Paul Jones
```

--------------------

**2. Miscellaneous Graphics.**

The Miscellaneous graphics for the Cast sequence can be found inside the `MiscGraphic.png` image inside the `Cast` folder.

In this image, you will find the `CAST` text, the CAST text underline and also the special `mr. saturn` letters with the Saturn font. These two are the only special graphics that are used for the Cast sequence, everything else uses the main NameGraphic.png.

Both Misc and Name graphic images have the names as sprite text.
These are segmented into 16x16 tiles.

---------------------------

### Are you using CoilSnake 3.33 or below? See this page: [Cast Credits (3.X)](https://github.com/mrtenda/CoilSnake/wiki/Tutorial:-Cast-Sequence-credits-text-(3.X))