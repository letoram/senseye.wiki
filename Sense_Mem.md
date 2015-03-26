The memory sensor is currently only working for linux- systems with a user that is allowed to read proc/pid/maps and proc/pid/mem which some configurations may prohibit.

The control windows looks as follows:

![memsense control window](https://github.com/letoram/senseye/wiki/images/ss_mem.png)

This is a filtered view of the data in proc/pid/maps that removed file- mapped entries (as you can use other senses, e.g. file or pipe to navigate them). It can be navigated with the UP/DOWN (single entry) and LEFT/RIGHT (pages).

The data window has an additional menu entry, _Refresh Clock_ that toggles a period refresh of the current sample position. Seeking is more limited than with the _file_ sense in that it currently only allows stepping backwards and forwards in page-aligned sample-window sizes.