## Overview 
The CSI Project aims to let you integrate your hardware control surfaces into Reaper with a much higher level of control than is possible out of the box. If you're prepared to put in the effort to customise your configuration, you should be able to integrate one or more control surfaces (Surfaces from now on) into a single virtual Surface.

It supports MIDI, OSC, and EuCon. So far I've only used the MIDI support, so this wiki focuses on that, but as I explore OSC more I'll update it. 

## High-level Concepts

### Pages
Within CSI you can define one or more Pages, with each Page containing the configuration information for whatever Surfaces and Actions you want CSI to recognise. Only one Page can be active in Reaper at any time, [[but you can switch between Pages easily|Paging Actions]]. So for example, you might have a Recording Page and a Mixing Page, with the physical elements on your Surfaces (eg. buttons, faders, etc) mapped to different actions in each.

### Surfaces
Each Surface within your page is represented by 2 major pieces:

* [[MST/OST file|Defining Control Surface Capabilities]]- the Surface Template file, which specifies the Surface's capabilities. ie. what elements it contains (eg. buttons, faders, encoders, lights, displays, etc), and what MIDI/OSC messages it sends and expects to receive.
* [[Zone file|Defining Control Surface Behaviour]] - Zone files can define a couple of different behaviours:
  * [[Controlling Reaper|Zones]] - how the Surface elements defined in the MST/OST file are mapped to Actions
  * [[Controlling Plugins| FX Zones]] - how the Surface elements defined in the MST/OST file will map to parameters in you VST plugins

