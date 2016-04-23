_This was a tool that was actually created by [Benny Yang](https://www.orbolt.com/asset/Benny::UE4_velocitygridexporter). It'll take any Fluid, Particle, or Pyro simulation and generate a velocity field out of it._

_The output is an .fga file which I believe is a format that's only specific to Unreal Engine 4._

Documentation in-progress!

##Quick Links
* [Inputs](#inputs)
* [Parameters](#parameters)

##Inputs
1. DOP Network
    
    The only input this tool requires is a DOP network.

##Parameters
* FGA Path

    The output path for the .fga file.
* Simulation Type

    The type of simulation that needs to be processed.
* Voxel Size

    This is the final voxel size of the grid in the file.
* Single Frame

    Export the current frame?
* Frame Range

    This allows for the ability to render multiple frames to create a velocity field animation. As far as I know, Unreal Engine 4 doesn't allow for multiple frames to be processed. Need to check on that.

More information about this will come in the future!