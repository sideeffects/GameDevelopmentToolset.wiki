_This tool takes a series of nodes that have too many keyframes and optimizes them._

_In its current state, this tool goes through each node for the entire timeline and compares the selected parameters. It compares the current vs the next frame to see if the value has changed. If the difference is less than the tolerance, the keyframe is removed._

##Quick Links
* [Using this tool](#using-this-tool)
* [Technical Information](#technicalinformation)

##Using this tool
1. Select the node or nodes you wish to process.
2. Click the tool!

##Technical Information
This tool is currently as-is in its current state. Right now, it goes through each node, finds all the parameters, and then processes _every_ parameter _every_ frame. However, the function could be called to only process parameters of interest:

Inside **RealTimeVFXToolset.py**:

    def keyframeReducer(nodes,
        parms = [],
        startFrame = int(hou.expandString('$RFSTART')),
        endFrame = int(hou.expandString('$RFEND')),
        tolerance = 0.0001):

All you would need to do is run something like:

    RealTimeVFXToolset.keyframeReducer(hou.selectedNodes(),
        ['tx', 'ty', 'tz'],
        10,
        20,
        tolerance = 0.00015)

Then that will check **only** for the `'tx', 'ty', 'tz'` parameters between frames 10 and 20. If the difference between the current and previous frame is less than the tolerance, then the keyframe is removed. This process would be done for **all selected nodes**.

This tool could really use a UI to give it a little more artist control.