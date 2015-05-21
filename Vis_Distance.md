# Distance Tracking Tool

This tool can be accessed in most data- windows by bringing up the context
menu (right-click) and select the view/Distance Tracker option.

![ss_disttrack](https://github.com/letoram/senseye/wiki/images/ss_disttrack.png)

It illustrates the distance from a starting offset (initially 0, can be
changed by clicking in the data window) until the next occurrence of each byte value.

Although the histogram- highlight function may be a quicker way to recurring patterns
quicker, this tool helps getting values on the actual distance - to correlate with
suspected length fields or other identifiers.

## Notes

1. The distance tracker takes packing mode into account, reported distance will
 be accurate. The alpha- channel is ignored in 3-byte packing modes.

2. Left / Right bound keys can be used to single step the bin position.
