_This tool takes DOP RBD Packed Object nodes, creates a subnet (/obj/FBX_EXPORT) containing all the individual pieces, and then keyframes their positions based on the simulation. Typical usage: baked destruction sequences._

##Quick Links
* [Pre-Flight](#pre-flight)
* [Packing Manually](#packing-manually)
* [Using this tool](#using-this-tool)
* [Technical Information](#technicalinformation)

##Pre-Flight
There are a couple things that need to be checked before using this tool.

* It’s assumed the fracture pipeline was geared towards objects that were previously created either in Houdini or imported from another package. For example: the art director would like a wall to break in a level that already exists in-engine.

* All transform modifications are kept to a minimum. Ideally the transforms in the simulation and at the geometry level are 1:1. Otherwise the tool might result in the fracture pieces not lining up properly. Commonly, the pieces will be rotated in odd ways.

* The timeline is set to the range you intend to export. If your timeline is set from 1-240, this tool will generate 240 keyframes incrementing from 1-240. This is required to ensure accuracy in the resulting baked animation.

* Be sure to set the 'startframe' parameter to AnimationStart-1. Otherwise the first frame of the animation will be slightly off.

##Packing Manually
This pertains to custom pipelines where the packing is handled manually.

* If packing the object manually, the @name attribute must be incremental (ex. piece0, piece1, piece2, etc). However, the prefix can be any text as long as it doesn’t contain numbers.

* If using mulitple packed objects, each packed set should use the above naming starting at 0.

##Using this tool
1. Select the **RBD Packed Object** nodes in your DOP Network for processing.
2. Click the tool’s button!
3. Export the resulting /obj/FBX_EXPORT subnet (might have a number appended if one exists) to an FBX file.

##Technical Information
The issue with exporting to FBX in Houdini is that the nodes need to be arranged in a particular manner that the game engine can properly read. In order for this tool to be successful, the following process needed to be followed:

1. Find the original packed geometry.
    We use this to determine the number of pieces and their starting positions.
2. Find the simulation geometry.
    We use this to animate our pieces moving.
3. Add an unpack node to the end and lock it.
    Locking it prevents some odd transform issues.

For all pieces in the original packed geometry:
4. Generate a subnet to contain our generated nodes.
5. Generate a geometry node with an object merge node inside for every piece inside the subnet.
6. Point the object merge node to the unpack node.
7. Select the piece that should be displayed in that geometry node.
8. Custom math that finds the proper starting position.
    Since there is a discrepancy between the creation from and the actual start frame, there is some position offset. To remedy, we find the difference between the **rest** values of the two frames. Then we add that onto the initial positions of the pieces.

For the entire timeline (the animation part):
9. Set the new frame.
10. Create a new keyframe for the piece transforms.
11. Store the piece's position and rotation data from the simulation.
12. Set the keyframe with the new transform data.

The transform adjustment could probably use a little optimization work, but it seems to work well with current projects.