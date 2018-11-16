![](tutorial_images/coilsnake_logo.png)

# Introduction
Greetings, and congratulations on discovering this document! By doing so, you have not only
ensured the renewal of hope for all of humanity, you have also saved an average of nine puppies from a
horrible demise! On a related note, you have also taken the first step towards learning how to hack
EarthBound using CoilSnake.

This guide will hopefully instruct you in all the basic techniques required to get you up and hacking
one of the greatest games in modern history. Beyond reasonable computer skills and a willingness to
learn, there are no real prerequisites, so let's jump right in!

## How can EarthBound be hacked? It's on a console!

EarthBound, like any other console game, can have its data extracted and manipulated on a computer
with special tools that are able to grab its ROM (Read-Only Memory) from its cartridge, where all the
game's programming and art is located. The ROM can then be passed through something called an
emulator, which attempts to recreate an SNES environment so that you can play EarthBound on a
personal computer.

Once you have your ROM, you'll need to get an emulator. [SNES9x](http://www.snes9x.com/) is highly recommended, as it works on Windows and Linux, possesses a plethora of features, and is easy to use. For Mac OS X, get [BSNES](http://www.bannister.org/software/bsnes.htm). Just open your ROM with Snes9x or BSNES and voilà – you can now play EarthBound on your computer.

Now that you have the game data on your computer, you can
start modifying the game. To do so, you can either manually
tweak the hexadecimal values (an explanation is beyond the scope
of this manual, but there are many useful resources on the
Internet) contained within the ROM (which is useful if your objective is to discover new features), or you
can use some of the many tools that have been written over the years to automate the process
considerably (particularly useful if you're less of a technical person and more of an artist-type). This
manual will focus on some of these tools (keep reading...).

## Well, okay, so what about Mother? And Mother 3?
For varying reasons, less efforts have been invested into hacking the games that preceded and
followed EarthBound, namely Mother/EarthBound 0 and Mother 3. In the case of the former, this is
mostly because it is much less interesting to work with the original Mother engine than with the
EarthBound engine, since the latter offers a greater degree of customization. In the case of Mother 3,
the architecture of its ROM makes it difficult to hack, so few efforts have been expanded toward doing
so.

There are a few tools, however; check them out at [STARMEN.NET's PK Hack forum Hacks, Tools, and Tutorials section](https://forum.starmen.net/forum/Community/PKHack/The-Catchall-Resources-Hacks-Index-Thread/page/1), under "Tools". These tools will not be covered in this manual.

## What do I need to start hacking?

**Operating system**: CoilSnake, CCScript, EarthBound Patcher and EBMusEd are cross-platform programs, and will work on Windows,
Mac and Linux. EbProjEdit will run on any system with Java installed. PSI Animation Editor and EarthBound Save State Editor are Windows-only programs, but
using the Mono library on Wine, they could potentially be made to run on Linux and Mac.

_Note: If you have problems with CoilSnake in Mac, take a look at this [tutorial](https://forum.starmen.net/forum/Community/PKHack/EarthBound-hacking-for-Mac-OS-X/2174023/)._

**Text editor**: Apart from an appropriate operating system, you'll need various standard utilities to edit
game files: a text editor to edit .yml files, such as NotePad++ (Windows), TextMate (Mac), or Gedit
(Linux). A word processor (such as Microsoft Word) is unlikely to work.

**Image editor**: Photoshop is the industry standard for image editing, and with good reason, but
remains an extremely expensive program. If you can't afford it, there are many other programs available,
such as GraphicsGale (free). Warning: while GIMP is an extremely popular open-source alternative to
Photoshop, there is currently a bug in recent versions when saving indexed PNGs; it is therefore not
recommended to use GIMP.

**Dependencies**: Individual programs might have third-party dependencies, or might even depend upon
each other to work. Each tool's documentation will outline what is needed.

**One human brain**: Preferably not in a jar.

## Acknowledgements

Much of the content of this tutorial was sourced (with permission) from [Lyrositor](https://github.com/lyrositor)'s [EB Hacking 101](http://www.lyros.net/files/EBHack101Latest.pdf) tutorial. However, that tutorial is out of date (since it was written when CoilSnake 1.2 was the latest version) and is no longer being updated, so this tutorial should be consulted instead when working with the newest versions of CoilSnake. ## What Are All Of These Numbers Next To The Different Commands And What Do They Mean? For information of what actions, arguments, and other things to know about, please visit Data Crystal. It has pretty much everything you need to know about command codes, ROM and RAM information. You can also visit EarthBound ROM Explorer if you'd like. It's also recommended to look at the CCScript tutorial.

EarthBound ROM Explorer: https://earthbound-rom-explorerr.herokuapp.com

Data Crystal, EarthBound: https://datacrystal.romhacking.net/wiki/EarthBound

CCScript Tutorial: http://starmen.net/pkhack/ccscript/Reference.html#1