Test Plan for version 1.2 release

**Decompiling/Compiling/Decompiling Cycle**

1. Decompile an EB ROM to a new Project
1. Compile the new Project to a new EB ROM
1. Decompile the new EB ROM to a second Project
1. Diff the two projects and verify that there are no significant differences

**Project Upgrading**

***1.0 -> 1.2***

1. Create a project using CoilSnake 1.0
1. Attempt to compile the project and have it fail
1. Upgrade the project
1. Diff this new project to a clean 1.2 project

***1.1 -> 1.2***

1. Create a project using CoilSnake 1.1
1. Attempt to compile the project and have it fail
1. Upgrade the project
1. Diff this new project to a clean 1.2 project

**GUI Preferences**

1. Delete the preferences file
1. Open & close CoilSnakeGUI
1. Verify that the preferences file is created correctly

**Add/Removing Headers**

1. Test removing a header
1. Test adding a header

**CCScript Piping**

***GUI***

1. Deliberately cause a CCC error in CoilSnakeGUI
1. Ensure that the error is recognized and piped

***Command Line***

1. Deliberately cause a CCC error in CoilSnake command line client
1. ensure that the error is recognized and piped

**Lunar IPS**

1. Compile a project to a ROM
1. Added a header to the outputted ROM using CoilSnakeGUI
1. Make a patch of the outputted ROM against a clean ROM using Lunar IPS
1. Copy the clean ROM to tmp.smc
1. Apply the patch to tmp.smc
1. Verify that tmp.smc and the outputted ROM are identical

**Error Messages**

1. Cause an error in CoilSnakeGUI
1. Ensure the error message is hidden/expanded based on the menu option