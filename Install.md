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
try:
    #Use the following line if the scripts is not copied in a maya path
    import sys
    #Change the text of "Your Path To The Project" for the path where you got the project
    #Ex Win --> sys.path.append("C:/Program Files/dpAutoRigSystem")
    #Ex Mac --> sys.path.append("/Users/yourUserName/dpAutoRigSystem")
    #Ex Linux --> sys.path.append("/home/yourUserName/dpAutoRigSystem")
    sys.path.append("Your Path to the project") # or just comment it with an # symbol at the start of this line
    
    import maya.cmds as cmds
    import dpAutoRigSystem
    import dpAutoRigSystem.dpAutoRig as autoRig
    reload(autoRig)
    autoRigUI = autoRig.DP_AutoRig_UI()
    print "\ndpAutoRigSystem loaded with success."
except:
    print "Error: importing python modules !!!"
    print "Make sure the dpAutoRigSystem is in a correct MAYA_PATH directory (C:/Program Files/Autodesk/Maya2011/Python/Lib/site-packages/dpAutoRigSystem), and do not change any file, please."
```

Tips
* You can select the code, drag and drop from the ScriptEditor to your Shelf as a Python button.
* Attention: Your Maya version and/or yourUserName must be edited.

Videos
**How to Download, Install and Update the dpAutoRigSystem**
* English: https://youtu.be/tATbwDWb_5o
* Français: https://youtu.be/KdkJndANYEI
* Português: https://youtu.be/VKw-_o-znEE