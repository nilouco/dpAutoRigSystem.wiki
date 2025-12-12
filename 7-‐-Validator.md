In the Validator tab, we find many modules to help us with sanitizing diagnostics and fixing issues. The concept is to identify potential problems and try to automatically solve them. Also, we can see these modules as helpers to review our rig and make sure that everything is working well as expected.

Each module has 2 buttons to do these actions:
* Verify
* Fix

They become green if everything works well in the checking or fixing.
If they change the color to yellow or red, they need our attention for some issue results, or found errors.

The system shows us a log window with the result and prints it in the Script Editor as well.

# Checkin
These validators are designed to verify and fix the modeling before starting the rigging.

## ![VaccineCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_vaccineCleaner.png) Vaccine Cleaner
This validator will disinfect the vaccine virus. Once you open an infected Maya file, you start getting this kind of message, and spread it to other computers when sharing the file:

![dpAR_Doc5_wiki_31_Validator_Checkin_VaccineCleaner](https://github.com/user-attachments/assets/efb26bc9-8f5e-47e1-8b7f-08c4fba0c748)

* Verify: If there are malicious script nodes in the scene, like:
    - vaccine_gene
    - breed_gene
* Fix: Delete the infected nodes.
> [!WARNING]
> * It won't delete these files:
>    - `../maya/scripts/userSetup.py`
>    - `../maya/scripts/vaccine.py`
> * You must delete them manually, please.

> Tutorial: [Cleanup Vaccine Chines](https://youtu.be/NsIxu_oJS1g)\
> Doc5: [Vaccine Cleaner](https://youtu.be/ZgS6UF2Wxds)

## ![ImportReference](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_importReference.png) Import Referenced File
* Verify: If there are referenced files in the scene
* Fix: It just imports them if they exist.
> Doc5: [Import Reference](https://youtu.be/7Ny1Bh5wquM)

## ![NamespaceCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_namespaceCleaner.png) Namespace Cleaner
* Verify: It checks if there are namespaces in the scene.
* Fix: Remove them.
>[!NOTE]
> It won't delete the namespaces of the guides (including `__`) because the script needs them to load the modules correctly.

> Doc5: [Namespace Cleaner](https://youtu.be/t1bo_KXpejM)

## ![UnlockInitialShadingGroup](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_unlockInitialShadingGroup.png) Unlock InitialShadingGroup
An issue may happen when we get a file with a locked initialShadingGroup node. The problem is that when we try to create a new geometry, it doesn't come with an assigned shading... so it looks invisible in the viewport. Yes, it isn't advantageous to us! This validator uses these commands to check and fix the issue:
* Verify: `maya.cmds.lockNode("initialShadingGroup", query=True, lockUnpublished=True)`
* Fix: `maya.cmds.lockNode("initialShadingGroup", lock=False, lockUnpublished=False)`
> Doc5: [Unlock InitialShadingGroup](https://youtu.be/FXr0GFL5vRE)

## ![ShowBPCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_showBPCleaner.png) ShowBP Cleaner
* Verify: It detects the `ShowBP` script node from the current Maya scene. 
* Fix: Delete the found `ShowBP` script nodes.

That disturbing script node opens the BlendShape window many times when we load the file.

![dpAR_Doc5_wiki_32_Validator_Checkin_ShowBPCleaner](https://github.com/user-attachments/assets/1d83a593-acb6-44a5-98ea-ee6153ac9156)
> Doc5: [ShowBP Cleaner](https://youtu.be/nqUue6fYyyk)

## ![DuplicatedName](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_duplicatedName.png) Duplicated Name
Some tools work better if we have only unique names for the nodes, so it's recommended to avoid duplicate names, please.
* Verify: It's a handy script to find non-unique name nodes in the scene.
* Fix: It will just add a number as a suffix to the found nodes. So, it won't do a great renaming job, sorry.
> Doc5: [Duplicated Name](https://youtu.be/2DVKZ_Nr9wU)

## ![ParentedGeometry](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_parentedGeometry.png) Parented Geometry
We should avoid geometry parenting between meshes in Maya. Especially if we want to render the geometries properly, because it can bring some trouble to the rendering process.
* Verify: It checks if there are child meshes of another mesh.
* Fix: Parent the issue children on the uncle position of their parents.
> Doc5: [Parented Geometry](https://youtu.be/KhnQjNcWCk0)

## ![OneVertex](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_oneVertex.png) One Vertex
* Verify: This validator checks the mesh topology to find a non-manifold one vertex.[^1]
* Fix: It can't fix the issue automatically, because we see a separate mesh method as a brutal force to solve this situation, sorry.

![dpAR_Doc5_wiki_33_Validator_Checkin_OneVertex](https://github.com/user-attachments/assets/66c2f5a4-8e64-48cb-889b-9af753d7a630)
> Doc5: [One Vertex](https://youtu.be/vjWD-Cr8gUA)

## ![TFaceCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_tFaceCleaner.png) T Face Cleaner
* Verify: If there are T-Face non-manifold edges in the meshes' topology in the scene.[^1]
* Fix: It can't fix the issue automatically, because we see a separate mesh method as a brutal force to solve this situation, sorry.

![dpAR_Doc5_wiki_34_Validator_Checkin_TFaceCleaner](https://github.com/user-attachments/assets/1baeedcd-786d-4f32-9bc1-e4c3b64bbfb6)
> Doc5: [T Face Cleaner](https://youtu.be/iQ1XdtrW8RA)

## ![LaminaFaceCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_laminaFaceCleaner.png) Lamina Face Cleaner
* Verify: This validator checks if the mesh topology has some lamina faces, which means it has 2 faces sharing the same edges.[^1]
* Fix: It can't fix the issue automatically, because we see a delete mesh face method as a brutal force to solve this situation, sorry.
> Doc5: [Lamina Face Cleaner](https://youtu.be/o3JoE8JtWUI)

## ![NonManifoldCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_nonManifoldCleaner.png) NonManifold Cleaner
Non-manifold means the mesh topologies that won't be possible to unfold as a 2D map when working on the UVs.
* Verify: It finds non-manifold meshes in the scene.
* Fix: It will run the Maya cleanup tool to remove the non-manifold issues.
> Doc5: [NonManifold Cleaner](https://youtu.be/iycki_q4Les)

## ![NonQuadFace](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_nonQuadFace.png) Non Quad Face
* Verify: It finds triangles or polyfaces in the mesh topology that aren't quads.[^1]
* Fix: It won't fix automatically because it depends on a human choice.
> Doc5: [Non Quad Face](https://youtu.be/ao5kxLu7ih8)

## ![BorderGap](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_borderGap.png) Border Gap
* Verify: It will find holes in the polygon mesh and also the border edges.[^1]
* Fix: It won't fix automatically because it depends on a human choice. Usually, it's desired in many prop models. It can also happen for the inner eyelids or inside of the mouth. So, we don't think it's something to change in the modeling, but we can advise the user about this situation.
> Doc5: [Border Gap](https://youtu.be/nA4WZpRlDvg)

## ![RemainingVertexCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_remainingVertexCleaner.png) Remaining Vertex Cleaner
* Verify: This validator will check the mesh topologies to find a vertex connected to only 2 edges and not on a border. Sometimes, it happens when we delete a couple of edges and forget to delete the vertices too.[^1]
* Fix: It just deletes those vertices.

![dpAR_Doc5_wiki_35_Validator_Checkin_RemaininVertex](https://github.com/user-attachments/assets/27494430-6609-47e2-b3b5-bb82ad84e48c)
> Doc5: [Remaining Vertex Cleaner](https://youtu.be/ghvmqFUnQIo)

## ![ColorPerVertexCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_colorPerVertexCleaner.png) ColorPerVertex clener
* Verify: It checks if there colorPerVertex in some mesh in the scene.
* Fix: It removes all found colorPerVertex nodes.

![dpAR_Doc5_wiki_36_Validator_Checkin_ColorPerVertex](https://github.com/user-attachments/assets/6e364fd0-0d4b-4e5e-89e0-7da7c4c90e20)
> Doc5: [ColorPerVertex Cleaner](https://youtu.be/oLd-MC3lJ3A)

## ![UnlockNormals](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_unlockNormals.png) Unlock Normals
This validator is great for avoiding some black regions on the deformed meshes during the animation.
* Verify: It checks if there are meshes with locked normals.
* Fix: Unlock the normals.

> Doc5: [Unlock Normals](https://youtu.be/S_2VE8wYBcM)

## ![InvertedNormals](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_invertedNormals.png) Inverted Normals
* Verify: It checks if there are face normals in opposite directions from others.
* Fix: It calculates the number of normals in one direction and another. It'll consider the side with more normals as the correct side. Then, it will reverse those inverted normals.
> Doc5: [Inverted Normals](https://youtu.be/w1P2cn5aGn0)

## ![SoftenEdges](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_softenEdges.png) Soften Edges
* Verify: It will check if there are hard edges in the meshes.
* Fix: It just applies a soften edges command on the meshes to make them smoother in the viewport.

![dpAR_Doc5_wiki_37_Validator_Checkin_SoftenEdges](https://github.com/user-attachments/assets/9d2ea705-f79e-4863-a1ca-2e1dd133f77c)
> Doc5: [Soften Edges](https://youtu.be/ySo7Lttkfko)

## ![OverrideCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_overrideCleaner.png) Override Cleaner
* Verify: It checks if there is any active enableOverride attribute in the model scene.
* Fix: It'll just disable them if they exist.
> Doc5: [Override Cleaner](https://youtu.be/GGNcWvEwX3I)

## ![UnlockAttributes](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_unlockAttributes.png) Unlock Attributes
* Verify: This validator will verify if there is any transform node with locked attributes in the channel box [translate, rotate, scale].
* Fix: It'll unlock them for us.
> Doc5: [Unlock Attributes](https://youtu.be/LHIJawCUD0w)

## ![FreezeTransform](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_freezeTransform.png) Freeze Transform
* Verify: It finds any non-default value in the transforms [translate, rotate, scale].
* Fix: Applies a FreezeTransformation Maya command.
> Doc5: [Freeze Transform](https://youtu.be/72ycj8u0onQ)

## ![GeometryHistory](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_geometryHistory.png) Geometry History
It's very important to validate this module before starting the rigging process.
* Verify: It checks if there is input history in the meshes.
* Fix: It'll remove all the input geometry history of the meshes.
> Doc5: [Geometry History](https://youtu.be/mtjaHMcxEmk)

---

# Checkout
These validators are designed to verify and fix the rig setup after it's done and ready to be published to animation.\
The main goal is to review the rig setup and compile it into a better animable rig, which means changing some things to have a lighter and faster rig to animate.

## ![CycleChecker](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_cycleChecker.png) Cycle checker
* Verify: 
* Fix: 
> Doc5: [Cycle Cheker](https://youtu.be/tJNZysAmC8E)

## ![BrokenRivets](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_brokenRivet.png) Broken Rivets
* Verify: 
* Fix: 
> Doc5: [Broken Rivets](https://youtu.be/5eV6Na5AY6Y)

## ![KeyframeCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_keyframeCleaner.png) Keyframe Cleaner
* Verify: 
* Fix: 
> Doc5: [Keyframe Cleaner](https://youtu.be/zQVbbnNtj3Q)

## ![NgSkinToolsCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_ngskintoolsCleaner.png) NgSkinTools Cleaner
* Verify: 
* Fix: 
> Doc5: [NgSkinTools Cleaner](https://youtu.be/oj2GVtJe6iA)

## ![BrokenNetworkCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_brokenNetCleaner.png) Broken Network Cleaner
* Verify: 
* Fix: 
> Doc5: [Broken Network Cleaner](https://youtu.be/Sl-9TVjxYmA)

## ![ColorSetCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_colorSetCleaner.png) ColorSet Cleaner
* Verify: 
* Fix: 
> Doc5: [ColorSet Cleaner](https://youtu.be/dCgfiMrN0a0)

## ![HideDataGrp](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_hideDataGrp.png) Hide Data_Grp
* Verify: 
* Fix: 
> Doc5: [Hide DataGrp](https://youtu.be/Ctf0qY_cCOc)

## ![OutlinerCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_outlinerCleaner.png) Outliner Cleaner
* Verify: 
* Fix: 
> Doc5: [Outliner Cleaner](https://youtu.be/bkgzLSU6GLM)

## ![SideCalibration](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_sideCalibration.png) Side Calibration
* Verify: 
* Fix: 
> Doc5: [Side Calibration](https://youtu.be/EeYf61s6sWg)

## ![BlendShapeTargetCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_targetCleaner.png) BlendShape Target Cleaner
* Verify: 
* Fix: 
> Doc5: [BlendShape Target Cleaner](https://youtu.be/5Y8Y4jz5nDY)

## ![UnknownNodesCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_unknownNodesCleaner.png) Unknown Nodes Cleaner
* Verify: 
* Fix: 
> Doc5: [Unknown Nodes Cleaner](https://youtu.be/jhv2CobsLuI)

## ![UnusedNodeCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_unusedNodeCleaner.png) Unused Node Cleaner
* Verify: 
* Fix: 
> Doc5: [Unused Node Cleaner](https://youtu.be/TWY0vGYF32I)

## ![Prune Skin Weights](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_pruneSkinWeights.png) Prune Skin Weights
* Verify: 
* Fix: 
> Doc5: [Prune Skin Weights](https://youtu.be/SoGoPPKPxG4)

## ![UnusedSkinCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_unusedSkinCleaner.png) Unused Skin Cleaner
* Verify: 
* Fix: 
> Doc5: [Unused Skin Cleaner](https://youtu.be/2W-tc0XQMkg)

## ![EnvelopeChecker](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_envelopeChecker.png) Envelope Checker
* Verify: 
* Fix: 
> Doc5: [Envelope Checker](https://youtu.be/UdHJsqHsjic)

## ![ScalableDeformerChecker](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_scalableDeformerChecker.png) Scalable Deformer Checker
* Verify: 
* Fix: 
> Doc5: [Scalable Deformer Checker](https://youtu.be/4Ph23u2uPZQ)

## ![WIPCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_WIPCleaner.png) WIP Cleaner
* Verify: 
* Fix: 
> Doc5: [WIP Cleaner](https://youtu.be/Ns6khHxwLYs)

## ![ExitEditMode](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_exitEditMode.png) Exit Edit Mode
* Verify: 
* Fix: 
> Doc5: [Exit Edit Mode](https://youtu.be/7fl5CSQfpVg)

## ![HideCorrectives](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_hideCorrectives.png) Hide Correctives
* Verify: 
* Fix: 
> Doc5: [Hide Correctives](https://youtu.be/ODx3mqdGygA)

## ![ControllerTag](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_controllerTag.png) Controller Tag
* Verify: 
* Fix: 
> Doc5: [Controller Tag](https://youtu.be/QpMw5P_fwgE)

## ![ControlsHierarchy](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_controlsHierarchy.png) Controls Hierarchy
* Verify: 
* Fix: 
> Doc5: [Controls Hierarchy](https://youtu.be/IyfVGciEFF4)

## ![DisplayLayers](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_displayLyr.png) Display Layers
* Verify: 
* Fix: 
> Doc5: [Display Layers](https://youtu.be/Mhnh9GxE9HM)

## ![ResetPose](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_resetPose.png) Reset Pose
* Verify: 
* Fix: 
> Doc5: [Reset Pose](https://youtu.be/_ELUsGTf7Zs)

## ![JointEndCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_jointEndCleaner.png) Joint End Cleaner
* Verify: 
* Fix: 
> Doc5: [Joint End Cleaner](https://youtu.be/jrKyTe9LENo)

## ![TweakNodeCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_tweakNodeCleaner.png) Tweak Node Cleaner
* Verify: 
* Fix: 
> Doc5: [Tweak Node Cleaner](https://youtu.be/iNhh7-D2Sy4)

## ![RemapValue to SetRange](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_remapValueToSetRange.png) RemapValue to SetRange
* Verify: 
* Fix: 
> Doc5: [RemapValue to SetRange](https://youtu.be/P-xjTqRHuDk)

## ![HideAllJoints](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_hideAllJoints.png) Hide All Joints
* Verify: 
* Fix: 
> Doc5: [Hide All Joints](https://youtu.be/BLgrK1rAC9Q)

## ![PassthroughAttributes](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_passthroughAttributes.png) Passthrough Attributes
* Verify: 
* Fix: 
> Doc5: [Passthrough Attributes](https://youtu.be/8qKZ65nwKyI)

## ![ProxyCreator](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_proxyCreator.png) Proxy Creator
* Verify: 
* Fix: 
> Doc5: [Proxy Creator](https://youtu.be/erYFqMvjSWY)

## ![EmptyTransformCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_emptyTransformCleaner.png) Empty Transform Cleaner
* Verify: 
* Fix: 
> Doc5: [Empty Transform Cleaner](https://youtu.be/WDWmPG8xQAk)

## ![BindPoseCleaner](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_bindPoseCleaner.png) BindPose Cleaner
* Verify: 
* Fix: 
> Doc5: [BindPose Cleaner](https://youtu.be/ZgN_VCKhO5k)

## ![Cleanup](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_cleanup.png) Cleanup
* Verify: 
* Fix: 
> Doc5: [Cleanup](https://youtu.be/r2rjfbceHuU)

---

# AddOn
We can have some extra validator modules to do specific tasks for us. If you set a pipeline, you can have some addons for each studio or project, depending on each requirements. They will run before all other checkout modules.
* Folder: `dpAddOns` in the pipeline directory that contains the **dpPipelineInfo.json**

---

# Finishing
If we need to run some validator modules after all the processes, here's the place to add new validators that depend on the other modules being finished to work well.
* Folder: `dpFinishing` in the pipeline directory that contains the **dpPipelineInfo.json**

[^1]: The log gives us a Python command to easily select the issue; we can share it with modelers.