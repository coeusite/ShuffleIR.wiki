You can import Poketoru's lower-screen snapshots to ShuffleIR for 3DS 
and it will recognize it automatically.

You can capture snapshots by Miiverse on 3DS, upload them to Screenshot Album on Miiverse,
and download them to local.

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
    - For linux:  
```
pip install -r requirements_linux.txt
```  
    - For Windows: Not Applicable now.  
    - For Mac: Not Applicable now.  
4. Modify config.ini
```path to shufflemove = /path/to/your/Shuffle-Move/```
5. Run ```python ./ShuffleApp.py```