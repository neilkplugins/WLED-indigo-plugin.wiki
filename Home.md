<h1>Welcome to the WLED-indigo-plugin wiki!</H1>

This is very much work in progress and to be used entirely at your own risk. This is my first plugin and I am doing it as a practical driver to learn python, and developing Indigo plugins.

## Plugin Configuration

The base plugin has two configuration options.

1) The polling frequency in Seconds - This determines how often the plugin will request a status updated from the WLED device API.  If you are triggering based on external control of the WLED then triggers will only operate up to a maximum of this time (The longest possible time in seconds between updates).  Indigo actions will update and generate triggers independently of this setting, it will only impact changes made from the WLED UI, or external triggers.
2) Request Timeout also in Seconds - This is the timeout period the plugin uses when making requests to the WLED API.  In testing I noticed the WLED's can take longer to respond when heavily loaded.  If you see "Read timed out" errors in the log consider increasing this figure.  Also pay attention to the overall network connection to the WLED, as this may be network related.

## WLED Device Configuration

The only configuration option when creating an Indigo device is the devices IP Address.

## **Indigo Actions for WLED Devices**

**"Set Effect Name"** - this provides a pull down menu to select the effect on the WLED device from the 82 options provided and documented at https://github.com/Aircoookie/WLED/wiki/List-of-effects-and-palettes

**"Set Effect Intensity"** - a value between 0 and 255 that has a different impact depending on the effect itself (again this is documented in the list)

**"Set Effect Speed"** - a value between 0 and 255 that increases the speed of the effect for those that have a form of animation

**"Set Crossfade Speed"** action which controls the speed of colour transitions or dimming between 0 and 255, where each unit is 100ms with a default of 7
NOTE: Be careful with the Crossfade as if you set it too long, it takes a loooong time to power off the device, to the point you think the on/off action is broken !


**"Set Effect Palette"** provides a pull down list of Palettes that interact with the effects, again documented in the page referenced

**"Set Primary RGB"** provide RGB values to the WLED for the Primary Colour (so for example if the effect is "Solid", this will set the colour of the strip. For other effects they may transition between the primary and secondary colours)

**"Set Secondary RGB"** which sets the secondary colour used for effect transitions

**"Recall Preset"** which recalls presets that have been defined on the WLED device.

These are in addition to the ON/OFF and Brightness and Toggle actions that are native to the base dimmer device.

**Device States**

This should now be a reasonably viable set of functionality, I will look to Macro's as the final area to investigate

I also added the WLED logo into the Plugin bundle in readiness for the plugin store, I have got permission from the developer Aircookie to include it, and he was happy to see support for WLED in another platform.

I will also now start to focus on validation and error checking, as well as removing some of the shortcomings in the coding.

The associated forum for the Indigo Plugin has been created and feel free to contribute to that (https://forums.indigodomo.com/viewforum.php?f=319)