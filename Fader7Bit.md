Represents a Fader that represents its current position using a 7bit value (ie. 128 possible values). 

It's defined using the following syntax:     
```Fader1 Fader7Bit b0 09 7f  b0 09 00```      

where:
* Fader1 is the name
* Fader7Bit is the type of the control you want to use to represent it
* b0 09 7f is the maximum value in the range of positions
* b0 09 00 is the minimum value in the range of positions

For the last two arguments, a message will be sent between b0 09 00 and b0 09 7f representing the current position of the fader.