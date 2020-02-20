A Message Generator that represents a control that sends a message when pressed, and optionally sends another message when released. 

It's defined using the following syntax:     
````Press 90 5d 7f 90 5d 00````      

where:
* 90 5d 7f is the message sent when the widget is pressed
* 90 5d 00 is the message sent when the widget is released (optional)

### Release Messages

dd

### Notes:
- If your Button only sends one message (ie. nothing when released) then leave the second message out. 
- However, if it does send a message on release, it's best practice to include it, even if you don't want to map an action to the release. This way the .mst file represents the true capabilities of the surface, and you can use the [[Press Modifier|Modifiers#built-in-modifiers]] in your zone if you want to ignore the release in certain circumstances. 