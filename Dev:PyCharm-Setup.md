<img src="https://github.com/user-attachments/assets/3865ca6b-49bf-41bb-85b5-583731382155" width=50% height=50%>

PyCharm is a great and free Python IDE that makes CoilSnake development easy. Here's how to set it up.

# Clone CoilSnake's git repository
1. `git clone git@github.com:pk-hack/CoilSnake.git`

# Install PyCharm
1. Download and install JetBrains Toolbox here: https://www.jetbrains.com/toolbox-app/
1. (Optional) In JetBrains Toolbox, go to Settings > Tools > Disable "Keep previous versions of tools to enable instant rollback" (prevents old versions of tools from taking up hard drive space)<br><img src="https://github.com/user-attachments/assets/cfa5ff50-18e4-4170-876b-9d5a9098b5cc" width=25% height=25%>
1. Open the "Tools" tab in JetBrains Toolbox
    1. Click the magnifying glass icon and search for PyCharm Community
    1. Install PyCharm Community

# Create a CoilSnake project in PyCharm
1. Open PyCharm Community by double clicking on it in JetBrains Toolbox
1. Create a new project in PyCharm
    1. In PyCharm Community, click "New Project"
    1. In the "New Project" window, click the folder icon on the right of the Location field and choose the location on your computer where you git clone'd CoilSnake<br><img src="https://github.com/user-attachments/assets/2e2a86ae-d2b0-4e8c-889c-026a2899c25f" width=50% height=50%>
    2. Click the "Create" button at the bottom-right of the "New Project" window
        - A window will pop up. Click the button to confirm that you're creating from existing sources.
    1. PyCharm will open your new project and take a minute to set everything up.
1. In your new PyCharm project, go to PyCharm's menu at the top of the PyCharm window and open `Menu > Settings > Project > Structure`. Mark the `coilsnake` and `tests` folder as sources. The window should end up looking like the image below. After you're done, press the OK button at the bottom-right of the window.<br><img src="https://github.com/user-attachments/assets/fb3c7b05-a564-41df-9a43-64c4b02128b0" width=50% height=50%>

# Install CoilSnake's dependencies and build its native extensions
1. Open the terminal by clicking the "Run" button at the bottom-left of PyCharm:<br><img src="https://github.com/user-attachments/assets/2b1a4f33-6eeb-441f-8ea8-f2d40b09787b" width=50% height=50%>
1. Install CoilSnake's dependencies:
    1. Type `pip install .` into PyCharm's terminal, press Enter, and wait for it to complete.
1. Build the native extensions (for compression/decompression):
    1. Type `pip install setuptools` into PyCharm's terminal, press Enter, and wait for it to complete.
    1. Type `python setup.py build_ext --inplace clean` into PyCharm's terminal, press Enter, and wait for it to complete.

# Run your CoilSnake project
1. In the left "Project" pane, find the `gui.py` file in the `script` folder.
1. Right click on it, then click "Run 'gui'"<br><img src="https://github.com/user-attachments/assets/7451764d-dce9-4578-8e50-d0dbf1fd00f7" height=50% width=50%>
1. After you've successfully run `gui.py` for the first time, you can more quickly do it by running it from the top of the PyCharm window:<br><img src="https://github.com/user-attachments/assets/33ad5a4d-9f17-4381-b3f8-11842965f662" width=50% height=50%>
