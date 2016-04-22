_This tool takes any animated mesh at the SOP level, and generates a texture storing its animation data. This node will record the local offset so the mesh can be placed anywhere._

_This tool was designed to work in conjunction with the Vertex Animation Normal. See the Vertex Animation Sample to see how the mesh UVs need to be processed!_

##Quick Links
* [Pre-Flight](#pre-flight)
* [Using this tool](#using-this-tool)
* [Parameters](#parameters)
* [Technical Information](#technicalinformation)

##Pre-Flight
There are a couple tips to working with this tool.

* This tool will cook with every adjustment. Therefore it might not be a bad idea to have another node displayed before displaying this node.

* Make sure your mesh has 8192 points or less. According to the Unreal Engine documentation, the engine only supports 8192 pixels. While it does have DirectX 12 capability, consoles still only support 8192 pixels.

* Make sure your timeline has 8192 frames or less.

* Make sure you render this image out to EXR. There will be negative pixel values and other standard formats will set those to 0

##Using this tool
1. Select the SOP node you want to process.
2. Set the number of needed frames.
3. Set this node to display (if it isn't displayed already).

##Parameters
* Target Geometry

    This should be a SOP node with animated vertices.
* Initial Frame

    This is the initial frame of the sequence.
* Final Frame

    This is the final frame of the sequence.
* Frame Step

    Not implemented.

##Technical Information
The texture itself is very simple.

* Row: Each row is a frame. The frame order goes from top to bottom.
* Columns: Each column is a vertex. The vertex order goes from left to right.
* Colors: Each color corresponds to that vertex’s current normal.