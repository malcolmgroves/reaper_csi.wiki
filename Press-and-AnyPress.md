A Message Generator that represents a control that sends a message when pressed, and optionally sends another message when released. 

It's defined using the following syntax:     
````Press 90 5e 7f 90 5d 00````      

where:
* 90 5e 7f is the message sent when the widget is pressed
* 90 5e 00 is the message sent when the widget is released (optional)

### Widget Definitions

Widget Play
	Press 90 5e 7f
WidgetEnd

Widget Shift
	Press 90 46 7f 90 46 00
WidgetEnd

The Play Widget has been declared without a Release message -- probably the most common definition type
The Shift Widget has been declared with a release message -- good for Shift/Option/Control/Alt, etc.

This way, the user can tailor the behaviour as necessary.

However it is often best to declare both if the Widget generates both.

Some Surfaces alternate their messages sends, sending a press on the first press, and a release upon a subsequent press. For these stubborn units, AnyPress is just the ticket.

AnyPress takes any message as a Press.
