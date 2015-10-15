## How to use dpAutoRigSystem
The concept to using this script is very simple and intuitive. We need to create guides, parent them, set some attributes in order to create a rig setup from the guides and finally skin the models. We will try to explain you.

![dpAutoRigSystem](https://cloud.githubusercontent.com/assets/14909366/10523272/856a4ae2-7347-11e5-8248-1ba1169198c5.png)


### Create Guides
* We use the left buttons from UI to create a new guide.
* The _Standard_ modules are base modules.
* The _Integrated_ modules are scripts that combine many base modules.
* We are the following modules today:
    * Standard
        - Eye Look At
        - Finger
        - Fk Line
        - Foot
        - Head
        - Limb
        - Spine
    * Integrated
        - Arm
        - Biped
        - Leg
        - Quadruped
* Here is an example of guides created by **Biped** button:

![dpAR Guides](https://cloud.githubusercontent.com/assets/14909366/10523318/e210302c-7347-11e5-8bc3-532f0f95568a.png)


### Hierarchy
* We need to parent guides together in order to the script be able to know which guide will be father or child of another guide.
* Also, if the rig is already generated, we can parent new guides to any existing control and if we use the main rig green button **RIG (all existing modules)**, so the new modules created will be automatically integrated to the existing rig setup.


### Setup Guides
* When we select one module guide base, by viewport, outliner or using the Select button **"S"** (Selection) in the UI, we can have access to some options in **Edit Selected Module** UI layout.
* We need to chose the values that we want for each module, like for example, the mirror, segments, etc.
* If we want delete a module, the best way is using the red button **"Delete"** in UI.
* If we want duplicate a module guide, we can use the violet button **"Duplicate"** in UI or using the Maya shortcut **Ctrl + D**.
* Also, if we want create the rig of just one module, but nothing more, we can use the yellow button **"Rig"** in UI.

![Edit Selected Module](https://cloud.githubusercontent.com/assets/14909366/10523413/5a7eb68c-7348-11e5-892a-eb29b33a85bf.png)


### Creating the Rig
* When every thing is right for the guides, that means:
    - The guides are good placed, with respective position and orientation for the joints.
    - The options are ok.
    - The hierarchy of guides are done.
* We can create the completed rig setup using the main rig green button **RIG (all existing modules)**, so the modules will be created and automatically integrated.

