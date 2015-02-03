Welcome to the senseye wiki!

Examples
=====

These are some quick pictures that illustrate some of the currently available
sensors to taunt those that fail to download/build/compile/run senseye.

![fsense, hilbert and pointcloud](images/fsense_hilbert_pcloud.png)

The image above shows the fsense sensor looking at the included testing binary
(tests/test.bin). The distinguishing feature is the seekable control window
(in noisy green on the left hand side) that also shows a preview of the file.

![fsense, ascii and histogram highlight](images/fsense_ascii_highlight.png)
![psense, unknown structure](images/psense_structure.png)
![msense, hilbert zoom](images/msense_hilbert_zoom.png)

Overview
=====

The following figure shows how the different parts interact and what part
is responsible for what feature.

![senseye, overview](images/overview.png)

Roadmap
=====

The project is still in its infancy, and due to the rather experimental nature,
a lot of ideas that probably won''t really pan out are still on the table, so
take this with a big nip of salt -- the development plan is not as rigid as
the one for Arcan and is more layed out as a set of _would this be nice_ ideas
than specific focused development.

 * Delta tracking and delta matching. For both msense and psense, it would
 be interesting to have a stronger way of showing changes over time. Being
 able to take a reference copy of the current state and then do on-GPU diff
 would be both useful and easy to add. Slightly more difficult would be to
 add this to the point cloud view so that each update is added as separate
 Z- planes (up to a limit of course) so the _box_ becomes more of a time-frame.

 * Capstone / disassembly support for msense on +x pages. This would likely
 also require some heuristics / statistics for guessing instruction set and
 offsets. By classifying instructions (possibly re-using what is already in
 capstone) and encoding these in the alpha channel of the packed output image,
 the existing alpha-LUT coloring could be used to find visually distinguishing
 patterns between idiomatic expressions, calling conventions, arithmetic
 operations and so on.

 * External integration. Since sensors are already rather losely coupled to
 the senseye application and the whole statistics/transfer semantics is kept
 mostly in check in the senseye.c / rwstat.c parts, adding tighter integration
 to the usual set of tools (qemu, gdb, ida, ...) would be nice. This should
 be done bidirectionally using a dblclick- handler in the data window that push
 a _goto x_ kind of request to the external process.

 * Parasitic version of msense. Using proc/maps is a rather dull way of grabbing
 process memory and there is a whole lot of tricks that could be explored on
 less cooperative programs ;-)

 * Bringing back windows support. This is mostly an Arcan thing in that the
 windows platform port is rather murky and in disarray. This is scheduled to
 be fixed in the near future, so when that is over and done with - we can
 probably get away with a patched version of msense and updates to the build
 system.

 * Pretty Version - Arcan has native X-less support on the raspberry pi platform
 and hacking together a non-interactive version of senseye with more focus
 on visual effects (bloom, trails, blending, shifting palettes, coordinate
 system transforms etc.) could make psense + netcat to show that information,
 indeed, is beautiful (and would be cool as a digital photo-frame kind of thing
 in place of the wallpaper displays that sci-fi promised us ..)
