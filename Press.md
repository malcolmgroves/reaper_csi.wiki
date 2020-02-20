A Message Generator that represents a control that sends a message when pressed, and optionally sends another message when released. 

It's defined using the following syntax:     
````Press 90 5d 7f 90 5d 00````      

where:
* 90 5d 7f is the message sent when the widget is pressed
* 90 5d 00 is the message sent when the widget is released (optional)

### Release Messages

While the above is factually correct, the recommendations on including Release messages in your Press definitions has changed a couple of times during the Alpha. It seems to have settled now, so the recommendation from Geoff is that if your widget sends a release message in the MIDI Monitor, consider declaring two widgets for it. 

eg.

````
Widget Shift
	Press 90 46 7f
WidgetEnd

Widget Shift_R
	Press 90 46 7f 90 46 00
WidgetEnd

Widget Play
	Press 90 5e 7f
	FB_TwoState 90 5e 7f 90 5e 00
WidgetEnd
```` 
In the above example, the Shift widget has been declared without a Release message, and then declared a second time with a release message, and an _R suffix after the name.

This way, the user can use the single message version most of the time (given most actions ignore the release message anyway, and having unnecessary messages flying around is not great for performance). However, in those less frequent occasions where they need to do something on release, they can use Shift_R.  
