## How to use dpAutoRigSystem
The concept to using this script is very simple and intuitive. We need to create guides, parent them, set some attributes in order to create a rig setup from the guides and finally skin the models. We will try to explain you.

![dpAutoRigSystem](https://cloud.githubusercontent.com/assets/14909366/10523272/856a4ae2-7347-11e5-8248-1ba1169198c5.png)


***

### Rigging Tab
##### Create Guides
* We use the left buttons from UI to create a new guide.
* The _Standard_ modules are base modules.
* The _Integrated_ modules are scripts that combine many base modules.
* We are the following modules today:
    * _Standard_
        - Eye Look At
        - Finger
        - Fk Line
        - Foot
        - Head
        - Limb
        - Spine
    * _Integrated_
        - Arm
        - Biped
        - Leg
        - Quadruped
* Here is an example of guides created by **Biped** button:

![dpAR Guides](https://cloud.githubusercontent.com/assets/14909366/10523318/e210302c-7347-11e5-8bc3-532f0f95568a.png)


##### Hierarchy
* We need to parent guides together in order to the script be able to know which guide will be father or child of another guide.
* Also, if the rig is already generated, we can parent new guides to any existing control and if we use the main green rig button "**RIG (all existing modules)**", so the new modules created will be automatically integrated to the existing rig setup.


##### Setup Guides
* When we select one module guide base, by viewport, outliner or using the Select button "**S**" (Selection) in the UI, we can have access to some options in **Edit Selected Module** UI layout.
* We need to chose the values that we want for each module, like for example, the mirror, segments, etc.
* If we want delete a module, the best way is using the red button "**Delete**" in UI.
* If we want duplicate a module guide, we can use the violet button "**Duplicate**" in UI or using the Maya shortcut `Ctrl + D`.
* Also, if we want create the rig of just one module, but nothing more, we can use the yellow button "**Rig**" in UI.

![Edit Selected Module](https://cloud.githubusercontent.com/assets/14909366/10523413/5a7eb68c-7348-11e5-892a-eb29b33a85bf.png)


##### Creating the Rig
* When every thing is right for the guides, that means:
    - The guides are good placed, with respective position and orientation for the joints.
    - The options are ok.
    - The hierarchy of guides are done.
* We can create the completed rig setup using the main rig green button **RIG (all existing modules)**, so the modules will be created and automatically integrated.

![Rig button](https://cloud.githubusercontent.com/assets/14909366/10525382/6f764e06-7352-11e5-928d-2b1971d135fe.png)


***

### Skinning Tab
* As we know, in a rig setup we can use many joints just to the setup and others joints to be skinned. The _Skinning_ tab is very useful to list and select the joints that will be used to deform meshes.
* In the UI we have 2 lists:
    - Left: joint we can use to skinning (if the option _List dpAR joints_ are active), in other words, the joints that have a "__Jnt_" suffix and there an Boolean attribute _dpAR_joint_ will be listed.
    - Right: geometries (mesh, nurbs, etc) the will receive the skinning joints influences.
* We can select the joints and geometries that we will create the skin deform.
* If we don't select any item from the 2 lists, all items listed will be assigned to the skin.
* To create the skinning, we can use just the blue button "**SKIN**".
* After the skinCluster be created, we can use the other 2 buttons to "**Add**" or "**Remove**" the influences of the joints to geometries as we want.

![Skinning Tab](https://cloud.githubusercontent.com/assets/14909366/10523523/d48366d0-7348-11e5-99d6-dd212230056d.png)

* Here are the options used by the script to create the skinCluster node:

![Skinning options](https://cloud.githubusercontent.com/assets/14909366/10523526/d6f1588c-7348-11e5-9b52-43734002d870.png)

* Then, the next step will be paint the skinning weights using Maya native tools.


***

### Extra Tab
Here is the Extra tab with the tools that we can apply to our rig. We will explain them:

![Extra Tab](https://cloud.githubusercontent.com/assets/14909366/10523564/0b04e918-7349-11e5-9dae-c1e9c91068aa.png)


##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_addHandFollow.png) Add Hand Follow
* This is a script to create parentConstraints for ik hand controls of a biped type rig.
* It will add an `Enum` attribute named _follow_ in each wrist ik control, then we will be able to change the space switch in order to the wrist ik control follows the chest, head, root, master or global control as we want.
* The default option for this attribute is _ChestA_Ctrl_.

![Add Hand Follow](https://cloud.githubusercontent.com/assets/14909366/10523637/633897f6-7349-11e5-9482-1f81188cf9b7.png)


##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_colorOverride.png) Color Override
* It is a script that we can select the color of a control using a little window.

![Color Override](https://cloud.githubusercontent.com/assets/14909366/10523891/cbb2f6cc-734a-11e5-9080-b2afb1add7db.png)

* This script will do:
    1. Get the shapes of selected transforms.
    2. Set _enableOverride_ attribute to 1 (on).
    3. Set the value of the _colorOverride_ attribute of the shape as l'index of the window button used.

![Drawing Overrides](https://cloud.githubusercontent.com/assets/14909366/10524087/b1e069d6-734b-11e5-9a3d-440a05e2283d.png)


##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_headDeformer.png) Head Deformer
* This is a script that will automatically create for us some deforms and a control as a setup that we usually use in cartoon head rigs.
* We also use it for props rigs, like plants, rocks, objects in general, because we can easily have good deformations in our animation.
* It will create for us the following linear deforms:
   - _bend2_ = (front, back)
   - _bend1_ = (left, right)
   - _squash_
   - _twist_
* The control (like an arrow) has some attributes to set the intensity of the deformation values in relation with its translation.
* The _twist_ is directly connected to the _rotateY_ attribute.
* The _squash_ has setDrivenKeys in order to be as cartoon style.
* Usually, in order to simplify the integration, we add those deforms in some lattice (ffd) points.


##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_ikFkSnap.png) Ik Fk Snap
* It is a little window with just 2 buttons and it is use to animation process.
* With this script, we can change from Ik to Fk or from Fk to Ik snapping.
* That means we change the system of a limb without change its position.

![Ik Fk Snap](https://cloud.githubusercontent.com/assets/14909366/10523662/87e79660-7349-11e5-932c-0de886927145.png)


##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_matchMesh.png) Match Mesh
* This script will transfer the position values for each vertex between 2 meshes.
* The first selected mesh will be the source mesh, and the second selected mesh will be the destination mesh.
* It is useful to update blendShape target meshes already integrated in our rig setup.
* The 2 meshes must have different names.
* **WIP:** _need to correct unit size (m, cm, etc)._

![Match Mesh](https://cloud.githubusercontent.com/assets/14909366/10523664/8af0a6bc-7349-11e5-8d8c-0188798a21e0.png)


##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_printSelection.png) Print Selection
* This is a very simple script that will just _print_ a selected item list as an output in the Maya ScriptEditor.


##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_targetMirror.png) Target Mirror
* This script will open a window to create mesh mirror.
* It is a very useful tool to create mirror of blendShape targets, for example.
* We need load the base mesh using the yellow button "**Original Model**".
* With the button "**Add**" we can add the selected meshes in the _Target List_ to be mirrored.
* The targets and the base mesh must have unlocked transformations.
* We can chose some options like: automatic renaming, mirror axis, copy positions, etc.
* The "_Clear Undo (faster)_" option will execute a `flush undo` to clear the computer memory in order to calculate faster, but it will clear the existing _Undo (Ctrl+Z)_.
* To create the mirror of the loaded meshes using the base mesh, we need just to use the green button "**Do Mirror Targets!**".

![Target Mirror](https://cloud.githubusercontent.com/assets/14909366/10523718/dc90a558-7349-11e5-9aab-e76cb8790757.png)


##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_updateRigInfo.png) Update Rig Info
* This is a simple script to update some information about our current rig setup.
* In fact, it will set 2 string attributes in the _Master_Ctrl_:
    * geometryList
    * controlList
* We use this 2 attributes to store the geometries and controls lists in order to use them by other scripts, like for example, the _Select All Controls_, a tool to select easily all controls of our rig when we anime.


##### Select All Controls
* _WIP_


##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/sq_stickyLips.png) Sticky Lips
* _WIP_

![Sticky Lips](https://cloud.githubusercontent.com/assets/14909366/10523882/be7d9a52-734a-11e5-8ca1-f3b0e8115f29.png)


***

Here is a little introduction in the first release version (2.0) post:
http://nilouco.blogspot.com/2011/10/dpautorigsystem-v-20.html