The zip file that contains the files includes some basic install info in a README, but I've expanded this page based on posts in the forum:


1. Find the Reaper resource path by running the Reaper Action: Show REAPER resource path in finder (or Windows equivalent). This is important as the folder may be different between different installs, Portable installs, etc.
2. Put the CSI folder in the Reaper resource path.
3. This step depends on your Operating System: 
   * On Mac, put the reaper_csurf_integrator.dylib in the folder named UserPlugins in the Reaper resource path (the one you found by running the action above).
   * On PC, the dll in — Program Files\Reaper 4 (x64)\Plugins\ for 64 bit or the equivalent for 32 bit. Make sure you use the correct dll for 64\32 bit
4. Start Reaper (hopefully it starts without any issues. If not you might have to install the Microsoft Visual C++ 2017 runtime [32bit](https://aka.ms/vs/15/release/VC_redist.x86.exe) | [64bit](https://aka.ms/vs/15/release/VC_redist.x64.exe)) 
5. In Reaper go to Options>Preferences (or just Ctrl+P) (a new window will appear)
6. Scroll down to the bottom and click on Control/OSC/web
7. In the window click on add" (a new window will open)
8. Click on the empty box beside "control surface mode" and select Control Surface Integrator (this will now show the setting for CSI)
9. Tick "Midi in", (This will show you midi debug info from your surface later)
10. In Pages Click "GreenPage" (this will auto fill the Surfaces window)
11. if you are just using one surface controller you can delete "GreenControl" "GreenMix2" and "GreenConsole" then click "edit" to edit "GreenMix1" (a new window will appear)
12. You can change the Name to something more relevant to your surface if you wish.
13. "Channels" is set to "8" by default. Change this to whatever number of channels your Surface has (example: the Mackie MCU has 9 channels 8xChannels + 1xMaster = 9) 
14. Select your midi in and midi out ports (however you have your surface plugged into your computer).
15. At this point you don't need to worry about the templates, best bet is to set them all as "MCU".
16. "OK" everything
17. While still in Options|Preferences, go to MIDI Devices and make sure the Surfaces you wish to use with CSI are Disabled for both Input and Output. 

Back on the main Reaper window, you should now be able to turn a knob, push a button or move a fader and see the MIDI In window pop up to show you the message received by CSI. If so, we're now ready to start [[defining our control surface capabilities|Defining Control Surface Capabilities]] 

## Notes:
* The information entered in steps 9 through 15 are stored in CSI.ini in your CSI folder. Once you're comfortable, it's sometimes easier to edit this information directly in this file. 