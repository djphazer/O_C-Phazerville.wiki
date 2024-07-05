You can find links to documentation for (almost) every single O_C function on this page.

**[Full PDF Manual 🗐](https://drive.google.com/file/d/1vHzAUG-yznWaD2wKO5yT4EoQFyG3BZsm/view)** compiled by Saverio Paiella (June 20, 2024)

[Download a **Release**](https://github.com/djphazer/O_C-Phazerville/releases) or [Request a **Custom Build**](https://github.com/djphazer/O_C-Phazerville/discussions/38).

***

[[Read the docs for all Apps and Applets|App-and-Applet-Index]]

[[List of Hemisphere gestures / Button combos|Hemisphere-Gestures]]

***

# Phazerville Suite
Thanks for checking out my firmware. I've basically tried to hoard all the notable Apps and Applets in one repo! All the full-screen apps from [Hemisphere](https://github.com/Chysn/O_C-HemisphereSuite/wiki) are here, plus all of the [stock O&C firmware](https://ornament-and-cri.me/user-manual-v1_3/) apps and a few new ones, albeit in limited combinations depending on which .hex file you grabbed from the [Release page](https://github.com/djphazer/O_C-Phazerville/releases).

You can request a **Custom Build** for Teensy 3.2 with a simple bot command on [this discussion post](https://github.com/djphazer/O_C-Phazerville/discussions/38).

Read a bit about my [[Development Philosophy|_Philosophy]] to understand my motives behind this project.

## For First Time Ornament and Crime Users

Ornament and Crime is a Polymorphic CV Generator — a swiss army knife of eurorack control voltage. It can perform as a sequencer, envelope generator, quantizer, and [_much_ more](#apps-and-applets-by-function) via its many apps and applets.

o_C is a **collaborative open-source project** originated by Patrick Dowling, mxmxmx, and Tim Churches, and extended by many contributors. The **Phazerville** firmware optimizes the code base so that more apps can fit on the original hardware (in their many forms — see [Build Choices](#build-choices)), and paves the way for new hardware with Teensy 4.1 compatibility.

Some apps and Hemisphere applets have special behaviour for the various encoders and buttons (and encoder buttons), which *should* be noted somewhere in these docs. If your encoders don't rotate the way you expect, you can flip the behaviour of one, the other, or both as part of the `Setup / About` calibration routine.

Full screen apps in Phazerville are mostly from the original Ornament and Crime firmware, with a few notable additions ([[Calibr8or|Calibr8or]] and [Passencore](https://llllllll.co/t/passencore-chord-ornament-music-theory-crime/45925)). Each of the full screen apps takes advantage of all inputs and outputs in their own way, which is usually configurable.

Hemisphere splits the screen into two halves: each side available to load any one of [[a long list of applets|App-and-Applet-Index]]. On o_C hardware with inputs and outputs arranged in 3 rows of 4 columns (i.e. most 8hp units), the I/O corresponding to an applet should be in line with that half of the display. If you're coming from any of the other Hemisphere forks, note that many of the applets have been upgraded for additional flexibility and functionality, and several are brand new.

In Phazerville, Hemisphere also allows you to remap the software trigger and CV inputs to any of the hardware inputs, or even the outputs (i.e. internal routing between hemisphere — see [[Input Mapping|Hemisphere-Config#input-mapping-page-3]]). You can also create complex clocking with per-channel trigger multiplication or division when using the internal clock (see [[Clock Set-Up|Clock-Setup]]).

Also available are Applet state [[presets|Hemisphere-Config#presets-floating-menu]] (which may be loaded via MIDI CC), [[cursor and screen saver preferences|Hemisphere-Config#general-settings-page-1]], and a suite of [[quantizer settings|Hemisphere-Config#quantizer-setup-page-2]] — all accessible in the multi-page Hemisphere [[Config|Hemisphere-Config]] menu (long-press DOWN button).

## Build Choices

By default, all builds include **Hemisphere**, **Pong**, and the **Scale** & **Waveform Editor**s, plus a selection of different Apps mentioned in the release notes.

Files with "**+VOR**" are only for **Plum Audio / 4ROBOTS** hardware variants equipped with a _Variable Output Range_ circuit - O&C Plus, 1uO_c, & OCP X.

Standard 8HP uO_C, After Later uO_C 1U, or full-size 14HP O_C modules should be installed _without_ VOR - your outputs will behave strangely if you do!

_sideNOTE:_ If applets like Stairs, Carpeggio or Shredder appear unresponsive, you might need to [calibrate your ADC](https://www.youtube.com/shorts/AIadpDclP7M) to eliminate an offset on the inputs. This can be done without a fancy multimeter - go to the **Setup / About** app and just skip all the other Calibration steps.

You can reverse the scrolling direction of either/both of your encoders via the **Setup / About** app at the end of the Calibration process.

## Presets for Hemisphere
Applet settings are not remembered unless you store to a Preset, or turn on Auto Save - both are inside **[[Hemisphere Config|Hemisphere-Config]]**. When storing a Preset, it immediately triggers an EEPROM Save (with a potential 2ms interruption, fyi) so there is no need to also long-press-save on the main menu.

## Hemisphere Gestures

|  Action      |               Gesture            |               Notes            | 
| ------ | :------------------------------: | :------------------------------: | 
| **[[Open Clock / Trigger Setup\|Clock-Setup]]**   | Press both UP + DOWN buttons together  | Adjust internal BPM, swing, external sync, and per-trigger clock mult/div; remap trigger inputs (also available within the [[Config\|Hemisphere-Config]]); and manually perform triggers.   |
| **Cycle Internal Clock state** |  Long-press LEFT Encoder  | Stop -> Arm (play on next input trigger) -> Start |
| **[[Hemisphere Config\|Hemisphere-Config]]**   | Long-press DOWN button (scroll pages with LEFT encoder, scroll options with RIGHT encoder) | Load/save presets; adjust trigger length; select screensaver and cursor mode; toggle auto-MIDI out; trigger and CV input mapping; quantizer settings; applet filtering |
| **AuxButton** | _**Highlight parameter for editing**_, press select button (UP or DOWN, depending on Hemisphere) | This gesture is only enabled in certain applets for secondary functions. Use it to mute/unmute steps in DivSeq, SequenceX, Seq32, etc.; re-randomize sequences in Shredder; and transpose octaves in the pop-up quantizer menu |
| **Invoke screensaver** | Long-press UP button | Global |
| **Return to main menu** | Long-press RIGHT encoder | Global, execution continues in the background. |
| **[[Save Settings to EEPROM\|EEPROM-Save]]** | Long-press RIGHT encoder _again_ while on main menu | |
| _Easter Egg_ | Press the LEFT encoder while on the main menu to find the secret Debug Screen! | |

### VOR Gestures
_[Variable Output Range compatible hardware only]_
* **Start/ stop clock:** press VOR button
* **Cycle VBias offset (-5V, -3V, 0V):** Press LEFT and RIGHT encoders together