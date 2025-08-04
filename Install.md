1. Download the last release.
2. Copy the dpAutoRigSystem folder to your maya/scripts directory, or another MAYA_PATH, for example:
    * Windows
        - C:/Users/yourUserName/Documents/maya/scripts
        - C:/Program Files/Autodesk/Maya2011/Python/Lib/site-packages/dpAutoRigSystem
    * MAC
        - /Users/yourUserName/Library/Preferences/Autodesk/maya/2012-x64/scripts/
    * Linux
        - /home/yourUserName/maya/scripts
3. Run this code as Python in Maya ScriptEditor
``` python
import dpAutoRigSystem
from dpAutoRigSystem import dpAutoRig
autoRig = dpAutoRig.Start()
autoRig.ui()
```

Tips
* You can select the code, drag and drop from the ScriptEditor to your Shelf as a Python button.
* Attention: Your Maya version and/or yourUserName must be edited.

Videos
**How to Download, Install, and Update the dpAutoRigSystem**
* English: https://youtu.be/tATbwDWb_5o
* Français: https://youtu.be/KdkJndANYEI
* Português: https://youtu.be/VKw-_o-znEE