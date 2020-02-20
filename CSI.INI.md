As mentioned on the [[Installation]] page, the configuration of your CSI installation is ultimately stored in a file called csi.ini. 

Here's what mine looks like currently:
```
Page "HomePage" FollowMCP NoSynchPages NoTrackColoring { 75 255 166 }
MidiSurface "AlphaTrack" 8 8 "AlphaTrack.mst" AlphaTrack UseZoneLink NoAutoMapSends AutoMapFX NoAutoMapFXMenu NoAutoMapFocusedFX
MidiSurface "BCF2000Left" 10 10 "BCF2000.mst" BCF2000Left UseZoneLink NoAutoMapSends AutoMapFX NoAutoMapFXMenu NoAutoMapFocusedFX
MidiSurface "BCF2000Right" 2 3 "BCF2000.mst" BCF2000Right UseZoneLink NoAutoMapSends AutoMapFX NoAutoMapFXMenu NoAutoMapFocusedFX
MidiSurface "FCB1010" 1 2 "FCB1010.mst" FCB1010 UseZoneLink NoAutoMapSends AutoMapFX NoAutoMapFXMenu NoAutoMapFocusedFX
```

The line starting with "Page" defines, funnily enough, a Page. In this case I have one called HomePage, which is set to follow the Master Control Panel (MCP). I need to dig into this more, but my understanding is that this let's me set up bankable tracks, so my 16 faders on my BCF2000's can bank across many more tracks in Reaper. The current 16 tracks that they are mapped to are tinted with the colour defined after UseTrackColoring. 

All the lines that come after that, starting with MidiSurface, represent each of my control surfaces. If we look at one of them:

`MidiSurface "FCB1010" 1 2 "FCB1010.mst" FCB1010 UseZoneLink NoAutoMapSends AutoMapFX NoAutoMapFXMenu NoAutoMapFocusedFX`

From left to right, this states that:
* I have a control surface named FCB1010
* It sends MIDI into Reaper on channel 1
* It receives MIDI from Reaper on channel 2
* The controls it contains are defined in a file called FCB1010.mst (see [[Defining Control Surface Capabilities]])
* The zones it is part of are in a directory called FCB1010 under the Zones directory (see [[Defining Control Surface Behaviour]]
* UseZoneLink means if you use GoZone "someZone" it will send GoZone "someZone" to all surfaces -- this allows you to spread out complex plugins across multiple surfaces -- in this case, each surface has a Zone named "someZone", sending GoZone "someZone" on any surface sends GoZone "someZone" to all surfaces.
* AutoMapFX [[MapFocusedFXToWidgets]]
* AutoMapFocusedFX [[MapFocusedFXToWidgets]]
* AutoMapFXMenu - TBD
* AutoMapSends - TBD


