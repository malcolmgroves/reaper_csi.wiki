Several [[control types]] have support for feedback. These include [[PressFB]], [[PressReleaseFB]], [[Fader7BitFB]] and others. 

What this means conceptually is that the control has the ability to display its status on the surface, often through light(s) or its physical position (in the case of say a motorised fader).

It is important to understand how this works in practise.

Let's say we have a button defined in our [[MST file|Defining Control Surface Capabilities]] that has an LED light to indicate its status.    
```UpperButton1 PressFB 90 20 7f  90 20 00```

Then in our [[AXT file|Defining Control Surface Behaviour]], we bind it to our [[TrackMute]] action.     
```UpperButton1 TrackMute```

Here's the best case flow of what happens when we press the button on the surface:
* Press the button
* Surface sends the 90 20 7f message to CSI
* CSI attempts to mute the track in Reaper
* CSI then queries Reaper to see if the track is currently muted (eg. if the attempt to mute it worked)
* assuming it is muted, it then sends the 90 20 7f message back to the surface, instructing it to turn the light on

At some point in the future, the track becomes unmuted (either by pressing the button again as above, or through the Reaper GUI)

* CSI sends the 90 20 00 message back to the surface, instructing it to turn the light off

## Note:
* It's important to understand it's not the surface deciding when to turn the light on or off. It's doing it in response to a message from CSI. We don't want the surface managing the state of the buttons, that responsibility belongs to Reaper/CSI.
* Also notice that the first message given as an argument is performing double duty here. The first argument is both the message received by CSI to indicate the button has been pressed, and also the message sent back to the surface requesting it to show feedback for the ON state (eg. turn the light on). The second argument is the message sent back to the surface requesting it to show feedback for the OFF state (eg. turn the light off)
