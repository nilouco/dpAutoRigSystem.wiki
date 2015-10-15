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
* Also, if the rig is already generated, we can parent new guides to any existing control and if we use the main green rig button **RIG (all existing modules)**, so the new modules created will be automatically integrated to the existing rig setup.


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

![Rig button](https://cloud.githubusercontent.com/assets/14909366/10525382/6f764e06-7352-11e5-928d-2b1971d135fe.png)


### Skinning
* As we know, in a rig setup we can use many joints just to the setup and others joints to be skinned. The **Skinning** tab is very useful to list and select the joints that will be used to deform meshes.
* In the UI we have 2 lists:
    - Left: joint we can use to skinning (if the option *List dpAR joints* are active), in other words, the joints that have a **"_Jnt"** suffix and there an Boolean attribute **"dpAR_joint"** will be listed.
    - Right: geometries (mesh, nurbs, etc) the will receive the skinning joints influences.
* We can select the joints and geometries that we will create the skin deform.
* If we don't select any item from the 2 lists, all items listed will be assigned to the skin.
* To create the skinning, we can use just the blue button **"SKIN"**.
* After the skinCluster be created, we can use the other 2 buttons to **"Add"** or **"Remove"** the influences of the joints to geometries as we want.

![Skinning Tab](https://cloud.githubusercontent.com/assets/14909366/10523523/d48366d0-7348-11e5-99d6-dd212230056d.png)

* Here are the options used by the script to create the skinCluster node:

![Skinning options](https://cloud.githubusercontent.com/assets/14909366/10523526/d6f1588c-7348-11e5-9b52-43734002d870.png)

* Then, the next step will be paint the skinning weights using Maya native tools.


### Extra
Here is the Extra tab with the tools that we can apply to our rig. We will explain them:

![Extra Tab](https://cloud.githubusercontent.com/assets/14909366/10523564/0b04e918-7349-11e5-9dae-c1e9c91068aa.png)


