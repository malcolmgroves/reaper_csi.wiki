The [zip](https://stash.reaper.fm/v/36903/CSI%20alpha.zip) that contains the CSI files includes some basic install info in a README, but I've expanded this page based on posts in the forum:


1. Find the Reaper resource path by running the Reaper Action: Show REAPER resource path in finder (or Windows equivalent). This is important as the folder may be different between different installs, Portable installs, etc.
2. Put the CSI folder in the Reaper resource path.
3. This step depends on your Operating System: 
   * On Mac, put the reaper_csurf_integrator.dylib in the folder named UserPlugins in the Reaper resource path (the one you found by running the action above).
   * On PC, the dll in — Program Files\Reaper 4 (x64)\Plugins\ for 64 bit or the equivalent for 32 bit. Make sure you use the correct dll for 64\32 bit
4. Start Reaper (hopefully it starts without any issues. If not you might have to install the Microsoft Visual C++ 2017 runtime [32bit](https://aka.ms/vs/15/release/VC_redist.x86.exe) | [64bit](https://aka.ms/vs/15/release/VC_redist.x64.exe)) 
5. In Reaper go to Options>Preferences (or just Ctrl+P) (a new window will appear)
6. Scroll down to the bottom and click on Control/OSC/web
7. In the window click on "Add" (a new window will open)
8. Click on the empty box beside "control surface mode" and select Control Surface Integrator (this will now show the setting for CSI)
9. There are a number of Surfaces in the right hand panel -- they are examples -- you can delete them, but before you do, you might want to pick the Surface most like yours and click on Edit -- you can then get a feel for how things are set up.
10. Click "Add Midi" or "Add OSC".
11. Select your midi in and midi out ports (however you have your surface plugged into your computer), or your Remote IP, OSC in port, and OSC out port (however your OSC device is configured).
12. At this point you don't need to worry about the templates, best bet is to set them all as "MCU".
13. "OK" everything.
14. While still in Options|Preferences, if your device is Midi, go to MIDI Devices and make sure the Surfaces you wish to use with CSI are Disabled for both Input and Output. 

Back on the main Reaper window, run the Reaper Action No-op (65535) to get the Learn Window.
Click on "Monitor input from Surfaces". 
Close the Learn Window.

You should now be able to turn a knob, push a button or move a fader and see the ReaConsole window pop up to show you the message received by CSI. If so, we're now ready to start [[defining our control surface capabilities|Defining Control Surface Capabilities]] 

## Notes:
* The information entered in steps 9 through 12 are stored in CSI.ini in your CSI folder. Once you're comfortable, it's sometimes easier to edit this information directly in this file. 