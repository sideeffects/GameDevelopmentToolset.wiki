_This tool takes packed geometry at the SOP level and creates a subnet (/obj/FBX_EXPORT) containing all the individual pieces. Typical usage: prefracturing meshes for APEX Destruction._

##Quick Links
* [Pre-Flight](#pre-flight)
* [Packing Manually](#packing-manually)
* [Using this tool](#using-this-tool)
* [Technical Information](#technicalinformation)

##Pre-Flight
There are a couple things that need to be checked before using this tool.

* It’s assumed the fracture pipeline was geared towards objects that were previously created either in Houdini or imported from another package. For example: the art director would like a wall to break in a level that already exists in-engine.

* All transform modifications are kept to a minimum. Ideally the transforms in the simulation and at the geometry level are 1:1. Otherwise the tool might result in the fracture pieces not lining up properly. Commonly, the pieces will be rotated in odd ways.

##Packing Manually
This pertains to custom pipelines where the packing is handled manually.

* If packing the object manually, the @name attribute must be incremental (ex. piece0, piece1, piece2, etc). However, the prefix can be any text as long as it doesn’t contain numbers.

* If using mulitple packed objects, each packed set should use the above naming starting at 0.

##Using this tool
1. Select the **SOP** nodes in your SOP Network for processing (after using the assemble SOP to pack the geometry).
2. Click the tool’s button!
3. Export the resulting /obj/FBX_EXPORT subnet (might have a number appended if one exists) to an FBX file.

##Technical Information
The issue with exporting to FBX in Houdini is that the nodes need to be arranged in a particular manner that the game engine can properly read. In order for this tool to be successful, the following process needed to be followed:

1. Find the original packed geometry.
    We use this to determine the number of pieces and their starting positions.
2. Add an unpack node to the end and lock it.
    Locking it prevents some odd transform issues.

For all pieces in the original packed geometry:
3. Generate a subnet to contain our generated nodes.
4. Generate a geometry node with an object merge node inside for every piece inside the subnet.
5. Point the object merge node to the unpack node.
6. Select the piece that should be displayed in that geometry node.

Essentially, this is just a simplified version of the [[Fracture Animation Export]] tool.