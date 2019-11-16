<h1>Welcome to the WLED-indigo-plugin wiki!</H1>

This is very much work in progress and to be used entirely at your own risk. This is my first plugin and I am doing it as a practical driver to learn python, and developing Indigo plugins. The very first version lacks more than it includes, and I would be embarrassed to show the code to my mother. That said it will work, and I will improve with my learning to do this properly. I only share now as it may already have utility for people, and we seem to have interest. I am sure we can also unlock the help we need.

Provides the following actions for each WLED device

"Set Effect Name" - this provides a pull down menu to select the effect on the WLED device from the 82 options provided and documented at https://github.com/Aircoookie/WLED/wiki/List-of-effects-and-palettes

"Set Effect Intensity" - a value between 0 and 255 that has a different impact depending on the effect itself (again this is documented in the list)

"Set Effect Speed" - a value between 0 and 255 that increases the speed of the effect for those that have a form of animation

"Set Crossfade Speed" action which controls the speed of colour transitions or dimming between 0 and 255, where each unit is 100ms with a default of 7
NOTE: Be careful with the Crossfade as if you set it too long, it takes a loooong time to power off the device, to the point you think the on/off action is broken !


"Set Effect Palette" provides a pull down list of Palettes that interact with the effects, again documented in the page referenced

"Set Primary RGB" provide RGB values to the WLED for the Primary Colour (so for example if the effect is "Solid", this will set the colour of the strip. For other effects they may transition between the primary and secondary colours)

"Set Secondary RGB" which sets the secondary colour used for effect transitions

"Recall Preset" which recalls presets that have been defined on the WLED device.

These are in addition to the ON/OFF and Brightness and Toggle actions already provided.

This should now be a reasonably viable set of functionality, I will look to Macro's as the final area to investigate

I also added the WLED logo into the Plugin bundle in readiness for the plugin store, I have got permission from the developer Aircookie to include it, and he was happy to see support for WLED in another platform.

I will also now start to focus on validation and error checking, as well as removing some of the shortcomings in the coding.

The associated forum for the Indigo Plugin has been created and feel free to contribute to that (https://forums.indigodomo.com/viewforum.php?f=319)