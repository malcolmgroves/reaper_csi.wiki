A Message Generator for use with surfaces whose buttons alternate between a press message (7f) on press, and on second press, a release message (00). Use AnyPress widgets for these types of surfaces. 

```` 
Widget BankLeft
	AnyPress 90 2e 7f
WidgetEnd
````

In case you're still not sure about when to use [[Press]] versus AnyPress, try this:

1. Open the CSI Learn mode in Reaper's Actions
2. Check the box to open the Input Monitor
3. Press the button on your surface once

Result: 
```` 
If you see two messages like 90 2e **7f** and 90 2e **00**, then use a Press widget.

If you only see one message like 90 2e **7f**, then press the button a second time...

     If the next message is also 90 2e **7f**, then you can use a Press widget.

     If the next message is 90 2e **00**, then you should use an AnyPress widget.
```` 