
Zones are where we do two things:

* where we map the widgets defined in our mst files to the actions we want to perform when they are invoked (pressed, rotated, etc)
* where we group multiple action/widget mappings together into related groups. 

## Widget/Action Mappings

The widget/action mapping part is easy. Let's say we have a widget called PlayButton, and we want it to perform the Play action when pressed, we would simply use the following syntax in our zon file. 

````
PlayButton Play
````

However, we can't just have this sitting by itself. We need to put it inside a zone definition, usually along with other widgets performing related functions (say, the Stop, Record, FF, Rewind buttons, etc). Look at the next section to see that.


## Zones as Collections

For example, I might group a bunch of widgets together into a zone called MasterButtons, because the actions I am assigning to them are conceptually related:

````
Zone MasterButtons
	Track ToggleMapSelectedTrackFXMenu
	Send ToggleMapSelectedTrackSends
	Pan ToggleMapSelectedTrackFX
	Shift+Pan GoZone Home
	Plugin ToggleScrollLink
        ChannelLeft TrackBank -1
	ChannelRight TrackBank 1
	BankLeft TrackBank -20
	BankRight TrackBank 20
	Rewind Rewind
	FastForward FastForward
	Stop Stop
	Play Play
	Record Record
	F1 NextPage
ZoneEnd
````

As another example, I might define a zone called Channels which collects all my track faders and related widgets into a single group, again because for me they are all related to controlling my tracks. 
````
Zone Channel|1-8
	TrackNavigator
	DisplayUpper|  TrackNameDisplay
	TrackTouch+DisplayUpper|  TrackVolumeDisplay
	RotaryPush| GoZone PanWidth|
	Rotary| TrackPan 0
	RecordArm|  TrackRecordArm
	Solo|  TrackSolo
	Mute| TrackMute
	Select|  TrackUniqueSelect
	Shift+Select|  TrackRangeSelect
	Control+Select|  TrackSelect
	Shift+Control+Select| TogglePin
	Option+Select| TrackFolderDive
	Fader|  TrackVolume
	FaderTouch|  TrackTouch
ZoneEnd
````

Note the syntactic shortcut here of using |1-8 after the name. In this case the control surface must have 8 sets of faders, so this shortcut saves us from having t define each one individually. Everywhere int he Zone definition that you see the | character, it will get substituted the values from 1 to 8. 

We can also compose Zones together, so for example I might define a Zone called Home, which in addition to defining some widget/action mappings, also pulls in the MasterButtons and Channel zones above:

````
Zone Home
	OnTrackSelection MapSelectedTrackSendsToWidgets
	OnTrackSelection MapSelectedTrackFXToMenu
	IncludedZones
		MasterButtons 
		Channel|1-8
	IncludedZonesEnd
ZoneEnd
````

## Changing Zones
