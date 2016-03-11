# Fracture Animation Export

This tool is designed for exporting a packed rigid body simulation as an FBX file. Typically, this is used for rigged animation sequences such as a building collapsing in a game engine. The general process looks like this:

1. Import model
2. Fracture the model
3. Import into a DOP network as a Packed Rigid Body Object via the RBD Fractured Object shelf tool
4. Use the Glue Adjacent shelf tool to glue various sections together to customize their break behaviours
5. Bake out the simulation
6. Select the Packed Rigid Body Object node
7. Activate the Fracture Rig shelf tool
8. Export the resulting /obj/FBX_RESULT node as an FBX file

From there, it's just a matter of importing into your engine of choice.

###Preflight
There are a couple things that need to be checked before using this tool:

* It’s assumed the fracture pipeline was geared towards objects that were previously created either in Houdini or imported from another package. For example: the art director would like a wall to break in a level that already exists in-engine.
* All transform modifications are kept to a minimum. Ideally the transforms in the simulation and at the geometry level are 1:1. Otherwise the tool might result in the fracture pieces not lining up properly. Commonly, the pieces will be rotated in odd ways.
* The timeline is set to the range you intend to export. If your timeline is set from 1-240, this tool will generate 240 keyframes incrementing from 1-240. This is required to ensure accuracy in the resulting baked animation.
* Be sure to set the 'startframe' parameter to AnimationStart-1. Otherwise the first frame of the animation will be slightly off.

###Packing Manually
This pertains to custom pipelines where the packing is handled manually and not via shelf tools:

* The @name attribute must be incremental (ex. piece0, piece1, piece2, etc). However, the prefix can be any text as long as it doesn’t contain numbers. This tool is dependent on the @name attribute!
* If using mulitple packed objects, each packed set should use the above naming starting at 0.

* Fracture Static Export

This tool takes packed geometry at the SOP level and creates a subnet (/obj/FBX_EXPORT) containing all the individual pieces. Typical usage: prefracturing meshes for APEX Destruction.

NOTE:
 This tool was designed to be the very last thing done before exporting to FBX! It was also designed around the idea that the artists have already created the environment and the transforms have no modifications. Before moving forward, please review the Preflight section below.

###Preflight
There are a couple things that need to be checked before using this tool.

* It's assumed the fracture pipeline was geared towards objects that were previously created either in Houdini or imported from another package. For example: the art director would like a wall to break in a level that already exists in-engine.
* All transform modifications are kept to a minimum. Ideally the transforms in the simulation and at the geometry level are 1:1. Otherwise the tool might result in the fracture pieces not lining up properly. Commonly, the pieces will be rotated in odd ways.

###Packing Manually
This pertains to custom pipelines where the packing is handled manually.

* If packing the object manually, the @name attribute must be incremental (ex. piece0, piece1, piece2, etc). However, the prefix can be any text as long as it doesn't contain numbers.
* If using mulitple packed objects, each packed set should use the above naming starting at 0.

###Using this tool
1. Select the SOP nodes in your SOP Network for processing (after using the assemble SOP to pack the geometry).
2. Click the tool's button!
3. Export the resulting /obj/FBX_EXPORT subnet (might have a number appended if one exists) to an FBX file

# Fracture Static Export
"""This tool takes packed geometry at the SOP level and creates a subnet (/obj/FBX_EXPORT) containing all the individual pieces. Typical usage: prefracturing meshes for APEX Destruction."""

NOTE:
 This tool was designed to be the very last thing done before exporting to FBX! It was also designed around the idea that the artists have already created the environment and the transforms have no modifications. Before moving forward, please review the Preflight section below.

### Preflight
There are a couple things that need to be checked before using this tool.

* It's assumed the fracture pipeline was geared towards objects that were previously created either in Houdini or imported from another package. For example: the art director would like a wall to break in a level that already exists in-engine.
* All transform modifications are kept to a minimum. Ideally the transforms in the simulation and at the geometry level are 1:1. Otherwise the tool might result in the fracture pieces not lining up properly. Commonly, the pieces will be rotated in odd ways.

### Packing Manually
This pertains to custom pipelines where the packing is handled manually.

* If packing the object manually, the @name attribute must be incremental (ex. piece0, piece1, piece2, etc). However, the prefix can be any text as long as it doesn't contain numbers.
* If using mulitple packed objects, each packed set should use the above naming starting at 0.

### Using this tool
1. Select the SOP nodes in your SOP Network for processing (after using the assemble SOP to pack the geometry).
2. Click the tool's button!
3. Export the resulting /obj/FBX_EXPORT subnet (might have a number appended if one exists) to an FBX file.