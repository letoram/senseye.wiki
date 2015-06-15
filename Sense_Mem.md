# Memory Sensor

The memory sensor is currently only working for linux and osx, with a calling context
that is privileged enough to read memory in other processes (typically root). There
may also be other local protections that prevent this from being allowed altogether.

The control windows looks as follows:

![memsense control
window](https://github.com/letoram/senseye/wiki/images/ss_mem.png)

This is a filtered view of the data in proc/pid/maps that removed file- mapped
entries (as you can use other senses, e.g. file or pipe to navigate them). It
can be navigated with the UP/DOWN (single entry) and LEFT/RIGHT (pages).
Pressing SELECT (mapped by default to ENTER key) will spawn a new data window
with a sample of the contents at the page (if it was possible to read).

The data window has an additional menu entry, _Refresh Clock_ that toggles a
period refresh of the current sample position. Seeking is more limited than
with the _file_ sense in that it currently only allows stepping backwards and
forwards in page-aligned sample-window sizes.

## Caveats

* Periodic Refresh operates on a best-effort basis, a current read operation
 will not be aborted to restart on a new one.

* Since this works on live memory, there are many cases where you will see an
 outdated view, like when pages has been mapped in/out or have had their
 permissions changed.

* The control window is only refreshed on key input.

## Planned Changes

* Using ptrace- style interfaces for acquiring data and for setting watchpoints

* Set an aggregate view that provides a fsense- like preview and allows the
  data view to jump between segments at will.

* Using remapped shared memory- tricks for improving acquisition speed but
 sacrificing transparency.

* Abstract the OS specific routines into a separate compilation unit to increase
 code-reuse.

* Adding a background- analysis option that provides finer control over page-
 filtering.

* Mouse input