If we want to use one or more Control Surfaces with CSI, we need to define what capabilities they have. ie. what controls they have on it (eg. buttons, faders, encoders, etc), what  feedback mechanisms they have (displays, lights, etc), etc. Note, this is nothing yet to do with what should happen when those buttons, etc are clicked, we're just defining what capabilities it has. 

We define this in a file with a .mst extension. Beyond the .mst extension, the rest of the filename is up to you, but it makes sense for it to reflect the model of controller. So for a BCF2000 control surface, I'd have a BCF2000.mst file, for a Launchpad Mini, I'd probably have a LaunchpadMini.mst. 

Here's a snippet from one of my .mst files:

```     
Fader1 Fader14BitFB e0 7f 7f  e0 00 00    
Fader2 Fader14BitFB e1 7f 7f  e1 00 00    
Fader3 Fader14BitFB e2 7f 7f  e2 00 00    
Fader4 Fader14BitFB e3 7f 7f  e3 00 00    
Fader5 Fader14BitFB e4 7f 7f  e4 00 00    
Fader6 Fader14BitFB e5 7f 7f  e5 00 00    
Fader7 Fader14BitFB e6 7f 7f  e6 00 00    
Fader8 Fader14BitFB e7 7f 7f  e7 00 00    
    
UserButton1 PressReleaseFB 90 30 7f  90 30 00    
UserButton2 PressReleaseFB 90 31 7f  90 31 00    
UserButton3 PressReleaseFB 90 32 7f  90 32 00    
UserButton4 PressReleaseFB 90 33 7f  90 33 00    
```    

You can see on each line we're specifying: 
* a name for the control, eg. Fader1, UserButton1, etc 
* a type, eg. [[Fader14BitFB]], [[PressReleaseFB]], etc
* whatever arguments are expected by the type, but in this example, they are midi message values expressed in hex (eg. 90 30 7f)

The [[Control Types]] page will give you more details on the types and arguments expected. 

## Note:
* Because the .mst file doesn't specify anything about behaviour, just surface capabilities, in theory anyone with the same model surface should be able to reuse the same .mst file, even if they want to assign different behaviours to those controls. eg. If I have a BCF2000, and so do you, in theory we can use the same .mst file. However, be careful here as if you have changed the configuration of your surface, it may be sending different midi messages, in which case someone else's .mst file may not work for you. 
* It's easy to forget that you're not controlling what the surface does in your MST. It is more accurate to say you are reflecting what it does. For example, if my surface isn't currently sending a message on button release, then defining it as a [[PressRelease]] control in your .mst won't magically make it start. Either edit the surface (if possible) to make it do that, or represent it in the .mst as a [[Press]]/[[PressFB]].