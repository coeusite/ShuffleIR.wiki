# Introduction
You can import Poketoru's lower-screen snapshots to ShuffleIR for 3DS 
and it will recognize it automatically.

You can capture snapshots by Miiverse on 3DS, upload them to Screenshot Album on Miiverse,
and download them to local.

# Installation
## By pre-built package (Windows Only)
- Download pre-built package and unzip it to folder ShuffleIR-3DS 
- Download and unzip 3ds-addons.zip to ShuffleIR-3DS folder.
- Modify config.ini
```path to shufflemove = /path/to/your/Shuffle-Move/```
- Run ShuffleIR.exe

## By source
1. Install Python 2.7
2. Clone source code to local:
```
git clone -b 3ds git@github.com:coeusite/ShuffleIR.git ShuffleIR-3DS && cd ShuffleIR-3DS
```
3. Install dependencies:
    - For linux:  ```pip install -r requirements_linux.txt```  
    - For Windows:
        - wxPython: http://wxpython.org/download.php
        - (optional) Scipy: http://sourceforge.net/projects/scipy/
        - (optional) Numpy: http://sourceforge.net/projects/numpy/
        - Others through pip: ```pip install -r requirements_windows.txt```
    - For Mac: Not Applicable now.  
4. Modify config.ini
```path to shufflemove = /path/to/your/Shuffle-Move/```
5. Run ```python ./ShuffleApp.py```

# Instruction
## Setting
General settings are on the left part of ShuffleIR.
### Stage ID
Type or choose corresponding stage ID in Shuffle-Move, e.g. 016 for Nidoran-f.
### Icons on board
Press [Select Icons] to choose on-board icons.
### Barriers on board
Whether there is barriers on board.
### Metal Timer
This one indicates current metal timer. 
You may modify the timer for certain blocks in Shuffle Move instead of here.
## Normal Usage
1. Obtain a snapshot from Miiverse.
2. Click button [Import] and import the snapshot to ShuffleIR.
3. Click button [Export] to export results to ShuffleMove.

## Unrecognized Icons
1. Obtain a snapshot from Miiverse.
2. Click button [Import] and import the snapshot to ShuffleIR.
3. Choose [Make New Icon] in the lower-right corner.
4. Click on the unrecognized icon in the recognized grid.  
![](https://raw.githubusercontent.com/coeusite/ShuffleIR/3ds/images/newicon1.png)
5. Choose corresponding information for this icon and click [Save].  
![](https://raw.githubusercontent.com/coeusite/ShuffleIR/3ds/images/newicon2.png)
6. (Optional) Import the snapshot again.
7. Press [Save] button to save config.