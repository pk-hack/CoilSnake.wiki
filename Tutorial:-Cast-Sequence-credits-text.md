# Cast Sequence credits text

The Cast sequence text is stored into the ROM as a compressed graphic, located in the data bank 21DA35-21E6E6.
You can rely on the tutorial found in Part VII of the Translation tutorial to 

* [Export and Modify Compressed Graphics](https://github.com/mrtenda/CoilSnake/wiki/Tutorial%3A-Export-and-Modify-Compressed-Graphics)

-------------------------------------

-------------------------------------


**1. Finding the CCS file that handles the Staff text.**

First off, you need to a quick search through your data_XX.ccs (data_55.ccs for newer dumps) files inside the /ccscript/ folder to find which one of them has the Staff text in it. You should look for the following text:

    l_0xe1413f: