![Screenshot 2024-06-13 15-47-37](https://github.com/djphazer/O_C-Phazerville/assets/109086194/86711d36-e192-477e-9283-fd19ee236271)

https://youtu.be/qPRspJApd1Y

**TrigSeq** is a dual eight-step trigger sequencer with shared Clock and Reset.

### I/O

|        | 1/3 | 2/4 |
| ------ | :-: | :-: |
| TRIG   | Clock    | Reset    |
| CV INs | Swap Channels if > 3v | Offset position for Reset (square outline)   |
| OUTs   | Ch1 Trigger    | Ch2 Trigger    |


Controls
* Digital Ins: A clock at Digital 1 advances both sequences. A trigger at Digital 2 resets both sequences to the top.
* CV Ins: While a gate is present at CV 1, the A/C and B/D outputs are swapped
* Outputs: A/C is Channel 1's trigger output, and B/D is Channel 2's trigger output
* Encoder Push: Cycles cursor between editing first and second half of Channel 1, length of Channel 1, first and second half of Channel 2, and length of Channel 2.
* Encoder Turn: Adjust the selected setting

The cursor appears over four steps at a time. Turning the encoder selects a binary representation of the bit pattern. Each half of the sequence has sixteen possible values. That is, turning the encoder clockwise will cycle through

* (silence)
* ---X
* --X-
* --XX
* -X--
* -X-X
* -XX-
* -XXX
* X---
* X--X
* X-X-
* X-XX
* XX--
* XX-X
* XXX-
* XXXX
