#generator/CV/sequencer #CH1/trig/mainClock  #CH2/trig/reset 

https://youtu.be/zsqAbNRgHJI

SequenceX is an 8-step quantized sequencer, adapted from Chysn's original Sequence5.

### I/O

|        | 1/3 | 2/4 |
| ------ | :-: | :-: |
| TRIG   | Clock | Reset |
| CV INs | Transpose | >1V = Randomize sequence |
| OUTs   | Pitch | BOC Trigger |


### Controls
* Encoder: select/edit each step
* AuxButton: mute/unmute selected step

Each step is a semitone increment over a 2.5 octave (32-note) range. To change the length of the sequence, you can mute one or more steps by moving the slider all the way down until the slider handle disappears. The clock will skip muted steps.
