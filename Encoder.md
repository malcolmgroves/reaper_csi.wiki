Encoders are typically referred to as "Endless Rotary" knobs (i.e. knobs with no absolute begin and end positions). While CSI typically requires the use of [[Fader7Bit]] widgets for traditional rotary knobs that communicate absolute start and end values, Encoders are different in that they communicate a relative change in value (i.e. it sends one value when it is increasing and one when it is decreasing).

One large benefit of encoders versus traditional Rotary knobs that would use a [[Fader7Bit]] widget, is that encoders typically allow for much higher resolution than 7bit MIDI.

As of February 23, 2020, CSI has three types of Encoder widgets: 1) Encoder, 2) EncoderPlain, and 3) EncoderPlainReverse. Determining which option is better for you may require some experimentation. but start with the standard Encoder widget and see how that works for you. If you find, for example, that the resolution is simply too fine and you're turning too much with very little response from the parameter, try the EncoderPlain widget as an alternative.

Here's an example of a typical MCU **Encoder** widget in CSI.
```
Widget Rotary1
	Encoder b0 10 7f
	FB_Encoder b0 10 7f
WidgetEnd
```

And here's an example of an **EncoderPlain** widget. Notice this device uses FB_Fader7Bit for feedback. Which feedback method works best may vary based on the surface and could require some trial and error.  
```
Widget Rotary1
	EncoderPlain b0 00 7f
	FB_Fader7Bit b0 00 00
WidgetEnd
```

**EncoderPlainReverse** is the third type. This is the same as EncoderPlain, but the direction is reversed (hence the name). This was created because at least one surface, the MIDI Fighter Twister, results in inverted values when using EncoderPlain. In order to simplify the mapping and preventing the need to add an invert modifier to every .zon control, a third encoder type was created for encoders like these. 

Here's the same widget, using EncoderPlainReverse instead:
```
Widget Rotary1
	EncoderPlainReverse b0 00 7f
	FB_Fader7Bit b0 00 00
WidgetEnd
```


### Notes:
- When trying to decide if a Surface control should be represented using [[Fader7Bit]] or [[Encoder]], look at what values are actually being sent by the Surface. [[Fader7Bit]] expects an absolute value, whereas [[Encoder]] expects an increment/decrement value. See [this comment from MixMonkey on the forum](https://forum.cockos.com/showpost.php?p=2106087&postcount=2732):

    *Use the CSI MIDI in monitor to see what's actually being sent.*     
    *If you see a single value being sent when you turn the control clockwise and another when the control is turned anti-clockwise, go with Encoder.*    
    *If you see a range of values sent when you turn the control (increasing in one direction, decreasing in the other) go with Fader7Bit.*    

- Encoder "acceleration" is planned for a future CSI release, but does not yet exist as of February 21st, 2020.