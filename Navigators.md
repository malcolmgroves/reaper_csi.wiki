Navigators provide the context for the Actions triggered within our Zone. 

For example, if we’ve got a Fader widget bound to the TrackVolume action, which track will it change the Volume on? The selected track? The Master Track? 

````
Zone “MyWidgets”
    Fader TrackVolume
EndZone
````

Well, the answer depends on which Navigator we associate with the Zone:

````
Zone “MyWidgets”
    SelectedTrackNavigator
    Fader TrackVolume
EndZone
````

Using the SelectedTrackNavigator will mean that the actions in that Zone act in the context of the currently selected track. Our Fader will change the selected track’s volume, TrackPan would alter that tracks Pan settings, etc. SelectedTrackNavigator is especially useful for tasks like setting the automation mode, record arming, or toggling input monitoring states for the selected track if, for instance, your surface doesn't have multiple sets of buttons for these actions for each channel. SelectedTrackNavigator is how that one Read or Write knob can be setup to work on an 8-fader surface (those buttons would set the automation mode for the selected track only).

````
Zone “MyWidgets”
    MasterTrackNavigator
    Fader TrackVolume
EndZone
````

Alternatively, using a MasterTrackNavigator means all those same actions act in the context of the Master Track. TrackVolume, TrackPan, etc will all affect the Master Track, regardless of which tracks are selected.

## Available Navigators
Available navigators include:

* SelectedTrackNavigator
* TrackNavigator
* MasterTrackNavigator