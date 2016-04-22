This tool is designed to go through every pixel and normalize the RGB channels. The primary usage is for handling images with deep data. An example would be rendering the velocity field of a simulation.

##Quick Links
* [Inputs](#inputs)
* [Outputs](#outputs)
* [Parameters](#parameters)
* [Technical Information](#technicalinformation)
* [Limits](#limits)

##Inputs
1. Image
    
    This is the image you want to process.

##Outputs
1. Normalized Image

    The resulting image will have all the RGB values of the pixels shifted into 0-1 space.

##Parameters
* Premultiplied Alpha

    This parameter allows for the alpha channel to be used as a mask. Otherwise, all the empty space will also be processed.

##Technical Information
This is using a standard normalizing algorithm.

`Result = (initialValue + minValue) / maxValue`