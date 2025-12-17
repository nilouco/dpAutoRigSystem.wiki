In the Rebuilder tab, we can find powerful modules to recreate the rig. The concept is about how to export and import the rigging processes data. To do this, we separated the rigging construction into some steps. Each module has specific tasks to work on a defined step, using the exported data. So, the idea is to export the rig setup and get the same rig result when all the modules finish their import processes. 

![dpAR_Doc5_wiki_06_Rebuilder_Tab](https://github.com/user-attachments/assets/9e096fd7-1124-4aa9-b361-4f59fb023568)

* UI:
    - Split Data: button to call the export action for all the selected modules sequentially.
    - Rebuild: button to call the import action for all the selected modules sequentially.
# Asset
* First, we need to define the asset in our pipeline. When we load the asset correctly, the script will fill the Asset text field with the asset name.
* The system will use a `dpData` subfolder in the same Maya scene file directory.
* We have some UI buttons to make the asset management easy:
    - Save Version: allows us to save the asset in a new version following the naming convention.\
![dpAR_Doc5_wiki_28_Rebuilder_SaveVersion](https://github.com/user-attachments/assets/cb0b7260-2908-4e7f-86ce-14308baed21f)
    - Load: lets us choose the asset to open the Maya scene file in the current project.\
![dpAR_Doc5_wiki_29_Rebuilder_Load](https://github.com/user-attachments/assets/08fa9d3d-86fb-4f51-a6bf-91d3ab024dbd)
    - New: it has a window to help us create a new asset from the current Maya scene.\
![dpAR_Doc5_wiki_30_Rebuilder_New](https://github.com/user-attachments/assets/a5c1afbd-6c6e-4e95-b928-0f5f957d7f82)
    - Open Folder: starts the file explorer where the current Maya scene is.
    - Replace dpData: it's useful when we want to transfer the exported data from another asset, copying the selected info to the current asset's dpData folder.

# Processes IO

## Start
### ![NewSceneIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_newSceneIO.png) New Scene
* This module will create a new blank scene with the same current asset context.
---
## Source
### ![ModelIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_modelIO.png) Model
It exports and imports an Alembic[^1] file with the model meshes used in the rig.
* Format: Alembic - abc
---
### ![CheckinIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_checkinIO.png) Checkin
This module won't export anything; it just runs when rebuilding the asset and calls these checkin validators:
* dpUnlockNormals
* dpSoftenEdges
* dpFreezeTransform
* dpGeometryHistory
---
### ![SupportNodeIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_supportNodeIO.png) Support Node
It exports and imports an Alembic[^1] file with the meshes in these groups:
* Support_Grp
* BlendShapes_Grp
* WIP_Grp
* FX_Grp
- Format: Alembic - abc
---
### ![BlendShapeIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_blendShapeIO.png) BlendShape
It works with blendShape nodes and targets.
* Format: 
    - Alembic - abc
    - Shape - shp
    - JavaScript Object Notation - json
---
### ![ShaderIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_shaderIO.png) Shader
It exports all material shaders in the scene. It can bring some false errors when importing all the shaders if there are some of them without any assigned mesh.
* Format: JavaScript Object Notation - json
---
## Setup
### ![GuideIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_guideIO.png) Guide
This rebuilder module is essential to recreate the dpAutoRigSystem guides. It instantiates them, parents, and sets their attribute values. It's a handy process to review and do some guide retakes if we want.
* Format: JavaScript Object Notation - json
---
### ![RigItIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_rigItIO.png) Rig It
* This module will just call the green RIG button in the Rigging tab to build all the integrated guides together.
---
### ![RivetIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_rivetIO.png) Rivet
It works with the rivet setup. The idea is to be able to export their data and import it instancing the rivet module.
* Format: JavaScript Object Notation - json
---
### ![ParentingIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_parentingIO.png) Parenting
It maps the parenting hierarchy of nodes in the setup. It saves the information to compare when the rig is rebuilt.
* Format: JavaScript Object Notation - json
---
## Deforming
### ![SkinningIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_skinningIO.png) Skinning
This module is designed to create a dictionary with all the skinCluster information. That includes their names, influenced objects, settings and weights.
* Format: JavaScript Object Notation - json
---
### ![DeformationIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_deformationIO.png) Deformation
It works with the deformers applied in the meshes and setup of the rig. These are the Maya deformers supported at the moment:
* Cluster
* DeltaMush
* Tension
* Solidify
* FFD
* ProximityWrap
* ShrinkWrap
* Morph
* Wire
* Sculpt
* TextureDeformer
* Jiggle
* DeformBend
* DeformFlare
* DefomrSine
* DeformSquash
* DeformTwist
* DeformWave
- Format: JavaScript Object Notation - json
---
### ![ComponentTagIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_componentTagIO.png) ComponentTag
This module works by recreating the Maya ComponentTag info if the setup uses the deformers that way. Usually, we use deformer sets instead, so we need to know more about the ComponentTag properties to be able to redo all the attribute connections and values to be sure that everything is working well as expected.
* Format: JavaScript Object Notation - json
---
### ![InputOrderIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_inputOrderIO.png) Input Order
It will get all the deformed meshes and list the order of their deformers. It's useful to apply the deformation reordering and to make sure the rigging will work well.
* Format: JavaScript Object Notation - json
---
## Custom
### ![RenameIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_renameIO.png) Rename
This module verifies if all nodes have the same name and hierarchy as the exported data. It uses the dpID as the main registry of the information.
* Format: JavaScript Object Notation - json
---
### ![TransformationIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_transformationIO.png) Transformation
It will check if there are any transformations that we need to apply to the transforms when rebuilding a rig setup.
* Format: JavaScript Object Notation - json
---
### ![ControlShapeIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_controlShapeIO.png) Controller Shape
This module will grab all the controller shapes and store them in an exported scene. This scene will be referenced when importing the shapes.
* Format: Maya ASCII - ma
---
### ![AttributeIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_attributeIO.png) Attribute
It checks if the rebuilt nodes have all the old attributes as they had before. Otherwise, it'll recreate these missing attributes.
* Format: JavaScript Object Notation - json
---
### ![ConstraintIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_constraintIO.png) Constraint
It finds non automatically created constraints by the system and maps them to be recreated when rebuilding. These are the constraint types we support at the moment:
* parentConstraint
* pointConstraint
* orientConstraint
* scaleConstraint
* aimConstraint
* pointOnPolyConstraint
* geometryConstraint
* normalConstraint
* poleVectorConstraint
* tangentConstraint
- Format: JavaScript Object Notation - json
---
### ![UtilityIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_utilityIO.png) Utility
This module works with the recreation of the utility nodes if they weren't created automatically by the system. These node types are supported by the code at the moment:
* blendColors
* blendWeighted
* choice
* chooser
* clamp
* condition
* multiplyDivide
* plusMinusAverage
* remapValue
* reverse
- Format: JavaScript Object Notation - json
---
### ![DrivenKeyIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_drivenKeyIO.png) Driven Key
Usually, we don't use setDrivenKeys in our setup, but we support it in custom rigs.
* Format: JavaScript Object Notation - json
---
### ![OffsetMatrixIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_offsetMatrixIO.png) Offset Matrix
This module exports and imports the offset matrix connections of the setup. If we don't have any custom setup done, don't worry, it usually will refer to the ik end effector ones, by default.
* Format: JavaScript Object Notation - json
---
### ![ConnectionIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_connectionIO.png) Connection
It checks the nodes' connections in the rig setup to make sure all the connections are done when rebuilding the assets. It's better to run it after the AttributeIO module, because that module will recreate the missing attributes if needed.
* Format: JavaScript Object Notation - json
---
### ![CalibrationIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_calibrationIO.png) Calibration
It calibrates the rebuilt rig with the right commands to make sure everything is called in the right way to do well all the necessary tasks.
* Format: JavaScript Object Notation - json
---
### ![VisibilityIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_visibilityIO.png) Visibility
It makes sure we have the same visibility status for all the nodes after rebuilding the rig.
* Format: JavaScript Object Notation - json
---
### ![ChannelIO](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_channelIO.png) Channel
This module collects, stores, and rebuilds the ChannelBox attribute status for all the nodes. This is the information that it works on the transform attributes:
* Locked
* Keyable
* ChannelBox
- Format: JavaScript Object Notation - json
---
> [!CAUTION]
> ![xDelete](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_xDelete.png) We can delete the exported data by clicking on this icon. But pay attention, because it isn't undoable.
---
[^1]: [Alembic](https://www.alembic.io/)