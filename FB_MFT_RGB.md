This feedback processor allows you to send specific color values to the MIDI Fighter Twister (MFTwister for short).

Let's say you've got a button widget called "Play" on your MFTwister, and it's at the address B1 0F 7F. You'd like RGB feedback to be sent to the MFTwister based on Reaper's playback state. To do that, setup your widget to look like this in the .mst file:

```` 
Widget Play
    Press B1 0F 7F
    FB_MFT_RGB B1 0F 7F
WidgetEnd
```` 

The color values that get linked to a particular action need to be setup in the .zon file.

Now, the MFTwister color settings are a little tricky. From Geoff, "the RGB table is such that any one colour (r, g, b) MUST be 0 AND any OTHER colour (r, g, b) MUST be 255 -- the third colour can vary in the range 1 - 255 or so -- the colour table is a bit quirky." So for any state (i.e. off/on), two of the 3 colors must be 0 and 255. 

Here's an example that goes from deep blue (off), to light blue (on). Colors need to appear in siggly brackets following the action, and you should include a space after the first bracket and before the last on. The first 3 numbers in the brackets are the RGB values for the off state. The second 3 numbers are the RGB values for the on state.

```` 
Zone "Buttons|"
        Play Play { 0 25 255 0 189 255 }
ZoneEnd
```` 

In this example, from an FX.zon, the MFTwister button will turn green when the effect is on, and red when bypassed. If you wanted green in the off state and red in the on state, you'd flip the order of the first-three numbers and second-three.
````
Zone "VST: AR-1 (Kush Audio)"
FocusedFXNavigator 
Toggle+Play FXParam "0" "Bypass" { 90 255 0 255 50 0 } 
ZoneEnd
```` 

Lastly, to save you the time and effort, here are approximations of the MIDI Fighter Twister Utility's color codes, adapted for use in CSI.

```` 
	               R	G	B
Navy Blue	       0	75	255
Dodger Blue	       0	145	255
Deep Sky Blue	       0	215	255
Aqua	               0	255	255
Spring Green	       0	255	135
Lime Green	       25	255	0
Bright Green	       90	255	0
Spring Bud	       165	255	0
Yellow	               242	255	0
Selective Yellow       255	188	0
Safety Orange	       255	115	0
Scarlet Red	       255	50	0
Tarch Red	       255	0	80
Hot Magenta	       255	0	225
Magenta	               255	0	255
Psychedelic Purple     240	0	255
Electric Purple	       165	0	255
```` 