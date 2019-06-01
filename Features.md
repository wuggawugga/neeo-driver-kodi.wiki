All features from the original driver should be included in this version, but most of them are invisible to the user.
This page describes features worth tinkering with.

# Image cache
To avoid sending large images directly to the brain (as recommended in the SDK docs), the driver includes an internal web service, which resizes and caches the images in memory on the driver host.
The SDk docs don't say why it's not nice to have the brain resize images, but I presume it's because the brain CPU might be too slow and/or get too hot.
However, if resizing images on the brain doesn't bother you, or the driver is running on slow hardware, this can be disabled.

# Input
Almost all of the input to the driver is done via buttons, which each execute a Kodi command. To mimic Kodi's normal behaviour, a keymap optionally translates each button press to a different command, depending on which window is active in Kodi. This could be viewed as superfluous with NEEO, since the screen can accommodate as virtual buttons as needed, thus negating the need for one button to have more than one function. On the other hand, having a remote with hundreds of buttons may not be for everyone, so both the command definitions and keymap have been designed to be easy to customize.

## Commands
The file `lib/kodiCommands.js` defines the individual commands available to the driver. These are mostly mapped to Kodi API calls, but it is also possible to just communicate with the driver, as is the case with the Wake-on-LAN (power on) command.

Once a command has been defined, it can be made available to NEEO as a button, or used in the keymap.

## Keymap
This implements the _content-aware commands_ from the original driver, but in a more extensible way, which is also compatible with Kodi's keymaps. This keymap in this driver is, of course, based on the [remote.xml](https://github.com/xbmc/xbmc/blob/master/system/keymaps/remote.xml) keymap.

The keymap is defined in `lib/kodiKeymap.js` and functions just like the Kodi XML one: For each Kodi window, any input action is mapped to a different output action. Window IDs are mapped in `lib/windowIDs.js`.


