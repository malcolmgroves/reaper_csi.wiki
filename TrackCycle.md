GAW - This is superseded by GoZone and should be removed


The TrackCycle Action allows you to define a number of Track Actions to be controlled by a single Surface element, and then cycle through them using another Surface element.  

## Syntax
````    
  RotaryG31 TrackCycle RotaryPushG31 "TrackPan 0" "TrackPanWidth 1"    
````     

In this case we are defining the Actions that will be executed when the RotaryG31 is turned. There are two actions: TrackPan and TrackPanWidth, and we'll switch between them using the RotaryPushG31 control. 

So initially the Rotary will be controlling TrackPan. If we push down on the Rotary, it will now switch to controlling TrackPanWidth. Push down again and it will switch back to TrackPan. 

We could of course define more than two, say Pan, Width, Depth, etc.