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

Now you can use them like this in any of your zone files:

````   
Zone Buttons
 	Shift Shift
 	Save Reaper 40026
	Shift+Save Reaper 40022

	Undo Reaper 40029
	Shift+Undo Reaper 40030
ZoneEnd
````    


> Notice that I included the first line above (Shift Shift) to have the Shift modifier recognised in this Zone. Apparently I shouldn't need to do this. Modifiers are meant to be global to a page, and as long as they are defined in a zone somewhere in that page, they should be able to be used anywhere. However, I couldn't get mine to be recognised until I added this line into the zone. Try it without it, but if it doesn't seem to work, add this line in and see how you go. 




You can also combine them together, such as:

````    
Shift+Control+Option+Alt+SomeButton SomeAction    
````    
etc., but note that Shift+Control is the same as Control+Shift

## Built-in Modifiers

There are also some modifiers that don't need to be defined in your .mst:

* Toggle - does opposite of last press
* Invert - on is off and off is on -- e.g. Reaper EQ FX bypass On means control surface EQ Active light should be Off
* Hold - 1 second long press
* Press - when a widget is declared as [[Press with a Release message|Press]], but you don't want the action to be re-done on release, modify it in the zone file with Press, rather than changing the MST to declare it with only a Press message. 