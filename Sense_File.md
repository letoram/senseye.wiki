# File Sensor

This is one of the more basic sensors available. The following screenshot shows
it in action:

![file_screenshot](https://github.com/letoram/senseye/wiki/images/ss_file.png)

The control window is a static preview window, generated when the sensor is
started. It is updated with an estimate of the current data window position,
and can be clicked for quick course-grained search. The initial dimensions can
be changed at the command-line, as can wrapping behaviour (pad with 0 or repeat
from beginning).

The data window supports searching back and forth in small (LEFT/RIGHT) or
large (META+LEFT/RIGHT) steps. The size of a small step can be changed
dynamically (default map to key 1/2 for small and 3/4 for large). You can also
force- align to a 512-byte boundary (default map to a).

## Recommendations

 * Use [ECFS](https://github.com/elfmaster/ecfs) for good snapshotting
   of live processes for offline analysis

## Caveats

 * Small preview window sizes hide a lot of detail, there is a lack of more
 advanced sampling functions that would retain more detail.

 * Performs rather poorly when we start creeping up into multi-Gb data levels.

## Planned Changes

 * 0.3, using a map with metadata of read(), write() and seek() calls to replay
 the access timeline to simulate the I/O behavior some specific application had.

 * Allow a secondary overlay file to be specified (one that is of the same size
 as the one being studied), that is used to highlight changes both in preview and
 in alpha-channel for meta-data.