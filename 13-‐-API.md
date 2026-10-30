# API - Application Programming Interface

We have a practical Python API to use the dpAutoRigSystem since version 6.\
Here we have some useful commands to use:

---
### Import library

``` python
import dpAutoRigSystem
from dpAutoRigSystem.core import main
```

---
### Create an instance

``` python
ar = main.Start()
```
*Arguments:*
> * **dev**: bool = start the instance in developping mode. False by default.
> * **intro**: bool = show the loading window. False by default.

---
### Start the UI

``` python
ar.ui()
```
> [!NOTE]
> We don't need to start the user interface to use the API

---
## API

### Copy Skin
Copy the skinning from the source to the destination list.
``` python
ar.api.copy_skin()
```
*Arguments:*
> * **source**: str = the transform node with the original skinCluster to copy the skin weights from.
> * **destination**: list = a list of the destination transform nodes to receive the skin weights from the original source given.

---
### Curve
Creates a NURBS curve to be used as a controller.\
Returns the created curve transform.
``` python
ar.api.curve()
```
*Arguments:*
> * **name**: str = The name of the desired curve to create. See: [Controllers - Curves](https://github.com/nilouco/dpAutoRigSystem/wiki/05-%E2%80%90-Controllers#curves) page.
> * **ui**: bool = Disable the ui during the curve creation. False by default.

---
### Guide
Creates a standard guide.\
Returns a list with the guide module instance and the guide base.
``` python
ar.api.guide()
```
*Arguments:*
> * **module**: str = name of the standard module to create a guide.
> * **name**: str = the custom user guide name. None by default.
> * **t**: tuple = initial translate values. (0, 0, 0) by default.
> * **r**: tuple = initial rotate values. (0, 0, 0) by default.
> * **s**: tuple = initial scala values. (1, 1, 1) by default.
> * **size**: float = the size of the guide. 1 by default.
> * **radius**: float = the controller radius value of the guide. 2 by default.
> * **end**: float = the distance of the end locator. 1.3 by default.
> * **mirror**: str = the mirror value ['off', 'X', 'Y', 'Z', 'XY', 'XZ', 'YZ', 'XYZ']. None ('off') by default.
> * **flip**: bool = the flip attribute value when creating the mirror. True by default.
> * **deformed**: int = the deformerdBy attribute when composing with a HeadDeformer ['0 - None', '1 - Head Deformer', '2 - Jaw Deformer', '3 - Head and Jaw Deformers']. 0 by default.
> * **ind_skin**: bool = indirect skinning attribute if we are creating a Single module guide. False by default.
> * **annot**: bool = annotation display. True by default.
> * **parent**: str = the desired parent node transform to the created guide. None by default.
> * **progress**: bool = start or not the progress window. False by default.

> [!TIP]
> We can call this command with just the module name string as an argument.\
> *Example:*\
> `fk = ar.api.guide('FkLine')[0]`\
> `fk.change_joint_number(3)`

---
### Publish
Start the publisher to validate and save a published rig version.
``` python
ar.api.publish()
```
*Arguments:*
> * **comments**: str = the comments to add when publishing the rig. "API" by default.

---
### Publish Batch
Start the publisher to batch the given assets.
``` python
ar.api.publish_batch()
```
*Arguments:*
> * **assets**: list = a list of the asset names to publish in batch.
> * **comments**: str = the comments to add to each asset when publishing the rig. "Batch - API" by default.

---
### Rebuild
Gets and returns the rebuild module instance.
``` python
ar.api.rebuild()
```
*Arguments:*
> * **name**:  = the name of the rebuild module to return its instance.

---
### Rebuilder Rebuild
Run the rebuilder to import the asset data.
``` python
ar.api.rebuilder_rebuild()
```

---
### Rebuilder Split Data
Run the rebuilder to export the asset data.
``` python
ar.api.rebuilder_split_data()
```

---
### Rig All
Start building the current guides and create the composed rigging setup.
``` python
ar.api.rig_all()
```

---
### Skin It
Work with the bind skin.
``` python
ar.api.skin_it()
```
*Arguments:*
> * **geos**: list = a list of geometries to be deformed.
> * **joints**: list = a list of the influences
> * **mode**: str = the process to run: ["Add", "Remove", None]. If None or anything else if not Add or Remove, it'll create a new skinCluster node. None by default.

---
### Template
Import a template blueprint creating the predefined guides.
``` python
ar.api.template()
```
*Arguments:*
> * **name**: str = the name of the composed guides blueprint to build.

---
### Tool
Gets and returns the built tool instance.
``` python
ar.api.tool()
```
*Arguments:*
> * **name**: str = the tool name.

> [!TIP]
> We can call the instance methods to execute processes.\
> *Example:*\
> `mocap = ar.api.tool('MotionCapture')`\
> `mocap.prepare_t_pose()`\
> `mocap.hik_retarget()`

---
### Validate
Gets and returns the validate module instance.
``` python
ar.api.validate()
```
*Arguments:*
> * **name**: str = the name of the returned validate module.

---
### Validate Checked
Run the currently checked validate modules.
``` python
ar.api.validate_checked()
```
*Arguments:*
> * **verify**: bool = checks the validates. If verify is False, then it'll run in fix mode. True by default.
