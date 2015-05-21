# Multiple-File Sensor

This sensor works on multiple input files in a tiled based output format,
that permits you to quickly compare files of similar original and look for
slight deviations. This is a useful feature when, for instance, you are looking
into reversing unknown file formats where you have multiple samples of the
same format.

![mfile_ss](https://github.com/letoram/senseye/wiki/images/ss_mfile.png)

The primary window here is the one used for navigating, stepping etc. and shares
most options and controls with the regular file sensor. The key difference and
limitation is that there is no curve mapping or similar features, you are locked
to the tile format used (although the size of tiles, and the border between
tiles are both configurable).

Meta + number- keys can also be used to quick-zoom to/from a specific tile.

The secondary window here highlights common or deviating parts of each tile.
Using the cycle- mode button, colors can be inverting from highlighting common
values (bright green equals a 100% match between tiles) and deviating (bright
green is a complete mismatch)

## Caveats

 * Mapping to translators is fairly unreliable as the border and tile- format
 mapping into eachother makes the useful data window rather small.

## Planned Changes

 * Step individual tiles to re-align after variable- sized fields

 * Specify starting offset from command-line
