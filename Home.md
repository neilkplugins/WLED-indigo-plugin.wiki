<h1>Welcome to the WLED-indigo-plugin wiki!</H1>

This is very much work in progress and to be used entirely at your own risk. This is my first plugin and I am doing it as a practical driver to learn python, and developing Indigo plugins.

## Plugin Configuration

The base plugin has two configuration options.


![](https://user-images.githubusercontent.com/12731595/68999944-e0b5ad80-08bf-11ea-98dc-9b0832a58310.png)


1) The polling frequency in Seconds - This determines how often the plugin will request a status updated from the WLED device API.  If you are triggering based on external control of the WLED then triggers will only operate up to a maximum of this time (The longest possible time in seconds between updates).  Indigo actions will update and generate triggers independently of this setting, it will only impact changes made from the WLED UI, or external triggers.
2) Request Timeout also in Seconds - This is the timeout period the plugin uses when making requests to the WLED API.  In testing I noticed the WLED's can take longer to respond when heavily loaded.  If you see "Read timed out" errors in the log consider increasing this figure.  Also pay attention to the overall network connection to the WLED, as this may be network related.

## WLED Device Configuration




The only configuration option when creating an Indigo device is the WLED's IP Address.

## **Indigo Actions for WLED Devices**

![Screenshot 2019-11-30 at 14 56 59](https://user-images.githubusercontent.com/12731595/69902140-edd3a180-1381-11ea-8fb5-44af59bb82b9.png)

**"Set Effect Name"** - this provides a pull down menu to select the effect on the WLED device from the 82 options provided and documented at https://github.com/Aircoookie/WLED/wiki/List-of-effects-and-palettes

**"Set Effect Intensity"** - a value between 0 and 255 that has a different impact depending on the effect itself (again this is documented in the list)

**"Increase Effect Intensity by %"** a value between 0 and 100 to increase the effect intensity value by the percentage

**"Decrease Effect Intensity by %"** a value between 0 and 100 to increase the effect intensity value by the percentage

**"Set Effect Speed"** - a value between 0 and 255 that increases the speed of the effect for those that have a form of animation

**"Increase Effect Speed by %"** a value between 0 and 100 to increase the effect intensity value by the percentage

**"Decrease Effect Speed by %"** a value between 0 and 100 to increase the effect intensity value by the percentage

**"Set Crossfade Speed"** action which controls the speed of colour transitions or dimming between 0 and 255, where each unit is 100ms with a default of 7
NOTE: Be careful with the Crossfade as if you set it too long, it takes a loooong time to power off the device, to the point you think the on/off action is broken !


**"Set Effect Palette"** provides a pull down list of Palettes that interact with the effects, again documented in the page referenced

**"Set Primary RGB"** provide RGB values to the WLED for the Primary Colour (so for example if the effect is "Solid", this will set the colour of the strip. For other effects they may transition between the primary and secondary colours)

**"Set Secondary RGB"** which sets the secondary colour used for effect transitions

**"Recall Preset"** which recalls presets that have been defined on the WLED device.

### New in 1.0.3-Alpha, not in plugin store

**"Set UDP Send"** which via a check box will change the "Sync Lights" option in the Mobile WLED UI (it is represented differently in the Classic UI where it is the bottom arrow of the sync icon).  This will synchronise the WLED to another WLED broadcasting on the same UDP port.  This has granular control to sync all or just some of the attributes of the device (you could have the same effect with different colours for example) via the WLED Sync Settings in the WLED UI.

**"Set UDP Recv"** which via a check box will change the API UDP "Send" Boolean. This only appears to make a change in the "Classic" WLED UI when sync is represented by two arrows, rather than a single "Sync Lights" toggle in the mobile UI.  This changes the top arrow in the classic UI sync icon.

For more details on WLED UDP sync capabilities visit [Sync WLED Devices (UDP Notifier)](https://github.com/Aircoookie/WLED/wiki/Sync-WLED-devices-(UDP-Notifier))

### New in 1.0.4-Alpha, not in plugin store

**"Set Preset Cycle"** which via a check box will change the "Cycle Mode" toggle in the WLED UI relating to cycling presets.


### Note

The UDP Broadcast mode makes the appropriate change to the device state via the JSON API, but I do not fully understand the order of precedence for this versus the sync settings in the WLED UI Sync Settings.  Feedback on this area appreciated from people with more experience.  

## Standard Indigo Dimmer Actions

The WLED devices will respond to the following standard Indigo Device Actions (not from the WLED actions menu, but [Device Actions][Light/Appliance Controls] )

**Turn On** 

**Turn Off**

**Toggle**

Which should be self explanatory, As well as 

**Brighten by %**

**Dim by %**

That will do relative dimming/brightening, useful for control pages.  

**Note** The **Set RGBW Levels** action on this same menu does not control the WLED due to the way colour works on the WLED, and that fact that brightness is handled differently to the way intended in the Indigo device.  I will investigate a better UI to set colour in future versions, but for now it is based on RGB values, and set via the WLED action menu instead.  If you prefer a colour picker then I would suggest using the WLED UI to set a preset, and use the recall preset action in the plugin.



## **Device States**

![Screenshot 2019-11-30 at 14 56 27](https://user-images.githubusercontent.com/12731595/69902112-bf55c680-1381-11ea-8cd1-a9f31d1d4525.png)


Each device instance supports the following states, all of which have associated triggers.

**WLEDfreeheap =** free heap memory on the WLED, Aircookie recommends keeping this above 10k

**WLEDversion =** currently tested with 0.8.6

**brightness =** the master dimmer brightness (0-255)

**effect =** The index number of the effect

**effectintensity =** value of the effect intensity slider (0-255)

**effectname =** The text name of the current effect

**effectspeed =** value of the effect speed slider (0-255)

**nightlightbrightness =** brightness value used for nightlight function (no plugin functionality for nightlight, so information only)

**nightlightduration =** duration value for the nightlight function (information only)

**nightlightfade =** nightlight fade value (again no plugin functionality yet, but information only)

**palette =** the index number of the current palette

**palette name =** The text name of the current palette

**playlist =** The current playlist (will read -1 and no plugin functionality)

**preset =** Current preset (-1 to 65535, with -1 meaning none)

**primaryredvalue =** Define WLED primary effect colour red level (All colours 0-255)

**primarygreenvalue =** Define WLED primary effect colour green level

**primarybluevalue =** Define WLED primary effect colour blue level

**secondaryaryredvalue =** Define WLED secondary effect colour red level (All colours 0-255)

**secondarygreenvalue =** Define WLED secondary effect colour green level

**secondarybluevalue =** Define WLED secondary effect colour blue level

**segment =** to support future WLED versions that will segment strips, currently always 0

**transition =** sets the speed of fades or colour transitions (0-255. where 1 unit represent 100ms)

### New in 1.0.3-alpha not on plugin store

**UDPsend =** Yes/No Boolean that sets the JSON API UDP "Send" option to broadcast UDP states to other WLEDS listening on the same UDP port.  This adjusts the "bottom arrow" of the sync icon on the classic WLED UI

**UDPrecv =** Yes/No Boolean that sets JSON API UDP "Recv" option, this shows as "Sync Lights" toggle in the WLED Mobile UI or the "top arrow" of the sync icon in the classic WLED UI

For more details on WLED UDP sync capabilities visit [Sync WLED Devices (UDP Notifier)](https://github.com/Aircoookie/WLED/wiki/Sync-WLED-devices-(UDP-Notifier))




## Next Steps

This should now be a reasonably viable set of functionality.

I also added the WLED logo into the Plugin bundle for the plugin store, I have permission from the developer Aircookie to include it, and he was happy to see support for WLED in another platform.

This is now the initial release version, with validation and error checking included.  Future versions may support Macros, new WLED versions, and have enhanced code quality.  

## Further information and questions

The associated forum for the Indigo Plugin is at (https://forums.indigodomo.com/viewforum.php?f=319) and please use that to raise questions, ask for support, or feature requests.