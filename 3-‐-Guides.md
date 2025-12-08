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
* We need to choose the attribute values that we want for each module to define the setup behavior that will be created.
    - _Segments_: the number of joints/articulations will be created in the setup.
    - _Mirror_: if we want to create the mirrored guide to the chosen side, usually left/right (X axis = L --> R).
    - _Flip_: if we need to invert the mirrored guide orientation as well.
    - _Curve Degree_: the draw of the nurbsCurve
        - 0 - Preset = defined by the chosen preset [Classic (old style), Cubic (good for testing), Default (current style)]
        - 1 - Linear
        - 2 - Cubic
    - _Articulation_: create a joint in the same position as the original joint but with half of its rotation, getting a better deformation (_Jar).
    - _Corrective_: add new joints with corrective setup using the CorrectiveManager setup (_Jcr).
    - _Main controls_: it'll create extra controllers as a main rotation parent of the ordinary line controllers. They'll have an attribute named subControlDisplay to change the segment controllers' visibility.
    - _Deformed by_: useful to integrate with the headDeformers.
    - _reOrient button_: tries to align the guides correctly.
* If we want to delete a module, the best way is to use the red button "**Delete**" in the UI.
* If we want to duplicate a module guide, we can use the violet button "**Duplicate**" in UI or use the Maya shortcut `Ctrl + D`.
* Also, if we want to create the rig of just one module, but nothing more, we can use the yellow button "**Rig**" in UI.

Here is an example of the guides created using the **Biped** button, where we can see attributes to configure by selecting the Limb module named _Arm_:

![dpAR_Doc5_wiki_07_BipedGuideExample](https://github.com/user-attachments/assets/017c1277-b343-4e41-ba40-7cde2335ab20)

##### Edit Modules
* When we create a guide, we're instancing a module, and we can edit it using the UI.
    - We can write a guide name in the text field.
    - By clicking on the "**+**" sign, we can open the Guide Info window to edit some attributes of the current selected guides.
        - _Display annotation_: change the annotated name visibility in the viewport.
        - _Radius_: same as using the radius guide to define the size of the controllers' shape.
        - _Shape Size_: change the size of the current guide shapes.
        - _Color button_: allows us to select the color of the nurbsCurve guides locators in the viewport.
    - We also have some attributes to edit in the ChannelBox of the selected GuideBase node.
        - _Pin Guide_: it's handy to pin the selected guide node when we need to move its parent. The pinned guide becomes red. It'll be free again if we change the attribute to off (zero).
        - _World Size_: scale the guide from the original world zero coordinates or from its parent pivot.

![dpAR_Doc5_wiki_08_GuideInfo](https://github.com/user-attachments/assets/da34878b-58dd-4f5c-9b97-75ba7c5ce502)

##### Rigging Options
* We have some options at the bottom of the Rigging tab to allow us to edit the preferences for building the guides, including:
    - Prefix for all nodes.
    - Display joints after creating the rig.
    - Hide guide groups in the Outliner (dpAR_Temp_Grp and dpAR_GuideMirror_Grp).
    - Integrate all modules, rigging them together. If not active, the yellow rig button will be called for all modules individually.
    - Use Default Render Layer (masterLayer). Obsolete.
    - Colorize controllers (Left = Red, Blue = Right, Yellow/Cian = Middle).
    - Use the curve degree presets [0 - Preset, 1 - Linear, 3 - Cubic].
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

##### ![Chain](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_chain.png) Chain
It will create a chain of joints with ik, FK, or a dynamic setup.
> Doc5: https://youtu.be/FTPL5ZExOPQ

##### ![Eye](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_eye.png) Eye
It will create an eye setup with FK and a look at controllers as well. We can choose whether to generate the eyelid setup and whether to include iris, pupils, and specular controllers. It's designed to be integrated with the Head module, being a child of the UpperHead locator guide.
> Doc5: https://youtu.be/HzKwm_inDIE

##### ![Finger](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_finger.png) Finger
This module creates a rig for fingers. We can choose the number of phalanges. When rigged, the phalange controllers will be FK (forward kinematics), and the main controller will have the attributes to display the phalange controls, and also to rotate them. You can use it as IK too (inverse kinematics).

##### ![FkLine](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_fkLine.png) Fk Line
This module creates a joint chain with the number of joints desired. When rigged, the controls will be FK (forward kinematics). This is useful to create tails, ears, hairs or simple controls to objects.

##### ![Foot](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_foot.png) Foot
This module creates a foot rig with reverse foot system. It works fine when integrated with leg type of a limb module.

##### ![Head](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_head.png) Head
This module creates a head and neck rig integrated or no with the father module. There is the functionality of the head follows the chest. This module also include a jaw and chin controls.

##### ![Limb](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_limb.png) Limb
This module creates a limb rig with clavicle+elbow+wrist for an arm type or anc+knee+ankle for a leg type. There is the option to reOrient controls that is useful to aim clavicle to shoulder and align the wrist to the elbow. This module works fine in IK or FK with stretch. It also have a good integration with Foot module.

##### ![Nose](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_nose.png) Nose
It will create a nose setup to integrate it into the Head module.

##### ![Single](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_single.png) Single
It will create a simple joint position guide for only one joint in the rig. This is very useful to make an indirect skinning passing the skinCluster through a blendShape target as a tweaker additional controller.

##### ![Spine](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_spine.png) Spine
This module creates a spine rig using ribbon system to be more flexible. You can choose the number of middle controls. If integrated to other modules, will receive parent information from Limbs and Head.

##### ![Steering](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_steering.png) Steering
It will create a steering to be integrated into the Wheel modules.

##### ![Suspension](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_suspension.png) Suspension
It will create a suspension setup like a piston, very useful in mechanical rigs.

##### ![Wheel](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_wheel.png) Wheel
It will create a wheel setup to be integrated into a vehicle rig.

***

### Integrated

##### ![Arm](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_arm.png) Arm
This scripted module creates a basic arm guide, with fingers parented to an arm type of a limb module.

##### ![Bike](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_bike.png) Bike
This scripted module creates a bike guide with wheels and fkLines modules.

##### ![Biped](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_biped.png) Biped
This scripted module creates a simple or complete biped guide, with all modules already parented using the correct mirror settings and a good name convention... You just need to place the guides in the correct location and press the  green "**RIG (all existing modules)**" button.

##### ![Car](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_car.png) Car
This scripted module creates a simple or complete car guide with wheels, steering, and fkLines ready to build a vehicle rig.

##### ![Leg](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_leg.png) Leg
This scripted module creates a basic leg guide, with foot parented to a leg type of a limb module.

##### ![Quadruped](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_quadruped.png) Quadruped
This scripted module creates a basic quadruped guide, with leg type limb modules parented to spine, a head, a eyeLookAt, a simple tail and ear using Fk Line modules.

##### ![Tweaks](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_tweaks.png) Tweaks
This scripted module creates a simple or complete tweaks guide with single modules very useful to improve the facial rig.

