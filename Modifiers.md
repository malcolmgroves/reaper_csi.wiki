Modifiers are a way to indicate that you want one control to perform different actions under different circumstances. For example, this could be when another button is pressed in combination with the control (like your keyboard behaving differently when you hold the Shift key down), or it could be when a button is held down for a longer period of time. 

## Global Modifiers

To avoid creating dependencies between .axt files (where a control specified in one is referenced in another), there are a set of global modifiers available:
 
* Shift
* Option
* Control
* Alt

In your .mst file you must name one or more controls on your surface with whichever of these you wish to use:

````     
Shift PressRelease 90 46 7f 90 46 00    
Option PressRelease 90 47 7f 90 47 00    
Control PressRelease 90 48 7f 90 48 00    
Alt PressRelease 90 49 7f 90 49 00    
````     

Now you can use them like this in any of your .axt files:

````     
Save Reaper 40026 // Save    
Shift+Save Reaper 40022 // Save As    
    
Select6 TrackUniqueSelect    
Shift+Select6 TrackRangeSelect    
Control+Select6 TrackSelect    
````    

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