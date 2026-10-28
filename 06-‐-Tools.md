In the Tools tab, we can find useful tools to help the rigging process.

## ![CopyPasteAttr](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/copy_paste_attr.png) Copy Paste Attribute
It lets us easily transfer attribute values from the source item (the first selected node) to the destination items (the second and beyond selected nodes).
* UI:
    - Copy Attributes: it'll grab the selected channel box attributes, or all displayed attributes if no attribute is currently selected. It stores the values in the memory.
    - Paste Attributes: it just pastes the stored values to the selected nodes' attributes.
    - Copy and Paste Attributes: it does the copy and paste buttons together.

![dpAR_Doc5_wiki_04_Tool_CopyPasteAttr](https://github.com/user-attachments/assets/30adeabc-4e81-4da0-a665-d89601e05c6e)
> Doc5: [Copy Paste Attributes](https://youtu.be/M8Md1ra4H7U)

## ![CorrectionManager](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/correction_manager.png) Correction Manager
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
> Doc5: [Correction Manager](https://youtu.be/aRJgMpda320)

## ![CustomAttributes](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/custom_attr.png) Custom Attributes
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
> Doc5: [Custom Attributes](https://youtu.be/0zitJYDeKsE)

## ![FacialConnection](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/facial_connection.png) Facial Connection
This tool has 2 functionalities: give us predefined target node naming and connect the facial controllers to the blendShape node or the facial joints.
* UI:
    - Create default targets: make a copy of the selected node mesh and rename the duplicated nodes correctly. Those exact names will be used to connect the facial controllers. On the right side (R_), we can use the Target Mirror tool to create after sculpting the left side targets, or the Maya Shape Editor. Here are the predefined and expected names for a mesh of Body, for example:

`['Body_Base_Tgt', 'Body_Recept_Tgt', 'Body_Tweaks_Tgt', 'Body_Facial_Tgt_Grp', 'Body_L_BrowUp_Tgt', 'Body_L_BrowDown_Tgt', 'Body_L_BrowSad_Tgt', 'Body_L_BrowFrown_Tgt', 'Body_L_EyelidsClose_Tgt', 'Body_L_EyelidsOpen_Tgt', 'Body_L_LipsSide_Tgt', 'Body_L_MouthSmile_Tgt', 'Body_L_MouthSad_Tgt', 'Body_L_MouthWide_Tgt', 'Body_L_MouthNarrow_Tgt', 'Body_L_Sneer_Tgt', 'Body_L_Grimace_Tgt', 'Body_L_Puff_Tgt', 'Body_Pucker_Tgt', 'Body_LipsUp_Tgt', 'Body_LipsDown_Tgt', 'Body_LipsFront_Tgt', 'Body_LipsBack_Tgt', 'Body_UpperLipFront_Tgt', 'Body_UpperLipBack_Tgt', 'Body_LowerLipFront_Tgt', 'Body_LowerLipBack_Tgt', 'Body_SoftSmile_Tgt', 'Body_BigSmile_Tgt', 'Body_AAA_Tgt', 'Body_OOO_Tgt', 'Body_UUU_Tgt', 'Body_FFF_Tgt', 'Body_MMM_Tgt']`

*
    - Create BlendShape Node: it'll create a blendShape node with all the new mesh targets connected to it.
    - Add combination targets: it'll include the basic combination targets already plugged into the created blendShape node.
    - Tweak target only: it creates just the tweak target connected to the new blendShape node.
    - Recreate targets: this function will try to extract all the target meshes from a blendShape node connected to the old recept. We should select the old recept mesh and the new mesh to apply it correctly.
    - Blend Shapes - Animation: connect the Head facial controllers' attributes to the blendShape node targets.
    - Facial Joints - Gaming: connect the Head facial controllers' attributes to the tweaker joint setups.
    - Calibrate Facial Joints: open a UI to calibrate the connected facial joints.

![dpAR_Doc5_wiki_13_Tool_FacialConnection](https://github.com/user-attachments/assets/26d5dc59-cfe2-4c8d-ac07-0a2626545851)

The calibrate facial joints UI helps us to find the values for the transformations related to the facial controller attributes.

![dpAR_Doc5_wiki_13_Tool_CalibrateFacialJoints](https://github.com/user-attachments/assets/561c12f6-3825-49c8-847b-f6e3c9d8d549)

> Doc5: [Facial Connection](https://youtu.be/cub8nC-thfQ)

## ![FingerHandPose](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/finger_hand_pose.png) Finger Hand Pose
This tool will automatically create some hand poses for the biped fingers.\
These are the pose attributes in the `Arm_Wrist_ToParent_Ctrl`:
* Curl
* Side
* Spread
* Scratch
* Relax

![dpAR_Doc5_wiki_46_Tool_FingerHandPose](https://github.com/user-attachments/assets/7686b744-45bc-4a1d-8101-b616f7ce3c6d)
> Doc5: [Finger Hand Pose](https://youtu.be/9NXwJuFkFSE)

## ![HeadDeformer](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/head_deformer.png) Head Deformer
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

![dpAR_Doc5_wiki_14_Tool_HeadDeformer](https://github.com/user-attachments/assets/0f202e10-df6b-46bc-b983-5a65e051cfd8)
> Doc5: [Head Deformer](https://youtu.be/KOwU7GEctlE)

## ![Isolate](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/isolate.png) Isolate
It's a simple tool for creating a rotation isolating setup for the selected transform node. It works by getting the rotation from the transform's grandfather and connecting the added isolate attribute to it. It's handy for hair or tail setup, for example.

> Doc5: [Isolate](https://youtu.be/qOVdYngEwcA)

## ![JointDisplay](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/joint_display.png) Joint Display
This tool has a window with multiple choices for joint draw display, respectively [Bone, Multi-Child as box, None, Joint].
* UI:
    - Filter name text field.
    - Radius: we can set the joint radius using this element.
    - Scroll fields: they will be populated by the joints in the respective display status.
    - Move buttons: change the selected joints to left or right in the scroll fields by status.
    - Change to: an option to directly choose the joint display for all listed joints.

![dpAR_Doc5_wiki_15_Tool_JointDisplay](https://github.com/user-attachments/assets/b36d332a-421f-4546-b69e-bc15cef6ae9d)

When we publish a rig, a validator calls this tool and changes all joint displays to none.
> Doc5: [Joint Display](https://youtu.be/nVxJJvSNy0M)

## ![LimbSpaceSwitch](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/limb_space_switch.png) Limb Space Switch
The building system automatically calls this tool. It verifies if there are a Spine and a Head module in the rig to create the Limb spaceSwitch. It adds an attribute in the extreme controller (Wrist/Ankle) named follow.
> Doc5: [Limb Space Switch](https://youtu.be/aPWJkR8KK54)

## ![MatchMesh](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/match_mesh.png) Match Mesh
This script will transfer all vertices' positions from the source mesh (first selection) to the destination mesh (second selection). They need to have the same topology. The two meshes must have different and unique names. It's handy to update the mesh of plugged blendShape targets without losing their connections.
> Doc5: [Match Mesh](https://youtu.be/hSqHGN47I5k)

## ![MotionCapture](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/motion_capture.png) Motion Capture
This tool is designed to connect the dpAutoRigSystem biped rig setup to the HumanIK motion capture plugin.
* UI:
    - Map limb ribbons: it allows the script to set the limb bend controllers to receive the mocap data, or not.
    - IK/FK Mode: choose for spine, arm, and leg mode.
    - Processes (phases to configure the setup):
        + Prepare T-Pose: put the character rig in a T-Pose as much as possible, aligning the axis.
        + Retargeting HumanIK: it creates a new character definition and sets the setup joints. Then, it creates a custom control rig and sets the predefined controllers. Also, it disables the clavicle/hips auto-rotate (follow) and the ikFkSnap. Resuming, it does the rig retargeting to HumanIK.
    - Animation:
        + Timeline button: it will snap to ik all the controllers with baked FK keyframes. That means it transfers the FK to ik all the timeline frames.
    - Cleanup:
        + Remove HumanIK: it deletes the HumanIK retargeting and restores the rig setup to default.

![dpAR_Doc5_wiki_16_Tool_MotionCapture](https://github.com/user-attachments/assets/79ee834a-6368-4bd4-b880-cff0707e9ca0)

Here's an example of retargeting and importing an animation:

![dpAR_Doc5_wiki_17_Tool_MotionCapture_Example](https://github.com/user-attachments/assets/8cfdd8af-e979-4b9d-8157-1383a226c871)
> Doc5: [Motion Capture](https://youtu.be/FHqhEeRGKK0)

## ![OneSkeleton](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/one_skeleton.png) One Skeleton
This is a straightforward script to mount a new rig skeleton hierarchy with one root joint, transferring all skinCluster influences to the new joints. It's handy when we need to export our rig to the web or a game engine. It's not possible to undo this process, so make sure to save a new copy of your wip file!

![dpAR_Doc6_wiki_18_Tool_OneSkeleton_UI](https://github.com/user-attachments/assets/d75d82ba-5e24-41da-ac6b-f0e0b609a63d)

There are 2 ways to mount the joints:

1. Trying to have a biped hierarchy:

![dpAR_Doc5_wiki_18_Tool_OneSkeleton_Hierarchy](https://github.com/user-attachments/assets/98e74dc3-0a69-4c76-93ea-50c92cfb6577)

2. Having all joints as floating children of the root joint:

![dpAR_Doc5_wiki_18_Tool_OneSkeleton_Floating_Joints](https://github.com/user-attachments/assets/66f0ee7d-8bf8-4646-8f92-55077f3bc667)
> Doc5: [One Skeleton](https://youtu.be/skL-mNuQJE4)

## ![PrintSelection](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/print_selection.png) Print Selection
This is a simple script that will just `print` a selected item list as an output in the Maya Script Editor. 
* It returns 2 types of printing:
    - List: pythonic.
    - String: separated by `;`
Here's an example:

```
Print Selection Result:
List:
['All_Grp', 'Ctrls_Grp', 'Data_Grp', 'Render_Grp', 'Proxy_Grp', 'FX_Grp']
String:
All_Grp;Ctrls_Grp;Data_Grp;Render_Grp;Proxy_Grp;FX_Grp;
```

> [!NOTE]
> It's becoming obsolete, and maybe it'll be removed from tools.

> Doc5: [Print Selection](https://youtu.be/Rw5OAbmI3rc)

## ![Renamer](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/renamer.png) Renamer
This tool has an interface to make the renaming task easier in Maya.
* UI:
    - There are 2 ways to list nodes:
        + Selected.
        + Hierarchy.
    - Sequence:
        + Name: the name of all nodes following the sequential order.
        + Start: the first number to start the numerical sequence.
        + Padding: the quantity of numbers padding, like [1 = 0, 2 = 00, 3 = 000, ...]
    - Prefix.
    - Suffix.
    - Search - Replace names.
    - Preview:
        + Current: list the current names of selected nodes before the renaming.
        + Rename to: list the result preview after the renaming.
    - Rename button: click on it to bulk rename nodes as shown in the preview lists.

![dpAR_Doc5_wiki_19_Tool_Renamer](https://github.com/user-attachments/assets/07d8236e-3523-4fc3-a5e2-ad940a6faec4)
> Doc5: [Renamer](https://youtu.be/E3Tca-TzKFs)

## ![ReorderAttributes](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/reorder_attr.png) Reorder Attributes
It's a nice tool to easily reorder the selected attributes in the Channel Box. It works well for multiple selection. It's very intuitive.
* UI:
    - Up: move the selected attribute to above of the next upper visible user-defined (extra) attribute.
    - Down: move the selected attribute to below of the next lower visible user-defined (extra) attribute.

![dpAR_Doc5_wiki_20_Tool_ReorderAttr](https://github.com/user-attachments/assets/fdf62a3a-f709-46cd-9929-35e3796dc269)
> Doc5: [Reorder Attributes](https://youtu.be/Uiqbx6EOoMA)

## ![Rivet](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/rivet.png) Rivet
This tool helps us attach nodes to a geometry surface. It creates a setup using a follicle, groups, and utility nodes.
* UI:
    - Create tab:
        + Geometry: a button to load the selected node name in the text field. It'll be used as the geometry to attach the rivet.
        + Add/Remove: buttons to load or remove selected nodes in the scroll list of nodes to be attached by the rivet.
        + Attach Translate.
        + Attach Rotate.
        + Create group to constrain: it'll add a new zero-out group to the node and apply the rivet setup on it.
        + Add invert setup to avoid double transformation: it'll add a multiply-divide to multiply the translate and/or rotate attributes by -1.
        + Create FaceToRivet geometry: it'll make a simplified copy of the mesh with optimized UVs to receive the rivet follicles and deform it by the loaded geometry to attach using a morph-deformer or a wrap-deformer.
    - Remove tab:
        + Select All: a button to select all the listed rivet controllers in the scroll list.
        + Refresh: updates the scroll list of the rivet controllers.
        + Filter: there's a text field to filter the name showing in the scroll list.
        + Scroll list: shows the controllers with rivet setup.
        + Remove Rivet: a button to delete the rivet setup of the selected controller and return the hierarchy as it was before.

![dpAR_Doc5_wiki_21_Tool_Rivet_UI](https://github.com/user-attachments/assets/97290940-78d6-4ada-8e82-f2c8d312d7a8) 
![dpAR_Doc5_wiki_22_Tool_Rivet_Remove](https://github.com/user-attachments/assets/ffac46d4-8eca-4c3d-b9fe-17862f09e825)
> [!IMPORTANT]
> _Requirement_: This rivet setup depends on the mesh `UVs` to work well.

> Doc5: [Rivet](https://youtu.be/l_VAQPcZ1AY)

## ![TargetMirror](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/target_mirror.png) Target Mirror
It's a useful tool to create blendShape target mirrors.
* UI:
    - Original Model: a button to load the neutral geometry mesh to be used as a base to be copied from.
    - Add/Remove: buttons to add or remove the selected nodes to the target scroll list.
    - Auto rename: automatically replace the duplicated target node using the _from_ and _to_ text fields. Usually from left (L_) to right (R_).
    - Axis: choose the direction it will be mirrored. _X_ by default.
    - Mirror position: set the duplicated and mirrored node position in opposition to the given target node.
    - Clear Undo: after duplicating and mirroring one target, the script will flush the undo to clean up the computer memory. It'll be better for the RAM because Maya will fill it quickly. This makes the processes faster, too. (Recommended).
    - Check history: verify if there are any input history nodes to avoid using the original base mesh deformed.
    - Do Mirror Targets!: a button to run this script.

![dpAR_Doc5_wiki_23_Tool_TargetMirror](https://github.com/user-attachments/assets/16149ce5-7939-45d9-9a41-802a08555f67)
> [!TIP]
> Before running this script, we recommend you create a wrap deformer between 2 temporary cubes using the options below (image), and delete them after. That will store the Maya user preferences of the wrap deformer. So the script will work much better and faster.

![dpAR_Doc5_wiki_24_Tool_WrapOptions](https://github.com/user-attachments/assets/d4ce45a2-7371-4c46-bc2b-06433b933459)
> Doc5: [Target Mirror](https://youtu.be/ZHSoW5S87j8)

## ![UpdateGuides](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/update_guides.png) Update Guides
This tool verifies if we have old guide versions in the scene and proposes updating them. It's always a good idea to use nodes from the latest script version, because we are always developing the code, and some new features depend on compatible guides to keep the system working well.
* UI:
    - It opens a window showing the old guides found, their names, and versions.
    - We can click the Update Guides button to fix them.
    - After running the updating process, the tool will ask if we want to delete the FaceToRivet geometry if it is no longer necessary for the setup anymore. Also, it'll ask us if we want to delete the old guides (recommended)

![dpAR_Doc5_wiki_25_Tool_UpdateGuides](https://github.com/user-attachments/assets/60cc6c28-d287-425f-89cd-cdce6ee4e9f1)
> [!WARNING]
> * It isn't compatible with ancient guide versions.
> * We expect update guides since v5.01. If you want to update guides from older versions, we recommend using the sequential releases, please.

> Doc5: [Update Guides](https://youtu.be/94VB7S0PYgA)

## ![Zipper](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/icons/zipper.png) Zipper
This tool makes the sticky lips or zipping setup easier. It uses wire deformers and blendShapes to attract the curve positions and do the job. It'll add a new mesh deformation transform, receiving the original mesh as a blendShape and applying the zipper setup to the final mesh.
* UI:
    - There are 3 loading buttons:
        + Original Model: it grabs the selected mesh as the model to be used to apply the setup.
        + First Curve: generated by selecting a desired first edge sequence (like upper lip edges).
        + Second Curve: generated by selecting a desired second edge sequence (like lower lip edges).
    - Options:
        + Curve direction: usually X to have left and right deformations.
        + Integrate with the dpAutoRigSystem checkbox: it will place all the created nodes in the correct groups.
    - Create Zipper: a button to run the script and create the setup using the loaded info.

![dpAR_Doc5_wiki_26_Tool_Zipper](https://github.com/user-attachments/assets/b5f221ec-93b0-407c-abf1-28ecbd6a9cd8)

> [!NOTE]
> We need to manually paint the wire deformer weights in the final mesh to achieve the results.

> [!CAUTION]
> This script isn't rebuildable yet, sorry. We are working to implement it in the Rebuilder. Please bear with us. Thanks.

> Tutorial: [Sticky Lips](https://youtu.be/AAMcb6vq9e4)\
> Doc5: [Zipper](https://youtu.be/5_9RL_NvM_A)






