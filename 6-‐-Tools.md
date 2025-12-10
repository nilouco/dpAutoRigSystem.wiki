In the Tools tab, we can find useful tools to help the rigging process.

## ![CopyPasteAttr](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_copyPasteAttr.png) Copy Paste Attribute
It lets us easily transfer attribute values from the source item (the first selected node) to the destination items (the second and beyond selected nodes).
* UI:
    - Copy Attributes: it'll grab the selected channel box attributes, or all displayed attributes if no attribute is currently selected. It stores the values in the memory.
    - Paste Attributes: it just pastes the stored values to the selected nodes' attributes.
    - Copy and Paste Attributes: it does the copy and paste buttons together.

![dpAR_Doc5_wiki_04_Tool_CopyPasteAttr](https://github.com/user-attachments/assets/30adeabc-4e81-4da0-a665-d89601e05c6e)
> Doc5 - Copy Paste Attributes: https://youtu.be/M8Md1ra4H7U

## ![CorrectionManager](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_correctionManager.png) Correction Manager
It's a powerful tool to read poses to activate correctives. The idea is to get the input values from angles or distances and calculate the intensity of the output value that will be used as a corrective driver. We can use it to drive joints, blendShapes, or whatever we want. The concept is that we have a network node storing all linked nodes' connection info and their values, and we use the UI to help us set these values and behaviors.
* UI:
    - Create: a button to add a new network node in the scene to read the integration between the 2 selected nodes and the given name.
    - Type:
        - Angle: it reads the angle between the input nodes.
        - Distance: it creates the setup, measuring the distance between the input nodes.
    - Rivet: stick the selected nodes using rivet setup.
    - Refresh: it just refreshes the UI to load the current correction manager network nodes in the scene.
    - Existing: there's a text field to filter the network nodes by name. (Use space to multiple filter).
    - Scroll field: list the network nodes to select the desired item and access the bottom section for editing.
    - Edit Selected:
        - We can set some attributes here to calibrate and configure the corrective feature, like axis, axis order, interpolation [Linear, Smooth, Spline], decompose, etc.
        - Range: these fields are useful to set the input and output values for the start and end positions. For example, if we want to start reading the angle from zero rotation to 90 degrees, and we aim to activate a blendShape from zero to one, we should set: 
            + start input  = 0; 
            + end   input  = 90;
            + start output = 0;
            + end   output = 1;

![dpAR_Doc5_wiki_05_Tool_CorrectionManager](https://github.com/user-attachments/assets/c9be881c-5c91-4d4f-9a1b-7cb846bc089f)
> Doc5 - Correction Manager: https://youtu.be/aRJgMpda320

## ![CustomAttributes](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_customAttr.png) Custom Attributes
The script uses predefined attributes to perform specific tasks during rig creation, validation, publishing, or rebuilding. Usually, the script uses attributes with names starting with `dp`. This tool has a UI to access these attributes.
* UI:
    - Filter text field.
    - Main list objects and attributes layout.
    - Buttons:
        + Add: open a window with some buttons to add predefined attributes or create a custom attribute.
        + Remove: open a window with buttons to remove the found attributes if they exist.
        + Update dpID: re-generate a new dpID (a unique identification) encrypted attribute.
        + Reveal dpID: open a window to see the dpID data info. Useful to check if the node was renamed or see when the node was created and processed by the system.
    - Setting attributes: there are some checkboxes to choose what we want to list or not in the main list of objects layout, by type and suffix.

![dpAR_Doc5_wiki_12_Tool_CustomAttr](https://github.com/user-attachments/assets/3d750628-3376-40bf-9ab4-83de152cf80c)
> Doc5 - Custom Attributes: https://youtu.be/0zitJYDeKsE

## ![FacialConnection](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_facialConnection.png) Facial Connection
This tool has 2 functionalities: give us predefined target node naming and connect the facial controllers to the blendShape node or the facial joints.
* UI:
    - Create default targets: make a copy of the selected node mesh and rename the duplicated nodes correctly. Those exact names will be used to connect the facial controllers. On the right side (R_), we can use the Target Mirror tool to create after sculpting the left side targets, or the Maya Shape Editor. Here are the predefined and expected names for a mesh of Body, for example:

`['Body_Base_Tgt', 'Body_Recept_Tgt', 'Body_Tweaks_Tgt', 'Body_Facial_Tgt_Grp', 'Body_L_BrowUp_Tgt', 'Body_L_BrowDown_Tgt', 'Body_L_BrowSad_Tgt', 'Body_L_BrowFrown_Tgt', 'Body_L_EyelidsClose_Tgt', 'Body_L_EyelidsOpen_Tgt', 'Body_L_LipsSide_Tgt', 'Body_L_MouthSmile_Tgt', 'Body_L_MouthSad_Tgt', 'Body_L_MouthWide_Tgt', 'Body_L_MouthNarrow_Tgt', 'Body_L_Sneer_Tgt', 'Body_L_Grimace_Tgt', 'Body_L_Puff_Tgt', 'Body_Pucker_Tgt', 'Body_LipsUp_Tgt', 'Body_LipsDown_Tgt', 'Body_LipsFront_Tgt', 'Body_LipsBack_Tgt', 'Body_UpperLipFront_Tgt', 'Body_UpperLipBack_Tgt', 'Body_LowerLipFront_Tgt', 'Body_LowerLipBack_Tgt', 'Body_SoftSmile_Tgt', 'Body_BigSmile_Tgt', 'Body_AAA_Tgt', 'Body_OOO_Tgt', 'Body_UUU_Tgt', 'Body_FFF_Tgt', 'Body_MMM_Tgt']`

*
    - Blend Shapes - Animation: connect the Head facial controllers' attributes to the blendShape node targets.
    - Facial Joints - Gaming: connect the Head facial controllers' attributes to the tweaker joint setups.

![dpAR_Doc5_wiki_13_Tool_FacialConnection](https://github.com/user-attachments/assets/01bbdd21-50f9-42ea-9e6b-80849423a63d)
> Doc5 - Facial Connection: https://youtu.be/cub8nC-thfQ

## ![HeadDeformer](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_headDeformer.png) Head Deformer
This tool will automatically create some deformers and controllers that we usually use in a cartoon head rig. We can also use it for props rigs, like plants, rocks, objects in general, because we can easily have good deformations in our animation.

It will create the following linear deformers, in this order, influencing a lattice (FFD) assigned to the selected meshes, or CVs:
* _bend2_ = (front, back)
* _bend1_ = (left, right)
* _squash_
* _twist_

The main controller (like an arrow) has attributes to set the intensity of the deformations, related to the translation. Also, this controller can display sub-controllers. There are some calibration attributes to configure in the main controller.
* UI:
    - It'll prompt a field to name the deformers, usually as _Head_.
    - If we choose the name as _Jaw_, it'll rotate the setup and prepare the nodes to work well as a jaw deformer.

After creating the setup, we need to parent the `HeadDeformer_Main_Ctrl_Grp` to the controller that we want this setup to follow. By default, if there's a head, it'll automatically parent to it.

![dpAR_Doc5_wiki_14_HeadDeformer](https://github.com/user-attachments/assets/0f202e10-df6b-46bc-b983-5a65e051cfd8)
> Doc5 - Head Deformer: https://youtu.be/KOwU7GEctlE





_WIP:_
## ![Isolate](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_isolate.png) Isolate
![]()
> Doc5 - Isolate: https://youtu.be/qOVdYngEwcA

## ![JointDisplay](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_jointDisplay.png) Joint Display
![]()
> Doc5 - Joint Display: https://youtu.be/nVxJJvSNy0M

## ![LimbSpaceSwitch](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_limbSpaceSwitch.png) Limb Space Switch
![]()
> Doc5 - Limb Space Switch: https://youtu.be/aPWJkR8KK54

## ![MatchMesh](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_matchMesh.png) Match Mesh
![]()
> Doc5 - Match Mesh: https://youtu.be/hSqHGN47I5k

## ![MotionCapture](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_motionCapture.png) Motion Capture
![]()
> Doc5 - Motion Capture: https://youtu.be/FHqhEeRGKK0

## ![OneSkeleton](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_oneSkeleton.png) One Skeleton
![]()
> Doc5 - One Skeleton: https://youtu.be/skL-mNuQJE4

## ![PrintSelection](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_printSelection.png) Print Selection
![]()
> Doc5 - Print Selection: https://youtu.be/Rw5OAbmI3rc

## ![Renamer](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_renamer.png) Renamer
![]()
> Doc5 - Renamer: https://youtu.be/E3Tca-TzKFs

## ![ReorderAttributes](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_reorderAttr.png) Reorder Attributes
![]()
> Doc5 - Reorder Attributes: https://youtu.be/Uiqbx6EOoMA

## ![Rivet](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_rivet.png) Rivet
![]()
> Doc5 - Rivet: https://youtu.be/l_VAQPcZ1AY

## ![TargetMirror](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_targetMirror.png) Target Mirror
![]()
> Doc5 - Target Mirror: https://youtu.be/ZHSoW5S87j8

## ![UpdateGuides](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_updateGuides.png) Update Guides
![]()
> Doc5 - Update Guides: https://youtu.be/94VB7S0PYgA

## ![UpdateRigInfo](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_updateRigInfo.png) Update Rig Info
![]()
> Doc5 - Update Rig Info: https://youtu.be/z7Fpq9jkLSc

## ![Zipper](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_zipper.png) Zipper
![]()
> Doc5 - Zipper: https://youtu.be/5_9RL_NvM_A






