Instructions for creating standalone binary versions of CoilSnake which are suited for public distribution.

## Windows

1. Install:
  1. [Python 2.7](https://python.org/download/releases/2.7.6)
  1. [Microsoft Visual C++ 2008 Express Edition](https://go.microsoft.com/?linkid=7729279)
  1. [boost](http://sourceforge.net/projects/boost/files/boost-binaries/) (vc90 version)
  1. [SetupTools](https://pypi.python.org/pypi/setuptools#windows-7-or-graphical-install)
  1. [Pillow](http://pypi.python.org/pypi/Pillow)
  1. [PyYAML](http://pyyaml.org/wiki/PyYAML)
  1. [py2exe](http://www.py2exe.org/)
  1. [NSIS 3.x](http://nsis.sourceforge.net/Download)
1. Download mobile-sprout
1. Download and Install [CoilSnake](https://github.com/kiij/CoilSnake)
  1. Copy `EbProjEdit.jar` into `coilsnake/assets/bin`
  1. Copy the `mobile-sprout` repository into `coilsnake/assets/mobile-sprout`
  1. `python.exe setup.py install`
1. Download [CCScriptWriter](https://github.com/Lyrositor/CCScriptWriter)
1. Download [ccscript_legacy](https://github.com/mraccident/ccscript_legacy)
  1. `python.exe setup.py install_lib`
1. Create CoilSnake Exe
  1. Copy `CCScriptWriter\CCScriptWriter` into the root CoilSnake directory
  1. `path = c:\program files\microsoft visual studio 9.0\vc\redist\x86\Microsoft.VC90.CRT;c:\local\boost_1_55_0\lib32-msvc-9.0;%PATH%`
  1. `python setup_exe.py py2exe`
1. Run `coilsnake.nsi`
1. Insert `CoilSnake.exe` into a zip