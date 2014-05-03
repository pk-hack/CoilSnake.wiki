Instructions for creating standalone binary versions of CoilSnake which are suited for public distribution.

## Windows

1. Install:
  1. [Python 2.7](https://python.org/download/releases/2.7.6)
  1. [Microsoft Visual C++ 2008 Express Edition](https://go.microsoft.com/?linkid=7729279)
  1. [SetupTools](https://pypi.python.org/pypi/setuptools#windows-7-or-graphical-install)
  1. [Pillow](http://pypi.python.org/pypi/Pillow)
  1. [PyYAML](http://pyyaml.org/wiki/PyYAML)
  1. [py2exe](http://www.py2exe.org/)
  1. [NSIS 3.x](http://nsis.sourceforge.net/Download)
1. Copy `EbProjEdit.jar` into `coilsnake/assets/bin`
1. Copy CCScript's `ccc.exe` into `coilsnake/assets/ccc`
   * [Download](http://starmen.net/pkhack/ccscript/download/ccscript1337.zip)
1. Copy mobile-sprout's `lib` directory into `coilsnake/assets/ccc`
1. `python.exe setup.py install`
1. Copy [CCScriptWriter](https://github.com/Lyrositor/CCScriptWriter)'s `CCScriptWriter` directory into the root CoilSnake directory
1. `python setup_exe.py py2exe`
1. Run `coilsnake.nsi`
1. Insert `CoilSnake.exe` into a zip