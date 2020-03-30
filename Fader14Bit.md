A Message Generator that represents a control that measures its current position using a 14 bit value (ie. 16384 possible values). 

It's defined using the following syntax:     
```Fader14Bit e0 7f 7f b0 00 00```      

where:
* e0 7f 7f is the maximum value in the range of positions
* e0 00 00 is the minimum value in the range of positions

A message will be sent between e0 00 00 and e0 7f 7f representing the current position of the fader.
