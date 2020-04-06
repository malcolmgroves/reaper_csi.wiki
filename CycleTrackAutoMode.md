Use the CSI action CycleTrackAutoMode when you're looking to cycle through the various automation modes in Reaper.

Here Shift+RecordArm will select the track and cycle through the various automation modes.
```` 
	Shift+RecordArm|  	TrackUniqueSelect
	Shift+RecordArm|	CycleTrackAutoMode [ 0 1 3 2 4 5 ]
```` 

Note from Geoff: you can rearrange the order if you like, just make sure the last number is larger than the first number or it won't cycle. For reference, here is the mapping of the TrackAutoMode action to Reaper automation modes.

Now, if your surface has displays and you'd like to see the name of the automation mode briefly appear on the surface that can be done by adding the name of the display widget after the CSI action. In the below example, I'm using the upper display of an MCU device to show the automation mode.

```` 
	Shift+RecordArm|	CycleTrackAutoMode DisplayUpper| [ 0 1 3 2 4 5 ]
```` 
 
Lastly, for easy reference, here is the mapping of the various automation modes.
```` 
TrackAutoMode 0 	//TrimRead
TrackAutoMode 1 	//Read
TrackAutoMode 2 	//Touch
TrackAutoMode 3 	//Write
TrackAutoMode 4 	//Latch
TrackAutoMode 5 	//LatchPreview
```` 