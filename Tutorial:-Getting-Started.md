# Getting Started

At a first glance, CoilSnake can seem pretty bare, but this bellies its powerful nature. For example,
while the GUI doesn’t seem to provide that many options, this is by design. Its true strength becomes
apparent once you run the software a first time. Let’s take a look at the GUI first. In the next chapter, we’ll actually make it do something.

## CoilSnake’s Graphical User Interface
To start up CoilSnake's graphical user interface, download and run the newest CoilSnake executable, available on the [CoilSnake website](kiij.github.io/CoilSnake).

Even though it’s not much to look at, it gets the job done, and it does it well. And while much of the
interface appears self-explanatory, it never hurts to give more explanations. Each tab has its own purpose, so we'll go through them one by one.

### Decompile
![](tutorial_images/decompile.png)

The **Decompile** tab is used to take an existing, vanilla ROM of Earthbound (modified/hacked ROMs will probably not work as well) and to decompile it to a directory on your hard drive. You specify the source ROM, the directory where CoilSnake will place its files, and you hit Decompile. The progress of the operation will appear in the white textbox below.

### Compile
![](tutorial_images/compile.png)

The **Compile** tab does the exact opposite: it takes a modified project directory (such as one exported using the **Decompile** tab) and compiles it into a new ROM, which you can then play to enjoy your hacks and modifications. You’ll need to select a base ROM for this task.. Hit Compile and let CoilSnake do its magic – it shouldn’t take too long.

#### The "Run" Button

You probably noticed the *Run* buttons in this tab. Clicking one of those buttons will launch your SNES emulator from CoilSnake and run the ROM which is selected in that row. To use this feature, you must first tell CoilSnake which SNES emulator you would like to use by selecting it in the **Settings** menu, under **Configure Emulator**.

#### The "Edit" Button

You'll also notice the *Edit* button in this tab, next to where you've selected your Project. Clicking that button will launch **EB Project Editor** for editing your project. How to use the EB Project Editor will be covered in a separate section, but for now it's enough to know that you'll be clicking this button when you want to edit map-related data. To allow the EB Project Editor to start properly, you'll have to tell CoilSnake where your installation of Java is located, which can be configured in the **Settings** menu, under **Configure Java**.

### Upgrade
![](tutorial_images/upgrade.png)

The **Upgrade** tab is used to convert a CoilSnake project created with a previous version of CoilSnake to the latest format, while preserving existing data. You need to provide a clean, unmodified ROM to serve as a reference, and the Project Directory to be upgraded by CoilSnake.

### Decompile Script
![](tutorial_images/decompile_script.png)

The **Decompile Script** tab is used to decompile the game script into a project directory (such as one exported using the **Decompile** tab). The game script will be decompiled into a series of CCScript files, all placed inside the project's *ccscript* directory. In addition, the project's YAML files will be modified to link to the new decompiled script files. You'll want to use this feature if you're making an extensive modification of EarthBound's script, such as a translation into another language.