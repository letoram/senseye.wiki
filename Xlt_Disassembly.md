# Disassembly Translator

This translator is mostly a wrapper around some rendering functions and the
[Capstone](https://capstone-engine.org) disassembly engine.

![disassembly_ss](https://github.com/letoram/senseye/wiki/images/ss_capstone.png)

A lot of the formatting and coloring options can be controlled on the command line
by defining a format string that sets what properties to include.

## Additional Control

This translator is currently hardwired to use TAB for selecting viewing modes
and the LEFT/RIGHT keys to change disassembly offset.

## Planned Changes

 * Statistics view that takes advantage of capstone groups and register information
 to provide fft-/histogram- style views of instruction/group distribution

 * Controls for mode- toggles between different modes for an architecture

 * Common idiom- analysis, detection and overlaying, possibly pseudo-automated using
 a test-suite and a set of compilers.

 * Database- based symbol overlay
