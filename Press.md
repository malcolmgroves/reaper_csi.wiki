Message Generators that send a message when pressed, and optionally send another message when released. 

Defined using the following syntax:     
````Press 90 5e 7f 90 5e 00````      

where:
* 90 5e 7f is the message sent when the widget is pressed
* 90 5e 00 is the message sent when the widget is released (optional)

### Widget Definitions
````
Widget Play
	Press 90 5e 7f
WidgetEnd
````

The Play Widget has been declared without a Release message -- by far the most common definition type.

````
Widget Shift
	Press 90 46 7f 90 46 00
WidgetEnd
````

The Shift Widget has been declared with a Release message -- good for Buttons you plan to use for Shift/Option/Control/Alt, etc.

### When to Declare Release Messages?
The current recommendation is to only declare release messages for buttons you plan on using as Shift, Alt, Ctrl, or Option modifiers. For all other press widgets, including a release modifier can result in a double triggering of an action (e.g. Reaper and FX.zon actions) and is therefore not recommended.

### What is AnyPress ?
A Message Generator for use with surfaces whose buttons alternate between a press message (7f) on press, and on second press, a release message (00). Use AnyPress widgets for these types of surfaces. 

```` 
Widget BankLeft
	AnyPress 90 2e 7f
WidgetEnd
````

In case you're still not sure about when to use Press versus AnyPress, try this:

1. Open the CSI Learn mode in Reaper's Actions
2. Check the box to open the Input Monitor
3. Press the button on your surface once

**Result:**

If you see two messages like 90 2e 7f and 90 2e 00, then use a Press widget.

If you only see one message like 90 2e 7f, then press the button a second time...

* If the next message is also 90 2e 7f, then you can use a Press widget.

* If the next message is 90 2e 00, then you should use an AnyPress widget.
