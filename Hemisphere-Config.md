Long-press DOWN button to enter the Hemisphere Configuration menu. Short-press UP or DOWN button to exit.

As of v1.7.1, the config menu is split into several pages. Rotate LEFT encoder to jump to different pages. Use RIGHT encoder to move the cursor and push to edit.

* **Floating Menu:** [[Presets|Hemisphere-Config#presets-floating-menu]]
* **Page 1:** [[General Settings|Hemisphere-Config#general-settings-page-1]]
* **Page 2** [[Quantizer Set-Up|Hemisphere-Config#quantizer-setup-page-2]]
* **Page 3:** [[Input Mapping|Hemisphere-Config#input-mapping-page-3]]
* **Page 4:** [[Applet Filtering|Hemisphere-Config#applet-filtering-page-4]]

See also: [[Clock Set-Up|Clock-Setup]]

## Presets (floating menu)
The first three options are **Load**, **Save**, and **(auto)**. Rotate either encoder to select, push to start. Press UP or DOWN buttons to cancel. Both applets (plus Clock Setup) with their state are recalled, along with the rest of the Config options on this page.

![Screenshot 2024-06-13 14-10-47](https://github.com/djphazer/O_C-Phazerville/assets/109086194/c1413c95-627c-40d2-88ff-79b00829f31b)
![Screenshot 2024-06-13 14-13-35](https://github.com/djphazer/O_C-Phazerville/assets/109086194/9343eb3d-77d8-41fa-ba64-b616aa35d544)

### Load Presets via MIDI PC
Sending MIDI Program Change messages to Channel 1 will load the corresponding preset
Value 0: Preset A
Value 1: Preset B
Value 2: Preset C
Value 3: Preset D

### **Auto-save**

New in v1.6.999

If enabled, settings are automatically stored in the last loaded Preset when the screensaver is invoked, or when loading the main App menu via Right Encoder Long-press. (You can set the screensaver timeout as low as 1 minute in Calibration)

![Screenshot 2024-06-13 14-11-00](https://github.com/djphazer/O_C-Phazerville/assets/109086194/a80339d8-373c-41e2-bcd6-7f4782c05262)

As of v1.6.999, when storing a Preset, settings are immediately written to EEPROM - no need to manually do an [[EEPROM Save]], unless you need to save changes to global patterns, etc. Combined with Auto-save, this can result in frequent EEPROM writes... (only 100,000 write cycles are guaranteed, so use at your own risk!)

## General Settings (page 1)
![Screenshot 2024-06-13 14-11-32](https://github.com/djphazer/O_C-Phazerville/assets/109086194/34eed3aa-3307-4734-90d4-a6e65442d4af)

### Trigger Length
This sets the pulse width (in milliseconds, approximate) for applets that generate simple triggers, such as **EuclidX** or **TrigSeq**. The old default was close to 3ms, but some modules may require longer pulses.

### Screensaver
Options are:
* [blank]
* Meters
* Scope
* Zips (or "Stars" in Teensy 4.x builds)

### Cursor Wrap
As of v1.7, most applets use a **modal** edit cursor - rotate to move cursor, push to toggle editing, rotate to edit, push to toggle editing. (Legacy cursor mode has been removed.)

The "Cursor" config option determines whether the cursor will **wrap** around or not when moving it.

### Auto MIDI Output
(Experimental) When enabled, MIDI messages are sent automatically based on applet outputs. By default, the Left Hemisphere outputs on Channel 1, and the Right Hemisphere on Channel 2 (configurable with the [[MIDI-Out]] applet). Outputs A/C are interpreted as Note values, and B/D as gates for NoteOn/NoteOff.

## Quantizer Setup (page 2)
![Screenshot 2024-06-13 14-11-46](https://github.com/djphazer/O_C-Phazerville/assets/109086194/d6003d04-abc3-4502-a377-1b501173ee8d)
![Screenshot 2024-06-13 14-12-03](https://github.com/djphazer/O_C-Phazerville/assets/109086194/865b4089-79c7-4c39-a9cb-e1e3e2d8350d)

There are 8 global quantizer engines, each with a **Scale**, **Root Note**, and **Octave** setting. An encoder push will open the popup editor. Use left encoder to change Scale, right encoder for Root Note, and UP/DOWN select buttons to jump octaves. Push either encoder again to exit.

Currently, settings for the first 4 quantizers can be reliably saved with [[Calibr8or]]. Some applets may also save/restore quantizer settings, but this may change.

## Input Mapping (page 3)
![Screenshot 2024-06-13 14-12-20](https://github.com/djphazer/O_C-Phazerville/assets/109086194/cb3b940c-c975-43ce-af30-54436ed1297b)

Every applet has 2 trigger inputs and 2 CV inputs. Here, you can remap which physical inputs are routed to the applet's logical inputs. The trigger map settings also appear in [[Clock Setup]].

## Applet Filtering (page 4)
![Screenshot 2024-06-13 14-13-01](https://github.com/djphazer/O_C-Phazerville/assets/109086194/b6a3abf1-fad8-4ed5-a40c-0316b406a9dc)

(Proof-of-concept, settings are not saved, only first 64 applets are actually listed.)

This is a full list of all the applets. Right encoder push will toggle visibility of the selected applet. Left encoder push inverts the entire list. When an applet is hidden (unchecked), it is simply skipped when switching applets on the main view.