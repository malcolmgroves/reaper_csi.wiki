The cunningly named NoAction action, does nothing. 
 
I'll just pause for a second while that sinks in. 

Now, contrary to what you might be thinking, this can be really useful. 

Let's say you [[GoZone|Zone-Actions]] from one zone (Zone A) to another zone (Zone B). As discussed on the [[Zones]] page, this effectively overlays Zone B over the top of Zone A. Any widgets mapped in Zone B will no longer perform the actions defined for them in Zone A, while any others not mentioned in Zone B will keep doing what Zone A set them up to do. 

However, what if you want to stop this behaviour? Maybe in Zone B, we don't want a particular widget doing what it was defined to do in Zone A, but we don't have anything in particular we want it to do instead. For example, perhaps in Zone A I have the transport controls mapped to widgets, but in Zone B I want to "disable" these mappings?

In that case, map them to NoAction in Zone B and they will defiantly ignore your presses until you [[GoZone|Zone-Actions]] back to Zone A.