Welcome to the Senseye wiki!

Senseye is a tool for for monitoring, analyzing and visualizing everything from static files and crash dumps to live data flows and application dynamic memory. Background-wise, it is losely mentioned in a rather confusing article I wrote a few years back (search around for _Retooling and Securing Systemic Debugging_) as part of some thesis work, and later influenced on ideas presented in [Voyage of the reverser](https://www.youtube.com/watch?v=T3qqeP4TdPA)  by _Sergey Bratus_ and _Greg Conti_, and on Christopher Domas work on _Cantor Dust_.

It is based on a main UI application (see the examples below) that acts as a navigation hub of sorts, to which we connect a bunch of sensors. Each sensor provides a control window (delete the window, kill the sensor process) and one or several data windows (2D representation). Each data window provides you with different views (e.g. 3D point cloud) and statistical tools (e.g. histogram) and some controls for hinting how the sensor should sample, pack and transfer data.

[Features](#features) list

[Demo Video](https://www.youtube.com/watch?v=ALA1W-BL8fA) on youtube.

[Examples](#examples) of use (with screenshots).

[Overview](#overview) of components (moving parts).

[Explanation](#explanation) of menus and more hidden features.

[Roadmap](#roadmap) ideas for the future (may or may not happen).

### Features<a name="features"></a>

**Data Sources:**
* Static Files (sense_file)
* Live-Memory (sense_mem), through /proc/pid/maps currently
* Streams (sense_pipe)

**Visual/Statistical Tools:**
* Distance Trackers
* Pattern Matching/Searching
* Histogram
* Shannon Entropy
* Byte-sequence highlighting
* 3D Point Clouds
* Space-filling curves
* n-Grams
* Byte-Class Colorization

**Higher Level Analyzers:**
* Disassembly (using Capstone)
* ASCII- text
* Pipe- based custom classifier (e.g. /usr/bin/file)

### Examples<a name="examples"></a>

These are some quick pictures that illustrate some of the currently available
sensors, presented mostly to taunt those that fail to download/build/compile/run senseye by themselves.

![FSense, Hilbert Curve and Point Cloud](https://github.com/letoram/senseye/wiki/images/fsense_hilbert_pcloud.png)

The image above shows the fsense sensor looking at the included testing binary
(tests/test.bin). The distinguishing feature is the seekable control window
(in noisy green on the left hand side) that also shows a preview of the file and a white tinted box estimating current offset and relative size. The data-window has its data mapped to a hilbert curve, and the red colored regions have higher entropy than the green ones. The little text counter below is an estimate of the base file offset of the visible region. To the right of the control  region is a (normalized) histogram showing how often each distinct 8-bit value is presented (from 0 leftmost to 255 rightmost) in the input data. Below the data window is a point cloud representation of each data triple (first byte X, second byte Y, third byte Z) that here has the rather distinct pattern of an uncompressed image.

![fsense_highlight](https://github.com/letoram/senseye/wiki/images/fsense_ascii_highlight.png)

This picture shows the same general setup but with a different coloring shader in the data window that highlights the last clicked histogram bin (so we can see where in the data block a specific value is occuring) and the distinct pattern in the point cloud hints that we are dealing with some ASCII text.

![msense_hilbertzoom](https://github.com/letoram/senseye/wiki/images/msense_hilbert_zoom.png)

The image above shows a different sensor, _msense_ that looks at live memory regions from running processes. The control window lists the currently mapped pages (with mapped files excluded), color coded by the current access mode. The green box indicates the currently selected page, and if you press enter a new data window will appear with the contents at the base of this page. The greyscale window to the right is a sparesly packed (only luminance preserved in the color channels), hilbert curve mapped magnified subset of a page (click- drag/release in a data window allows you to zoom subareas). The colored window to the right is a tightly packed (only alpha channel is used to convey metadata), wrap around mapped view of another page.

![psense_unknownstructure](https://github.com/letoram/senseye/wiki/images/psense_structure.png)

The image above shows the _psense_ (pipe, for streaming data) sensor exploring /dev/sda1 on some computer where we have encountered an interesting looking, yet unclassified, structure. The red/yellow color coded data only indicates entropy and the small green control window indicates that the pipe is still alive (turns red at EOF).

![translators](https://github.com/letoram/senseye/wiki/images/translators.png)

In the image above, things get more busy. Here we have activated translators for ASCII and Disassembly (that uses two instances of capstone, one for x86-64 and one for arm-v8), these are dynamically updated whenever the data window is updated from navigation, or when a specific position is set as base offset (shift+left click).

## Overview<a name="overview"></a>

The following figure shows how the different parts interact and what part
is responsible for what feature.

![senseye, overview](https://github.com/letoram/senseye/wiki/images/overview.png)

Little should come as a surprise here, each sensor works as its own separate process with 1:1 relationship
between data source and sensor. It connects to the senseye UI through the arcan shared memory interface that uses a domain socket for handle passing and initial connection negotiation, and a shared memory segment for everything else. Arcan, in turn, provides the audio/video/input abstractions and system integration along with the Lua scripting interface and support scripts for mouse gestures, primitive UI components and window management. Translators are used to provide information domain specific interpretation and higher-level representation (decoded images, audio playback, disassembly, ascii, ...).
Lastly, the Senseye application itself ties it all together.

### Features<a name="roadmap"></a>

The project is still in its infancy, and due to the rather experimental nature,
a lot of ideas that probably won''t really pan out are still on the table, so
take this with a big nip of salt -- the development plan is not as rigid as
the one for Arcan and is more layed out as a set of _would this be nice_ ideas
than specific focused development.

 * Delta tracking and delta matching. The point-cloud / 3D representation is
 stronger when it comes to illustrating changes over time, but that is currently
 unused and should be explored further.

 * External integration. Since sensors are already rather losely coupled to
 the senseye application and the whole statistics/transfer semantics is kept
 mostly in check in the senseye.c / rwstat.c parts, adding tighter integration
 to the usual set of tools (radare, qemu, ida, ...) would be nice. Both as data
 sources and as high-level translators.

 * Parasitic version of msense. Using proc/maps is a rather dull way of grabbing
 process memory and there is a whole lot of tricks that could be explored on
 less cooperative programs.

 * DWARF- parsing translator. Especially for msense, it would be extremely useful
 to be able to quickly lookup symbols for areas being explored.

 * Bringing back windows support. This is mostly an Arcan thing in that the
 windows platform port is rather murky and in disarray. This is scheduled to
 be fixed in the near future, so when that is over and done with - we can
 probably get away with a patched version of msense and updates to the build
 system.

 * Shader Construction UI - Currently, there are sets of predefined static shaders
 for the datawindow, the histogram and the point cloud. These should really be
 user-definable at runtime with caching common configuations, allowing the user
 to specify a combination of displacement (vertex stage), coloring (fragment stage),
 and highlighting (fragement stage).

 * Sound support - The streaming audio data channel is in place and working, but
 currently there is nothing mapped (and the softsynth properties of arcan need
 improvement) in terms of finding aural representations for some data.

 * Pretty Version - Arcan has native X-less support on the raspberry pi platform and
 several others, hacking together a non-interactive version of senseye with more focus
 on visual effects (bloom, trails, blending, shifting palettes, coordinate system 
 transforms etc.) could make psense + netcat to show that information,
 indeed, is beautiful (and would be cool as a digital photo-frame kind of thing
 in place of the wallpaper displays that sci-fi promised us ..)

 * Networked data gathering, streaming workflow - Arcan already has support for both
 streaming encoded video and networked discovery and sharing. This support is not good
 enough to be used here, but soon enough it should be possible to have data sources and
 translators running on separate machines.