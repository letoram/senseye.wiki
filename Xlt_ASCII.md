# Hex Translator

This translator provides a number of numeric views, with navigation in a common
hex- grid style.

![disassembly_ss](https://github.com/letoram/senseye/wiki/images/ss_hex.png)

## Additional Control

The arrow keys can be used to move the cursor, with the different background colors
showing the length that is decoded. , and the TAB key can be
used to switch between different line-feed management modes.

## Planned Changes

* Switch static colorization for the option to send a LUT from the main UI, so that
 byte highlighting schemes propagate

* Byte- order swapping

* Support an even more perverse detailed view that takes care of really odd / legacy
 encoding schemes.

* Add support for single- glyph UTF-8/16/32 and other complex font encodings as
 part of the Detailed/ views
