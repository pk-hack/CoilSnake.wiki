TODO: Rephrase certain things.

# The Graphical User Interface
Even though it's not much to look at, CoilSnake's graphical user interface gets the job done, and it does it well. And while much of the interface appears self-explanatory, it never hurts to give more explanations. Each tab has its own purpose, so we'll go through them one by one.

To start up CoilSnake's graphical user interface on Windows, simply run the provided EXE file. On a Linux or OS X environment, after installation simply run the following command from your terminal: `coilsnake`

## Decompile
![CoilSnake's "Decompile" tab](https://github.com/pk-hack/CoilSnake/assets/13182187/4e719b8f-cf10-486f-9e5a-dff9c96eaf75)

The **Decompile** tab is used to take a vanilla ROM of Earthbound and decompile it to a directory on your hard drive. You specify the source ROM and the directory where CoilSnake will place its files. 

## Compile
![CoilSnake's "compile" tab](https://github.com/pk-hack/CoilSnake/assets/13182187/605abc9e-7d9d-4142-b845-2eed042856a0)

The **Compile** tab does the exact opposite: it takes a project directory and compiles it into a new ROM, which you can then playtest in an emulator or a development cartridge. You'll need to select a base ROM for this task. Hit Compile and let CoilSnake do its magic – it shouldn't take too long.

### The "Run" Button

You probably noticed the **Run** buttons in this tab. Clicking one of those buttons will launch your SNES emulator from CoilSnake with the ROM that is selected in that row. To use this feature, you must first tell CoilSnake which SNES emulator you would like to use by selecting it in the **Settings** menu, under **Configure Emulator**.

### The "Edit" Button

You'll also notice the **Edit** button in this tab, next to where you've selected your Project. Clicking that button will launch **EB Project Editor** for editing your project. How to use the EB Project Editor will be covered in a separate section, but for now it's enough to know that you'll be clicking this button when you want to edit map-related data. To allow the EB Project Editor to start properly, you'll have to tell CoilSnake where your installation of Java is located, which can be configured in the **Settings** menu, under **Configure Java**.

**TODO: Find the common javaw.exe install location and put it here**

## Upgrade
![CoilSnake's "upgrade" tab](https://github.com/pk-hack/CoilSnake/assets/13182187/13463a3d-5151-4215-ad8d-7835fbf87e75)

The **Upgrade** tab is used to convert a CoilSnake project created with a previous version of CoilSnake to the latest CoilSnake project format, while preserving existing data. You need to provide a clean, unmodified ROM to serve as a reference, and the Project Directory to be upgraded by CoilSnake. Make a backup first!

## Decompile Script
![CoilSnake's "decompile script" tab](https://github.com/pk-hack/CoilSnake/assets/13182187/a64e28b7-18c1-4e98-8778-065b2cf035cc)

The **Decompile Script** tab is used to decompile the game script into a project's `ccscript` directory. In addition, the project's YAML files will be modified to link to the new decompiled script files. You'll want to use this feature if you need to edit nearly all of EarthBound's text but want to keep the same story, such as when making a translation into another language.

## Apply Patch
![CoilSnake's "apply patch" tab](https://github.com/pk-hack/CoilSnake/assets/13182187/17dc5934-8282-4bbb-b7e2-204a98ec1f63)

The **Apply Patch** tab is used to help you play hacks of EarthBound made by other people.

ROMs contain lots of copyrighted content created by a game's original developers and artists. Because of this, most sites for distributing hacks of old games only allow users to upload files that describe **what has changed in their hack's ROM** compared to the original game ROM, instead of just letting users upload ROMs directly. That way, only someone who already has a copy of the original ROM (i.e., someone who owns the game) can get a copy of the hack. These files that describe changes from one ROM to another are called *patches*, because they're similar to patches of cloth sewn on your clothes: they can cover up holes in the clothes, and they incidentally change the way your clothes look.

Most EarthBound hacks are currently distributed in one of two patch file formats: the International Patching Standard (IPS) format, and the EarthBound Patch (EBP) format. CoilSnake supports applying both types of patches to your EarthBound ROM. When applying an IPS patch to a SNES game like EarthBound, you need to know whether the base ROM used in its creation had a header or not; the **ROM Header (IPS only)** checkbox can be used to have CoilSnake account for these differences for you, instead of needing to add or remove a header from a ROM manually (as described in the [Tools](#tools) section below).

## Create Patch
![CoilSnake's "create patch" tab](https://github.com/pk-hack/CoilSnake/assets/13182187/0cb55bfa-22c5-4db6-a32f-0ebac2f626d4)

The **Create Patch** tab is used to create a *patch file* (as described in the [Apply Patch](#apply-patch) section above) that describes the differences between the original EarthBound ROM and your own hack's ROM. **This is how you share your hack with others!**

CoilSnake supports creating both IPS patches and EBP patches. All you have to do is change the "Save as type" in the file dialog box for the patch from IPS to EBP. **You should probably choose the EBP option.** EBP patches can be loaded in many IPS patching programs if you change their file extension from `.ebp` to `.ips`. The main benefit of EBP is that CoilSnake will automatically what type of EarthBound ROM (headerless or headered? expanded?) is being used as the "clean base ROM." It stores that information in the patch file, to avoid confusion for people applying the patch to their own ROMs.

## Tools
The **Tools** menu is used to perform a few smaller, miscellaneous functions other than the main functions of CoilSnake described above:

- The **EB Project Editor** option in the Tools menu allows your to launch the EB Project Editor directly. Don't worry about what this is for now, we'll get into it later.
- The **Expand ROM to 32 MBit** option is used to increase the size of an EarthBound ROM file to 32 megabits. EarthBound is 24 megabits by default, performing this expansion increases the size of the ROM by about 1 megabyte. This increased size is useful for giving CoilSnake extra room to store data during compilation. If CoilSnake reports that it ran out of free space during compilation, you'll want to use this option to increase the size of your base ROM used in the compilation.
- The **Expand ROM to 48 MBit** option is identical to the Expand ROM to 32 Mbit option, except that it increases the size of a ROM even further, increasing the size of the ROM by about 2 megabytes instead of 1. CoilSnake supports expanding both 24 MBit ROMs and 32 MBit ROMs to 48 MBit.
- The **Add Header to ROM** option is used to add 512 bytes of null data to the beginning of a ROM file. This is useful because sometimes ROMs are expected to have this header by some programs. If you don't know what this is for, don't worry about this option.
- The **Remove Header from ROM** option does the opposite of the above option and removes the header from a ROM.

## Settings
The **Settings** menu is used to configure a few non-project specific parameters of operation.

- The **Configure Emulator** option is used to tell CoilSnake which emulator program to launch when you click the any of the "Run" buttons in any of the tabs.
- The **Configure Java** option is used to tell CoilSnake where your computer's installation of Java is. CoilSnake needs to use Java to launch the EB Project Editor.
- The **Configure CCScript** option is used to tell CoilSnake the location in the ROM to which your CCScript text should be compiled. If you don't think you need this, you can safely leave this option alone.
- The **Debug Mode** option toggles more verbose messaging from CoilSnake during its operations, which is useful for reporting bugs or troubleshooting problems.

# The Command Line Interface

For advanced users, CoilSnake offers a command line interface, supported in Linux and macOS environments. You can launch it by running the following command from your terminal:

```bash
coilsnake-cli
```

For more information about how it works, simply run:

```bash
coilsnake-cli --help
```