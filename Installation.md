## CSI Installation
The [zip](https://stash.reaper.fm/v/38349/CSI%20beta.zip) that contains the CSI files includes some basic install info in a README, but I've expanded this page based on posts in the forum:


1. Find the Reaper resource path by running the Reaper Action: Show REAPER resource path in finder (or Windows equivalent). This is important as the folder may be different between different installs, Portable installs, etc.
2. Close Reaper
3. Put the CSI folder in the Reaper resource path.
4. **Windows:** Put the reaper_csurf_integrator.dll (either 32 or 64 bit according to your Reaper installation) in the folder named UserPlugins in the Reaper resource path. **Mac:** put the .dylib file in the same UserPlugins folder (requires 10.12 or later).
5. Start Reaper (hopefully it starts without any issues. If not you might have to install the Microsoft Visual C++ 2019 runtime [32bit](https://aka.ms/vs/16/release/VC_redist.x86.exe) | [64bit](https://aka.ms/vs/16/release/VC_redist.x64.exe)) 
6. In Reaper go to Options>Preferences (or just Ctrl+P) (a new window will appear)
7. Scroll down to the bottom and click on Control/OSC/web
8. In the window click on "Add" (a new window will open)
9. Click on the empty box beside "control surface mode" and select Control Surface Integrator (this will now show the setting for CSI).
10. There are a number of Surfaces in the right hand panel -- they are examples -- you can delete them, but before you do, you might want to pick the Surface most like yours and click on Edit -- you can then get a feel for how things are set up.
11. Click "Add Midi", "Add OSC", or "Add EuCon". -- see more detailed instructions for EuCon below.
12. Select your midi in and midi out ports (however you have your surface plugged into your computer), or your Remote IP, OSC in port, and OSC out port (however your OSC device is configured).
13. At this point you don't need to worry about the templates, best bet is to set them all as "MCU".
14. "OK" everything.
15. While still in Options|Preferences, if your device is MIDI, go to MIDI Devices and make sure the Surfaces you wish to use with CSI are Disabled for both Input and Output. 
16. It's a good idea to restart Reaper again at this point. This will allow any information in your .zon files to be read by the parser software.

Back on the main Reaper window, run the Reaper Action "CSI Edit Mode" to get the Edit Mode Window.
Click on "Show Input from Surfaces" checkbox. 
Close the Edit Mode Window.

You should now be able to turn a knob, push a button or move a fader and see the ReaConsole window pop up to show you the message received by CSI. If so, we're now ready to start [[defining our control surface capabilities|Defining Control Surface Capabilities]] 

## Notes
* The information entered in steps 9 through 12 are stored in CSI.ini in your CSI folder. Once you're comfortable, it's sometimes easier to edit this information directly in this file. 

## EuCon Installation
1. With Reaper closed, install the reaper_csurf_eucon dylib/dll to the same location as the reaper_csurf_integrator.dylib/dll (e.g. UserPlugins\) 
2. Start Reaper, and setup CSI as outlined above [this is a pre-condition for Eucon to work, so do the above first]
3. Now navigate to your CSI preferences and click Add Eucon
4. Select the number of channels you'd like to make available (e.g. if your typical project size is around 40 tracks, maybe select 48 tracks here to leave yourself some extra channels - if you added too many channels you will be wasting resources. Think of this like purchasing a console where you're custom ordering a fixed number of channels.)
5. Select which Pan mode options you'd like to have available (you can just check both boxes)
6. Click OK to save the surface then close out the CSI preferences
7. Go back to Reaper's main Preferences -> Control/OSC/Web screen
8. Click Add
9. Select Eucon from the dropdown and click ok to save