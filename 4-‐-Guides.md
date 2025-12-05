# Rigging tab

We find many types of module guides in the Rigging tab.

<img width="406" height="999" alt="dpAR_Doc5_wiki_01_Rigging_Tab" src="https://github.com/user-attachments/assets/8cec9508-d628-4922-ae20-d5a6f89f5399" />

To create a guide, we can use the left buttons.

It'll create all the necessary nodes in the viewport as a GuideBase nurbsCurve, a radius-circle guide, and locators to define the joints' positions. Also, it'll mount a new module instance in the UI, making configuration easy.

##### Hierarchy
* We need to parent guides together to mount one hierarchy of controllers in the built rig setup.
* Also, if the rig is already generated, we can parent new guides to any existing controller, and if we use the main green rig button "**RIG (all existing modules)**", the created modules will be automatically integrated into the existing rig setup.

##### Setup Guides
* When we select one module guide base, by viewport, outliner, or using the Select button "**S**" (Selection) in the UI, we can have access to some options in the **Edit Selected Module** UI layout.
* We need to choose the values that we want for each module, like, for example, the mirror, segments, etc. They'll define the setup behavior that will be created.
* If we want to delete a module, the best way is to use the red button "**Delete**" in the UI.
* If we want to duplicate a module guide, we can use the violet button "**Duplicate**" in UI or use the Maya shortcut `Ctrl + D`.
* Also, if we want to create the rig of just one module, but nothing more, we can use the yellow button "**Rig**" in UI.

Here is an example of the guides created using the **Biped** button, where we can see attributes to configure by selecting the Limb module named _Arm_:

<img width="1130" height="857" alt="dpAR_Doc5_wiki_07_BipedGuideExample" src="https://github.com/user-attachments/assets/017c1277-b343-4e41-ba40-7cde2335ab20" />

##### Rigging Options
* We have some options at the bottom of the Rigging tab to allow us to edit the preferences for building the guides.
* If we import some guides from a file, we need to remove the namespace (keeping just the original namespace of `ModuleType__dpAR_###:` because it's the way of the script to find the instanced modules in the scene. So, we need to reload the script to load the imported guides as well.
> Doc5: https://youtu.be/25CNBXgqwCQ

##### Creating the Rig
* When everything is right about the guides, that means:
    - The guides are well placed, with respective positions and orientation for the joints.
    - The options and attributes are well configured.
    - The hierarchy of parented guides is done.
* We can create the complete rig setup using the main rig green button **RIG (all existing modules)**, so the modules will be created and automatically integrated.

***

## Modules

There are 2 kinds of guides in the dpAutoRigSystem:
* _**Standard**_: base modules of specific setups.
* _**Integrated**_: templates of combined standard modules with proper parenting and configuration to build desired complex rigs.

### Standard

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_chain.png) Chain
It will create a chain of joints with ik, fk, or a dynamic setup.

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_eye.png) Eye
It will create an eye look at controls and setup, try to integrate it to head control.

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_finger.png) Finger
This module creates a rig for fingers. You can choose the number of falanges. When rigged, the falange controls will be FK (forward kinematics), and the main control will have the attributes to display the falange controls, and also to rotate them. You can use it as IK too (inverse kinematics).

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_fkLine.png) Fk Line
This module creates a joint chain with the number of joints desired. When rigged, the controls will be FK (forward kinematics). This is useful to create tails, ears, hairs or simple controls to objects.

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_foot.png) Foot
This module creates a foot rig with reverse foot system. It works fine when integrated with leg type of a limb module.

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_head.png) Head
This module creates a head and neck rig integrated or no with the father module. There is the functionality of the head follows the chest. This module also include a jaw and chin controls.

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_limb.png) Limb
This module creates a limb rig with clavicle+elbow+wrist for an arm type or anc+knee+ankle for a leg type. There is the option to reOrient controls that is useful to aim clavicle to shoulder and align the wrist to the elbow. This module works fine in IK or FK with stretch. It also have a good integration with Foot module.

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_spine.png) Spine
This module creates a spine rig using ribbon system to be more flexible. You can choose the number of middle controls. If integrated to other modules, will receive parent information from Limbs and Head.


***

### Integrated

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_arm.png) Arm
This scripted module creates a basic arm guide, with fingers parented to an arm type of a limb module.

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_biped.png) Biped
This scripted module creates a basic biped guide, with all modules already parented using the correct mirror settings and a good name convention... You just need to place the guides in the correct location and press the  green "**RIG (all existing modules)**" button.

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_leg.png) Leg
This scripted module creates a basic leg guide, with foot parented to a leg type of a limb module.

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_quadruped.png) Quadruped
This scripted module creates a basic quadruped guide, with leg type limb modules parented to spine, a head, a eyeLookAt, a simple tail and ear using Fk Line modules.

