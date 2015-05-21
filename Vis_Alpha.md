# Alpha View

This tool can be accessed in most data- windows by bringing up the context
menu (right-click) and select the view/Alpha option.

![ss_alpha](https://github.com/letoram/senseye/wiki/images/ss_alpha.png)

An early design consideration was that by default, r, g and b channels in
the sampled sensor data should contain actual byte- values and reserve the
use of the alpha channel for metadata.

Currently, this metadata is focused around block- oriented entropy estimation
that is useful for finding more and less random, encrypted or compressed
datablocks. For this to work, meta data mapping should be set in the context
menu (not always enabled as the operation is costly) and the packing mode
should be set to 3bpp.

Future uses for the alpha channel will be to signify logical data groups,
e.g. transfer sizes in file operations and results from low-level pattern
matching.
