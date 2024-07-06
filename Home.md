# Phazerville Suite
Thanks for checking out my firmware. I've basically tried to hoard all the notable Apps and Applets in one repo! All the full-screen apps from [Hemisphere](https://github.com/Chysn/O_C-HemisphereSuite/wiki) are here, plus all of the [stock O&C firmware](https://ornament-and-cri.me/user-manual-v1_3/) apps and a few new ones, albeit in limited combinations depending on which .hex file you grabbed from the [Release page](https://github.com/djphazer/O_C-Phazerville/releases).

Want to roll your own mix of Apps? You can request a **Custom Build** for Teensy 3.2 with a simple bot command on [this discussion post](https://github.com/djphazer/O_C-Phazerville/discussions/38).

Read a bit about my [[Development Philosophy|_Philosophy]] to understand my motives behind this project.

### Key Features:
* More apps now fit on the same hardware (you can even [choose your own selection](https://github.com/djphazer/O_C-Phazerville/discussions/38))
* Many new and improved [[Hemisphere applets|App-and-Applet-Index#hemisphere-applets]]
* New full screen apps: [[Scenes]] and [[Calibr8or]]
* New UI features and QoL improvements
* Hemisphere [[presets|Hemisphere-Config#presets-floating-menu]] and auto save (with MIDI PC loading)
* [[Trigger and CV Input re-mapping|Hemisphere-Config#input-mapping-page-3]] (including internal routing)
* [[Internal clock improvements|Clock-Setup]] (swing, per channel mult/div, manual triggers)
* [[Global per-channel quantization|Hemisphere-Config#quantizer-setup-page-2]] (with pop-up editor and performance transposition)
* USB MIDI In clock sync
* Experimental automatic USB MIDI Out
* And [someday very soon](https://ko-fi.com/djphazer): Teensy 4.1 compatibility

***

## Quick Links

You can find links to documentation for (almost) every single O_C function on this page, or on the sidebar.

**[Full PDF Manual 🗐](https://drive.google.com/file/d/1vHzAUG-yznWaD2wKO5yT4EoQFyG3BZsm/view)** compiled by Saverio Paiella (June 20, 2024)

[Download a **Release**](https://github.com/djphazer/O_C-Phazerville/releases) or [Request a **Custom Build**](https://github.com/djphazer/O_C-Phazerville/discussions/38).

[[Read the docs for all Apps and Applets|App-and-Applet-Index]]

[[List of Hemisphere gestures / Button combos|Hemisphere-Gestures]]

***

## For First Time Ornament and Crime Users

Ornament and Crime is a Polymorphic CV Generator — a swiss army knife of eurorack control voltage. It can perform as a sequencer, envelope generator, quantizer, and [[much more|App-and-Applet-Index#apps-and-applets-by-function]] via its many apps and applets.

o_C is a **collaborative open-source project** originated by Patrick Dowling, mxmxmx, and Tim Churches, and extended by many contributors. The **Phazerville** firmware optimizes the code base so that more apps can fit on the original hardware (in their many forms — see [[Build Choices]], and paves the way for new hardware with Teensy 4.1 compatibility.

Full screen apps in Phazerville are mostly from the original Ornament and Crime firmware, with a few notable additions ([[Scenes]], [[Calibr8or]], and [Passencore](https://llllllll.co/t/passencore-chord-ornament-music-theory-crime/45925)). Each of the full screen apps takes advantage of all inputs and outputs in their own way, which is usually configurable.

Hemisphere splits the screen into two halves: each side available to load any one of [[a long list of applets|App-and-Applet-Index]]. On o_C hardware with inputs and outputs arranged in 3 rows of 4 columns (i.e. most 8hp units), the I/O corresponding to an applet should be in line with that half of the display. If you're coming from any of the other Hemisphere forks, note that many of the applets have been upgraded for additional flexibility and functionality, and several are brand new.

In Phazerville, Hemisphere also allows you to remap the software trigger and CV inputs to any of the hardware inputs, or even the outputs (i.e. internal routing between hemisphere — see [[Input Mapping|Hemisphere-Config#input-mapping-page-3]]). You can also create complex clocking with per-channel trigger multiplication or division when using the internal clock (see [[Clock Set-Up|Clock-Setup]]).

You can also save your Applet state in [[presets|Hemisphere-Config#presets-floating-menu]] (which may be loaded via MIDI Program Change messages), [[customize your cursor and screen saver preferences|Hemisphere-Config#general-settings-page-1]], and find a suite of [[quantizer settings|Hemisphere-Config#quantizer-setup-page-2]] — all accessible in the multi-page Hemisphere [[Config|Hemisphere-Config]] menu (long-press DOWN button).

Note: Some apps and Hemisphere applets have special behaviour for the various encoders and buttons (and encoder buttons), which *should* be noted somewhere in these docs. If your encoders don't rotate the way you expect, you can flip the behaviour of one, the other, or both as part of the `Setup / About` calibration routine.