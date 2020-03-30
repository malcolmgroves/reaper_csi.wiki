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

### What is AnyPress ?
Some Surface Buttons alternate their message sends, sending a Press on the first Button press, and a Release upon a subsequent Button press (aka latching). For these stubborn units, AnyPress is just the ticket.

AnyPress takes any Button message as a Press.

````
Widget Play
	AnyPress 90 5e 7f
WidgetEnd
````
