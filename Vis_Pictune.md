# Picture Tuner

[Demonstration Video](https://www.youtube.com/watch?v=mw5pbcf-zuU)

This tool can be accessed in most data- windows by bringing up the context
menu (right-click) and select the view/Picture Tuner option.

![ss_pictune](https://github.com/letoram/senseye/wiki/images/ss_pictune.png)

[This write-up describes some of the work behind this tool in more detail.](http://arcan-fe.com/2015/05/24/digging-for-pixels/)

The tool currently only works with a 3bpp input packing format, and
is sectioned into three steps:

1. Unpacking Color Space

2. Finding Stride

3. Edge Detection

These can be handled manually, or automatically. For now, supported color
spaces are limited to RGBx and automated edge detection has not been implemented
(although rather trivial compared to 1 and, in particular, 2 -- find the right
stride and edges will be easy, most of the time).

Briefly put, the autotune works by placing a number of evaluation tiles
in the "tuned" buffer, performing a heuristic evaluation and storing the result,
retrying with a different assumed width until the search space is exhausted.
When finished, the setting with the best evaluation will be chosen.

## UI

Most manual control is implemented through lclick + drag. By default, this
changes the assumed row width (stride). Using the MODE\_TOGGLE (default: c)
button switches between stride and offset.

The autotune (default: a) button will attempt to automatically find pitch,
this is a slow process that is purposefully limited to the synch- strategy
that arcan is running with. Starting senseye with -W processing is likely to
be a lot faster, though tuning speed is not a priority at the moment.

When finished, pressing PLAYPAUSE (default: spacebar) will propagate the
step- size to the sensor (if that feature is supported, sense\_file is known
to support it) so that when you single- step or play, the tuned picture
will be able to follow.

## Notes

A number of constraints make this more difficult than it needs to be. First
is that we are, due to the rest of the senseye design, constrainted to working
with a fixed buffer window. This prevents some formats from being unpacked
if the buffer window size is too small. Furthermore, the buffer window size
is restricted by the shared memory interface, which in turn defines its
constraints based on a GPU / graphics API tradeoff that is rather small.

## Planned Changes

As there is much an experiment in progress, there are a lot of changes
in the pipeline, for up to date details, see the comments at the beginning
for the pictune.lua source file in the senseye source distribution.
