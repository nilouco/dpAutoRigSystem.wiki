Download the lastest [release](https://github.com/nilouco/dpAutoRigSystem/releases) or [commit](https://github.com/nilouco/dpAutoRigSystem/archive/refs/heads/master.zip).

***

### Method 1: Drag and drop (recommended)
1. Extract the downloaded file in the Downloads folder, drag and drop the `maya_installer.py` file into the Maya viewport:

![dpAR](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/install/install.gif) 


***

### Method 2: Manually
1. Copy the `dpAutoRigSystem` folder to your **maya/scripts** directory, or another MAYA_PATH, for example:
    * Windows
        - C:/Users/yourUserName/Documents/maya/scripts
        - C:/Program Files/Autodesk/Maya2011/Python/Lib/site-packages/dpAutoRigSystem
    * MAC
        - /Users/yourUserName/Library/Preferences/Autodesk/maya/scripts/
    * Linux
        - /home/yourUserName/maya/scripts
2. Run this code as Python in Maya Script Editor:
``` python
import dpAutoRigSystem
from dpAutoRigSystem.core import main
ar = main.Start()
ar.ui()
```
> * This code is stored in the `shelf_button.txt` file in the install folder.

> [!IMPORTANT]
> * Your Maya _version_ and _yourUserName_ must be edited.

> [!TIP]
> * You can select the code, drag and drop it from the Script Editor into your shelf as a Python button.
> * Usually, we set this image as our shelf button, grabbing it from the `icons` folder: ![dpAR](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/ar.png) 

Videos:\
**How to Download, Install, and Update the dpAutoRigSystem**
* [English](https://youtu.be/tATbwDWb_5o)
* [Français](https://youtu.be/KdkJndANYEI)
* [Português](https://youtu.be/VKw-_o-znEE)
* [Doc5 - PT](https://youtu.be/QOe1Few36a4)