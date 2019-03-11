## Overview 
The CSI Project aims to let you integrate your hardware control surfaces into Reaper with a much higher level of control than is possible out of the box. If you're prepared to put in the effort to customise your configuration, you should be able to integrate one or more control surfaces (Surfaces from now on) into a single virtual Surface.

Right now it supports MIDI, but OSC support is planned.

## High-level Concepts

### Pages
Within CSI you can define one or more Pages, with each Page containing the configuration information for whatever Surfaces and Actions you want CSI to recognise. Only one Page can be active in Reaper at any time, [[but you can switch between Pages easily|Paging Actions]]. So for example, you might have a Recording Page and a Mixing Page, with the physical elements on your Surfaces (eg. buttons, faders, etc) mapped to different actions in each.

### Surfaces
Each Surface within your page is represented by 3 major pieces:

* [[MST file|Defining Control Surface Capabilities]]- the Surface Template file, which specifies the Surface's capabilities. ie. what elements it contains (eg. buttons, faders, encoders, lights, displays, etc), and what MIDI messages it sends and expects to receive.
* [[AXT file|Controlling Reaper]] - the Action Template file, which specifies how the Surface elements defined in the MST file are mapped to Actions
* [[FXT folder|Controlling Plugins]] - a folder structure containing a series of files defining how the Surface elements defined in the MST file will map to controls in you VST plugins

