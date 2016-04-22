_This tool takes any SOP node, creates a subnet (/obj/FBX_EXPORT) containing a skeleton with a bone generated per point, and then keyframes their positions based on animated geometry. Typical usage: Cloth sequences._

##Quick Links
* [Pre-Flight](#pre-flight)
* [Using this tool](#using-this-tool)
* [Technical Information](#technicalinformation)
* [Limits](#limits)

##Pre-Flight
This tool is quite simple to get going. There are only a couple things you need to know:

* The timeline is set to the range you intend to export. If your timeline is set to 1-240, this tool will generate 240 keyframes from 1-240.
* The animation is created at the SOP level or imported back into the SOP level (ex. fetched geometry from a DOP simulation).

##Using this tool

1. Select the **SOP node** for processing.
2. Click the tool's button!
3. Export the resulting /obj/FBX_EXPORT subnet (might have a number appended if one exists) to an FBX file.

##Technical Information
This tool works by running the following steps:

1. Find all the points of the SOP geometry.
2. Generate a subnet to contain all the new nodes (/obj/FBX_RESULT).
3. Generate a bone per point in the subnet.
4. Animate the position of the bones according to the point's position change.
5. Duplicate the mesh into the subnet.
6. Skin the mesh by assigning each point a skin weight of 1 according to its respective bone.

##Limits
There is a **Keyframe Reducer** function included in the package that optimizes for the most part. It simply culls keyframes that haven't really changed a whole lot depending on a predetermined threshold. It could use some work to optimize this tool better.