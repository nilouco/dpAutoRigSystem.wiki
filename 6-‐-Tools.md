In the Tools tab, we can find useful tools to help the rigging process.

##### ![CopyPasteAttr](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_copyPasteAttr.png) Copy Paste Attribute
It lets us easily transfer attribute values from the source item (the first selected node) to the destination items (the second and beyond selected nodes).
* UI:
    - Copy Attributes: it'll grab the selected channel box attributes, or all displayed attributes if no attribute is currently selected. It stores the values in the memory.
    - Paste Attributes: it just pastes the stored values to the selected nodes' attributes.
    - Copy and Paste Attributes: it does the copy and paste buttons together.

![dpAR_Doc5_wiki_04_Tool_CopyPasteAttr](https://github.com/user-attachments/assets/30adeabc-4e81-4da0-a665-d89601e05c6e)
> Doc5 - Copy Paste Attributes: https://youtu.be/M8Md1ra4H7U

##### ![CorrectionManager](https://github.com/nilouco/dpAutoRigSystem/blob/master/dpAutoRigSystem/Icons/dp_correctionManager.png) Correction Manager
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







