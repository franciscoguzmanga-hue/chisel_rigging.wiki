# Installation

Chisel uses Pymel to work properly

## Requirements
* Maya 2024+
* Python 3.10.8
* Pymel 11.5.051.5.00

### Pymel
Installing Pymel:
- Open CMD.
- Go to maya python source: `C:\Program Files\Autodesk\Maya202X\bin\` or find the folder that contains `mayapy.exe`
- Execute: `mayapy -m pip install pymel`
- Test Pymel inside Maya's script editor: `import pymel.core as pm`

_Pymel installation: [Autodesk Documentation](https://help.autodesk.com/view/MAYAUL/2025/ENU/?guid=GUID-2AA5EFCE-53B1-46A0-8E43-4CD0B2C72FB4)_

### Chisel Installation
1. Copy the content inside Maya Document's folder: `C:\Users\[USER]\Documents\maya\2024\scripts`
2. Run:  