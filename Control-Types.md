# Control Types
 

## Faders

* Fader7Bit
* Fader7BitFB
* Fader14Bit 
* Fader14BitFB

## Buttons
* Press    
    Takes one argument, which is the message that will be sent on click of the control, eg:    
    ````RotaryPushG41 Press 90 18 7f````    
    
* PressFB
* PressRelease    
    Takes two arguments, the messages that will be sent on click and on release of the control, eg:    
    ````UpperButton1 PressRelease 90 20 7f  90 20 00````    
    
* PressReleaseFB

## Encoders