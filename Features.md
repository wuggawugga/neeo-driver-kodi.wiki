
# Keymap
This implements the content-aware commands from the original driver, but in a more extensible way, which is also compatible with Kodi's keymaps. This keymap in this driver is, of course, based on the [remote.xml](https://github.com/xbmc/xbmc/blob/master/system/keymaps/remote.xml) keymap.

The keymap is defined in `lib/kodiKeymap.js` and functions just like the Kodi XML one: For each Kodi window, any input action is mapped to a different output action. Window IDs are mapped in `lib/windowIDs.js`.

Together with the button definitions in lib/kodiCommands.js, this gives you complete control.

