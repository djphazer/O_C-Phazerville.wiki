![Screenshot 2024-06-13 15-48-34](https://github.com/djphazer/O_C-Phazerville/assets/109086194/663af09c-d67f-461d-a056-7eba66c3a6c0)

**Tuner** is a chromatic tuner with adjustable A4 setting.

**_Important:_** Tuner can only measure frequencies on the physical TR4 input on Teensy 3.2-based hardware. It will remind you which side it needs to be on. ;)
<br>_(pictured above running in a FLIP_180 build, upside-down orientation)_

The underlying FreqMeasure driver is currently unimplemented on Teensy 4.x...

## UI Controls
* Encoder: Set A4 frequency
* Encoder push: Reset tuner

The A4 frequency has a range of 400-500Hz. The closest note is displayed under the frequency. Under that, it shows how far off from that note in cents the input is. When the note is in tune, it will become highlighted.

If Tuner seems to stop responding, push the encoder button to reset it.

Yeah, that's about it. It's a tuner.

Tuner is available from Hemisphere Suite v1.4.
