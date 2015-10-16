Here are some information about dpAutoRigSystem modules.

***

### Standard

##### ![](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_eyeLookAt.png) Eye Look At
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

