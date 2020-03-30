Modifiers are a way to indicate that you want one control to perform different actions under different circumstances. For example, this could be when another button is pressed in combination with the control (like your keyboard behaving differently when you hold the Shift key down), or it could be when a button is held down for a longer period of time. 

## Global Modifiers

To avoid creating dependencies between zone files (where a control specified in one is referenced in another), there are a set of global modifiers available:
 
* Shift
* Option
* Control
* Alt

In your .mst file you can name one or more controls on your surface with whichever of these you wish to use:

````     
Widget Shift
	Press 90 46 7f 90 46 00
WidgetEnd

Widget Option
	Press 90 47 7f 90 47 00
WidgetEnd

Widget Control
	Press 90 48 7f 90 48 00
WidgetEnd

Widget Alt
	Press 90 49 7f 90 49 00
WidgetEnd  
````     

Now you can use them like this in any of your zone files, but for consistency, we should all put our modifiers in the "Buttons|" Zone, which is typically included in the "Home" Zone:

````   
Zone "Buttons|"
 	Shift Shift
        Option Option
        Control Control
        Alt Alt

 	Save Reaper 40026
	Shift+Save Reaper 40022

	Undo Reaper 40029
	Shift+Undo Reaper 40030
ZoneEnd
````    

Additionally, any widget can be defined to act as a modifier...

````   
Zone "Buttons|"
 	Zoom            Shift
	Rewind 		Rewind
	Shift+Rewind	Reaper 40042	//go to start of project
ZoneEnd
````   

...In the above example, the Zoom widget was defined within the zone to act as the Shift modifier. That Shift modifier can then be combined with other widgets like the Rewind button to trigger additional actions. In this case, pressing Zoom+Rewind will return to the start of the project.

Modifiers are global to a page, and as long as they are defined in a zone somewhere in that page, they can be used anywhere.

You can also combine them together, such as:

````    
Shift+Control+Option+Alt+SomeButton SomeAction    
````    
etc., but note that Shift+Control is the same as Control+Shift

**Tip:** If you've defined a Shift modifier, a quick press of that button will enter a latching mode where the Shift modifier will remain active until pressed again.

## Built-in Modifiers

There are also some modifiers that don't need to be defined in your .mst:

### Toggle
The toggle modifier alternates between min and max values. This is useful for things like mapping buttons to effect bypass parameters such as:

```` 
Toggle+SomeButton FXParam 0 "Bypass"
````    

### Invert 
Up is down, down is up, on is off, and off is on. Example: Reaper EQ FX bypass On means control surface EQ Active light should be Off.

```` 
Invert+SomeButton FXParam 16 "Bypass"
```` 

### Hold
A one-second hold of a button will result in a different action. For instance, pressing the "Click" button toggles the metronome, but holding the Click button opens the metronome settings. **Important:** for the Hold modifier to work, your button/widget must transmit release messages (otherwise, CSI will not be able to decipher between a hold and a button press). 

```` 
Click				Reaper 40364 		//Toggle metronome
Hold+Click			Reaper 40363		//Show metronome settings
````    

### TrackTouch
Touching a Fader for the Track will result in a different action. For instance, the display shows the Track Pan normally, but when the Fader is touched the display shows the Track Volume. When the Fader is released, the Track Pan is again shown.

```` 
FaderTouch|  			TrackTouch
DisplayLower| 			TrackPanDisplay
TrackTouch+DisplayLower| 	TrackVolumeDisplay
````    

### Stepping Through Parameters
If you want to step through a parameter using button presses, that can be done similar to how we can map [[Encoders|Encoder]] to stepped parameters. The VST parameters are in a range of 0 to 1, and the parameter steps can be entered in brackets (with a space after the opening bracket and before the closing one).

In this example, each "SomeButton" press will increment the tape type in IK Multimedia's Tape machines forward. And just to illustrate, when combined with a Shift modifier, you can increment the buttons in the opposite direction. 
```` 
SomeButton FXParam "3" "TapeType" [ 0.0 0.33 0.67 1.0 ]
Shift+SomeButton FXParam "3" "TapeType" [ 1.0 0.67 0.33 0.0 ] 
````

The parameter steps can even be in any order you want!  You could group like items together, like if you had ValhallaVintage verbs and wanted all the hall modes next to one another. You could even skip steps: let's say there's a mode in a plugin you hate, you could leave that step out entirely!    

Note: When incrementing steps upwards, CSI will return to the bottom of the list after the highest step. When incrementing downwards, CSI will stop at the bottom step. This behavior exists to prevent unwanted, potential jumps in volume. 