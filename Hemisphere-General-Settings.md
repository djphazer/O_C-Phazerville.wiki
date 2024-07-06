## Page 1: General Settings

The first full-screen page in the [[config menu|Hemisphere config]] (after the floating [[presets menu|hemisphere presets]]) is for General Settings

![Screenshot 2024-06-13 14-11-32](https://github.com/djphazer/O_C-Phazerville/assets/109086194/34eed3aa-3307-4734-90d4-a6e65442d4af)

### Trigger Length
This sets the pulse width (in milliseconds, approximate) for applets that generate simple triggers, such as **EuclidX** or **TrigSeq**. The old default was close to 3ms, but some modules may require longer pulses.

***

### Screensaver
Options are:
* [blank]
* Meters
* Scope
* Zips (or "Stars" in Teensy 4.x builds)

***

### Cursor Wrap
As of v1.7, most applets use a **modal** edit cursor - rotate to move cursor, push to toggle editing, rotate to edit, push to toggle editing. (Legacy cursor mode has been removed.)

The "Cursor" config option determines whether the cursor will **wrap** around or not when moving it.

***

### Auto MIDI Output
(Experimental) When enabled, MIDI messages are sent automatically based on applet outputs. By default, the Left Hemisphere outputs on Channel 1, and the Right Hemisphere on Channel 2 (configurable with the [[MIDI-Out]] applet). Outputs A/C are interpreted as Note values, and B/D as gates for NoteOn/NoteOff.