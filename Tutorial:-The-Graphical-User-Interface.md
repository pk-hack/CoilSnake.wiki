TODO: Take updated screenshots, rephrase

# The Graphical User Interface
Even though it's not much to look at, CoilSnake's graphical user interface gets the job done, and it does it well. And while much of the interface appears self-explanatory, it never hurts to give more explanations. Each tab has its own purpose, so we'll go through them one by one.

To start up CoilSnake's graphical user interface on Windows, simply run the provided EXE file. On a Linux or OS X environment, after installation simply run the following command from your terminal: `coilsnake`

## Decompile
![](https://media.discordapp.net/attachments/1124548029974839368/1145315215320293466/image.png)

The **Decompile** tab is used to take a vanilla ROM of Earthbound and decompile it to a directory on your hard drive. You specify the source ROM and the directory where CoilSnake will place its files. 

## Compile
![](https://media.discordapp.net/attachments/1124548029974839368/1145314773861400576/image.png)

The **Compile** tab does the exact opposite: it takes a project directory and compiles it into a new ROM, which you can then playtest in an emulator or a development cartridge. You'll need to select a base ROM for this task. Hit Compile and let CoilSnake do its magic – it shouldn't take too long.

### The "Run" Button

You probably noticed the **Run** buttons in this tab. Clicking one of those buttons will launch your SNES emulator from CoilSnake with the ROM that is selected in that row. To use this feature, you must first tell CoilSnake which SNES emulator you would like to use by selecting it in the **Settings** menu, under **Configure Emulator**.

### The "Edit" Button

You'll also notice the **Edit** button in this tab, next to where you've selected your Project. Clicking that button will launch **EB Project Editor** for editing your project. How to use the EB Project Editor will be covered in a separate section, but for now it's enough to know that you'll be clicking this button when you want to edit map-related data. To allow the EB Project Editor to start properly, you'll have to tell CoilSnake where your installation of Java is located, which can be configured in the **Settings** menu, under **Configure Java**.

**TODO: Find the common javaw.exe install location and put it here**

## Upgrade
![](https://media.discordapp.net/attachments/1124548029974839368/1145315912044523561/image.png)

The **Upgrade** tab is used to convert a CoilSnake project created with a previous version of CoilSnake to the latest CoilSnake project format, while preserving existing data. You need to provide a clean, unmodified ROM to serve as a reference, and the Project Directory to be upgraded by CoilSnake. Make a backup first!

## Decompile Script
![](https://media.discordapp.net/attachments/1124548029974839368/1145316409220546681/image.png)

The **Decompile Script** tab is used to decompile the game script into a project's `ccscript` directory. In addition, the project's YAML files will be modified to link to the new decompiled script files. You'll want to use this feature if you're making an extensive modification of EarthBound's script, such as a translation into another language.

## Apply Patch
![](https://media.discordapp.net/attachments/1124548029974839368/1145316759944044624/image.png)

The **Apply Patch** tab is what allows you to apply patches (ROM hacks) to a ROM! Only enable the IPS checkbox when the patch file is in the IPS format. 

## Create Patch
![](https://media.discordapp.net/attachments/1124548029974839368/1145317708213256222/image.png)

The **Create Patch** tab is how you're going to make your hack public! Please make sure to use the ebp file format and not IPS. 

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