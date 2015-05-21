# 3D views

This tool can be accessed in most data- windows by bringing up the context
menu (right-click) and select the view/Point Cloud option.

![ss_](https://github.com/letoram/senseye/wiki/images/ss_3d.png)

There are two point mapping functions included currently, _Z Displace_ that
maps Z coordinate to the average of the r, g and b channels and _Triple_ that
lets the r channel determine x, g channel determine y and b channel determine
z. In both modes, the average of the channels is mapped to a color LUT.

## UI

 1. click-drag can be switched from rotating to moving with the mapping mode
 keybinding (default: m).

 2. play/pause toggle keybinding (default: spacebar) can be used to toggle
 autorotating.

 3. Point-size can be changed with POINTSZ\_INC/DEC keybindings (default:
 F7 and F8).

 4. camera position can be controlled manually with the STEP\_FORWARD,
 STEP\_BACKWARD, STRAFE\_LEFT, STRAFE\_RIGHT bindings (default: w,a,s,d).

## Notes

 1. Some of the color/mapping modes are packing mode specific and require
 3bpp/4bpp packing to be useful.

## Planned Changes

 * This tool is intended to get some much needed extra features in 0.3,
 primarily support for delta- planes where the Z- axis is used as a time-
 line with history data from previous samples.

 * The mappings are extremely primitive, there are a ton of options to
 explore here and rather easy to do (extend tables in shaders.lua and
 add a reference in modelwnd.lua)
