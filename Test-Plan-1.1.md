Test Plan for version 1.1 release

**Decompiling/Compiling/Decompiling Cycle**

1. Decompile an EB ROM to a new Project
1. Compile the new Project to a new EB ROM
1. Decompile the new EB ROM to a second Project
1. Diff the two projects and verify that there are no significant differences

**Project Upgrading**

1. Create a project using CoilSnake 1.0
1. Attempt to compile the project and have it fail
1. Upgrade the project
1. Diff this new project to a clean 1.1 project

**GUI Preferences**

1. Delete the preferences file
1. Open & close CoilSnakeGUI
1. Verify that the preferences file is created correctly

**ROM Expanding**

1. Open CoilSnakeGUI
1. Expand a 24 mbit rom to 32 mbit
1. Expand a 24 mbit rom to 48 mbit
1. Expand a 32 mbit rom to 48 mbit