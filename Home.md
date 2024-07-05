You can find links to documentation for (almost) every single O_C function on this page.

**[Full PDF Manual 🗐](https://drive.google.com/file/d/1vHzAUG-yznWaD2wKO5yT4EoQFyG3BZsm/view)** compiled by Saverio Paiella (June 20, 2024)

[Download a **Release**](https://github.com/djphazer/O_C-Phazerville/releases) or [Request a **Custom Build**](https://github.com/djphazer/O_C-Phazerville/discussions/38).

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

# Documentation
## Apps
* Hemisphere (obviously, lol) - 2 [Applets](#applets) at a time
* [[Calibr8or|Calibr8or]] - Quad performance quantizer with pitch tracking calibration
* [[Scenes|Scenes]] - Macro CV switch / crossfader
* [Captain MIDI](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Captain-MIDI) - Configurable CV-to-MIDI and MIDI-to-CV interface
* [Pong](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Pong) - It's Pong!
* [Enigma](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Enigma) – Sequencer of shift registers (Turing Machines)
* [The Darkest Timeline](https://github.com/Chysn/O_C-HemisphereSuite/wiki/The-Darkest-Timeline-2.0) - Parallel universe sequencer
* [Neural Net](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Neural-Net) - 6 Neuron logic processor
* [Scale Editor](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Scale-Editor) - Edit and save microtonal scales
* [Waveform Editor](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Waveform-Editor) - Edit and save vector waveforms (for [[LFOs|VectorLFO]], [[envelopes|VectorEG]], [[one-shots|VectorMod]], and [[phase scrubbing|VectorMorph]])
* [CopierMaschine](https://ornament-and-cri.me/user-manual-v1_3/#anchor-copiermaschine) - Quantizing Analogue Shift Register
* [Harrington 1200](https://ornament-and-cri.me/user-manual-v1_3/#anchor-harrington-1200) - Neo-Riemannian transformations for triad chord progressions
* [Automatonnetz](https://ornament-and-cri.me/user-manual-v1_3/#anchor-automatonnetz) - Neo-Riemannian transformations on a 5x5 matrix sequence!
* [Quantermain](https://ornament-and-cri.me/user-manual-v1_3/#anchor-quantermain) - Quad quantizer
* [Meta-Q](https://ornament-and-cri.me/user-manual-v1_3/#anchor-meta-q) - Dual sequenced quantizer
* [Quadraturia](https://ornament-and-cri.me/user-manual-v1_3/#anchor-quadraturia) - Quadrature wavetable LFO
* [Low-rents](https://ornament-and-cri.me/user-manual-v1_3/#anchor-low-rents) - Lorenz attractor
* [Piqued](https://ornament-and-cri.me/user-manual-v1_3/#anchor-piqued) - Quad envelope generator
* [Sequins](https://ornament-and-cri.me/user-manual-v1_3/#anchor-sequins) - Basic dual-channel sequancer
* [Dialectic Ping Pong](https://ornament-and-cri.me/user-manual-v1_3/#anchor-dialectic-ping-pong) - Quad bouncing ball envelopes
* [Viznutcracker, sweet!](https://ornament-and-cri.me/user-manual-v1_3/#anchor-viznutcracker-sweet) - Quad Bytebeat generator
* [Acid Curds](https://ornament-and-cri.me/user-manual-v1_3/#anchor-acid-curds) - Quad 8-step chord progression sequencer
* [References](https://ornament-and-cri.me/user-manual-v1_3/#anchor-references) - Tuning utility
* [Passencore](https://llllllll.co/t/passencore-chord-ornament-music-theory-crime/45925) - Generate a chord progression from LFOs
* [Backup / Restore](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Backup-and-Restore) - Transfer app and calibration data as SysEx

## Applets

* **[[ADSR|ADSR-EG]]** - Dual attack / decay / sustain / release envelope
* **[[AD EG|AD-EG]]** - Attack / decay envelope
* **[[ASR]]** - Analog Shift Register
* **[[AttenOff]]** - Attenu-vert, Offset, and Mix inputs (now with +/-200% range, mix control)
* **[[Binary Counter|Binary-Counter]]** - 1 bit per input, output as voltage
* **[[BootsNCat]]** - Noisy percussion
* **[[Brancher]]** - Bernoulli gate
* **[[BugCrack]]** - Sick drums, don't bug out
* **[[Burst]]** - Rapid trigger / ratchet generator
* **[[Button2]]** - 2 simple triggers or latching gates. Press the button!
* **[[Calculate]]** - Dual Min, Max, Sum, Diff, Mean, Random, S&H
* **[[Calibr8]]** - 2-channel, mini Calibr8or for v/Oct correction
* **[[Carpeggio]]** - X-Y table of pitches from a scale/chord
* **[[Chordinate]]** - Quantizer with scale mask, outputs root + scale degree (from qiemem)
* **[[ClockDivider]]** - Dual complex clock pulse multiplier / divider.
* **[[ClockSkip|Clock-Skipper]]** - Randomly skip pulses
* **[[Compare]]** - Basic comparator
* **[[Cumulus]]** - Bit accumulator, inspired by Schlappi Nibbler
* **[[CVRec|CV-Recorder]]** - Record / smooth / playback CV up to 384 steps on 2 tracks
* **[[DivSeq]]** - Two sequences of clock dividers
* **[[DrumMap]]** - Clone of Mutable Instruments Grids
* **[[DualQuant|Dual-Quantizer]]** - Basic 2-channel quantizer with sample and hold
* **[[DualTM]]** - Highly configurable pair of Turing Machine shift registers (replacement for ShiftReg/TM)
* **[[Ebb & LFO|Ebb-&-LFO]]** - clone of Mutable Instruments Tides; oscillator / LFO with CV-controllable waveshape, slope, V/Oct, folding
* **[[EnigmaJr|Enigma-Jr.]]** - compact player of curated shift registers
* **[[EnvFollow|Envelope-Follower]]** - follows or ducks based on incoming audio
  - added Speed control
* **[[EuclidX]]** - Euclidean pattern generator (replacement for [AnnularFusion](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Annular-Fusion-Euclidean-Drummer))
* **[[GameOfLife]]** - experimental cellular automaton modulation source
* **[[GateDelay|Gate-Delay]]** - simple gate delay
* **[[GatedVCA|Gated-VCA]]** - simple VCA
* **[[Dr. LoFi|Dr.-LoFi]]** - super crunchy PCM delay line with bitcrushing and rate reduction
  - based on [LoFi Tape](https://github.com/Chysn/O_C-HemisphereSuite/wiki/LoFi-Tape) and Dr. Crusher
* **[[Logic]]** - AND / OR / XOR / NAND / NOR / XNOR
* **[[LowerRenz]]** - orbiting particles, chaotic modulation source
* **[[Metronome]]** - internal clock tempo control + multiplier output
* **[[MIDI In|MIDI-Input]]** - from USB to CV
* **[[MIDI Out|MIDI-Out]]** - from CV to USB
* **[[MixerBal|Mixer-Balance]]** - basic CV mixer
* **[[MultiScale]]** - like ScaleDuet, but with 4 scale masks
* **[[Palimpsest|Palimpsest-Accent-Sequencer]]** - accent sequencer
* **[[Pigeons]]** - dual Fibonacci-style melody generator
* **[[PolyDiv]]** - four concurrent clock dividers with assignable outputs
* **[[ProbDiv]]** - stochastic trigger generator
* **[[ProbMeloD]]** - stochastic melody generator
* **[[ResetClk|Reset-Clock]]** - rapidly advance a sequencer to the desired step (from [pkyme](https://github.com/pkyme/O_C-HemisphereSuite/tree/reset-additions))
* **[[RndWalk|Random-Walk]]** - clocked random walk CV generator (from [adegani](https://github.com/adegani/O_C-HemisphereSuite))
* **[[RunglBook]]** - chaotic shift-register modulation
* **[[ScaleDuet|Scale-Duet-Quantizer]]** - 2 quantizers with independent scale masks
* **[[Schmitt|Schmitt-Trigger]]** - Dual comparator with low and high threshold
* **[[Scope]]** - tiny CV scope / voltmeter / BPM counter
  - expanded with X-Y view
* **[[Seq32]]** - compact 32-step sequencer using Sequins pattern storage
* **[[SequenceX]]** - up to 8 steps of CV, quantized to semitones
* **[[ShiftGate]]** - dual shift register-based gate/trigger sequencer
* **[[Shredder]]** - clone of Mimetic Digitalis
* **[[Shuffle]]** - it don't mean a thing if it ain't got that swing
  - triplets added on 2nd output
* **[[Slew]]** - Dual channel slew: one linear, the other exponential
* **[[Squanch]]** - advanced quantizer with transpose
* **[[Stairs]]** - stepped CV
* **[[Strum]]** - the ultimate arpeggiator (pairs well with Rings)
* **[[Switch]]** - CV switch & toggle
* **[[SwitchSeq|Switch-Seq]]** - multiple Seq32 patterns running in parallel
* **[[TB-3PO]]** - a brilliant 303-style sequencer
* **[[TL Neuron|Threshold-Logic-Neuron]]** - clever logic gate
* **[[Trending]]** - rising / falling / moving / steady / state change / value change
* **[[TrigSeq|Trigger-Sequencer]]** - two 8-step trigger sequences
* **[[TrigSeq16|Trigger-Sequencer-16]]** - one 16-step trigger sequence
* **[[Tuner]]** - oscillator frequency detector
* **[[VectorEG]]** - Dual envelopes from a library of bipolar and unipolar shapes (customizable with the [Waveform Editor](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Waveform-Editor))
* **[[VectorLFO]]** - Dual LFOs from a library of bipolar and unipolar shapes
* **[[VectorMod]]** - Dual One-shots from a library of bipolar and unipolar shapes
* **[[VectorMorph]]** - Dual (or linked) phase scrubbing along a library of bipolar and unipolar shapes
* **[[Voltage]]** - static output CV

## Apps and Applets by Function

| Function                 | Hemisphere Applets                                                                                                                                                      | Full Screen Apps                                                                         |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
|**Accent Sequencer**       | [[Palimpsest\|Palimpsest-Accent-Sequencer]]                                                                                                                                                        |                                                                                          |
| **Analog Logic**            | [[Calculate]]                                                                                                                                                         |                                                                                          |
| **Clock Modulator**          | [[ClockDivider]], [[ClockSkip\|Clock-Skipper]], [[DivSeq]], [[Metronome]], [[PolyDiv]], [[ProbDiv]], [[ResetClk\|Reset-Clock]], [[Shuffle]]                                         |                                                                                          |
| **CV Recorder**              | [[ASR]], [[CVRec\|CV-Recorder]]                                                                                                                                                 |                                                                                          |
| **Digital Logic**            | [[Binary Counter]], [[Compare]], [[Cumulus]], [[Logic]], [[Schmitt\|Schmitt-Trigger]], [[TL Neuron\|Threshold-Logic-Neuron]], [[Trending]]                                                         | [Neural Net](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Neural-Net)                                                                             |
| **Delay**                    | [[GateDelay\|Gate-Delay]]                                                                                                                                                         |                                                                                          |
| **Drums / Synth Voice**                    | [[BootsNCat]], [[BugCrack]]                                                                                                                                         | [Viznutcracker, sweet!](https://ornament-and-cri.me/user-manual-v1_3/#anchor-viznutcracker-sweet)                                                                  |
| **Effect**                   | [[Dr. LoFi]]                                                                                                                                                          |                                                                                          |
| **Envelope Follower**        | [[EnvFollow\|Envelope-Follower]], [[Slew]]                                                                                                                                             |                                                                                          |
| **Envelope Generator**       | [[ADSR\|ADSR-EG]], [[AD EG]], [[VectorEG]]                                                                                                                                 | [Piqued](https://ornament-and-cri.me/user-manual-v1_3/#anchor-piqued), [Dialectic Ping Pong](https://ornament-and-cri.me/user-manual-v1_3/#anchor-dialectic-ping-pong)                                                          |
| **LFO**                      | [[Ebb & LFO]], [[LowerRenz]], [[VectorLFO]]                                                                                                                       | [Quadraturia](https://ornament-and-cri.me/user-manual-v1_3/#anchor-quadraturia)                                                                            |
| **MIDI**                     | [[MIDI In\|MIDI-Input]], [[MIDI Out]], _See also: [[Auto MIDI Output\|Hemisphere-Config#auto-midi-output]]_                                                                                                                                           | [Captain MIDI](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Captain-MIDI)                                                                           |
| **Mixer**                    | [[MixerBal\|Mixer-Balance]]                                                                                                                                                          |                                                                                          |
| **Modulation Source**        | [[GameOfLife]], [[Stairs]], [[VectorMod]], [[VectorMorph]]                                                                                                                          | [Low-rents](https://ornament-and-cri.me/user-manual-v1_3/#anchor-low-rents), [Pong](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Pong)                                                                                   |
| **Performance Utility**      | [[Button2]]                                                                                                                                                           |  [[Scenes]]                                                                                        |
| **Pitch Sequencer**          | [[Carpeggio]], [[DualTM]], [[EnigmaJr\|Enigma-Jr.]], [[Pigeons]], [[ProbMeloD]], [[Seq32]], [[SequenceX]], [[Shredder]], [[Strum]], [[SwitchSeq\|Switch-Seq]], [[TB-3PO]] | [Enigma](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Enigma), [The Darkest Timeline](https://github.com/Chysn/O_C-HemisphereSuite/wiki/The-Darkest-Timeline-2.0), [Automatonnetz](https://ornament-and-cri.me/user-manual-v1_3/#anchor-automatonnetz), [Sequins](https://ornament-and-cri.me/user-manual-v1_3/#anchor-sequins), [Acid Curds](https://ornament-and-cri.me/user-manual-v1_3/#anchor-acid-curds), [Passencore](https://llllllll.co/t/passencore-chord-ornament-music-theory-crime/45925) | 
| **Quantizer**               | [[Calibr8]], [[Chordinate]], [[DualQuant\|Dual-Quantizer]], [[MultiScale]], [[ScaleDuet\|Scale-Duet-Quantizer]], [[Squanch]]                                                                      | [[Calibr8or]], [Harrington 1200](https://ornament-and-cri.me/user-manual-v1_3/#anchor-harrington-1200), [Quantermain](https://ornament-and-cri.me/user-manual-v1_3/#anchor-quantermain), [Meta-Q](https://ornament-and-cri.me/user-manual-v1_3/#anchor-meta-q)                                  |
| **Random / Chaos**           | [[Brancher]], [[LowerRenz]], [[ProbDiv]], [[ProbMeloD]], [[RndWalk\|Random-Walk]], [[Shredder]]                                                        | [Low-rents](https://ornament-and-cri.me/user-manual-v1_3/#anchor-low-rents)                                                                              |
| **Shift Register**           | [[ASR]], [[DualTM]], [[EnigmaJr\|Enigma-Jr.]], [[RunglBook]], [[ShiftGate]]                                                                                               | [Enigma](https://github.com/Chysn/O_C-HemisphereSuite/wiki/Enigma), [CopierMaschine](https://ornament-and-cri.me/user-manual-v1_3/#anchor-copiermaschine)                                                               |
| **Switch**                   | [[Switch]], [[SwitchSeq\|Switch-Seq]]                                                                                                                                         | [[Scenes]]                                                                                    |
| **Trigger / Gate Sequencer** | [[DivSeq]], [[DrumMap]], [[EuclidX]], [[PolyDiv]], [[ProbDiv]], [[Seq32]], [[ShiftGate]], [[TrigSeq\|Trigger-Sequencer]], [[TrigSeq16\|Trigger-Sequencer-16]]                                 |                                                                                  |
| **VCA**                      | [[GatedVCA\|Gated-VCA]]                                                                                                                                                          |                                                                                          |
| **Voltage Utility**          | [[AttenOff]], [[Calculate]], [[Calibr8]], [[Scope]], [[Slew]], [[Stairs]], [[Switch]], [[Tuner]], [[Trending]], [[Voltage]]                         | [[Calibr8or]], [References](https://ornament-and-cri.me/user-manual-v1_3/#anchor-references)                                                                            |
