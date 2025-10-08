These are the current assignments for dynamic feature sets implemented [in the T41 firmware](https://github.com/djphazer/O_C-Phazerville/blob/phazerville/software/src/OC_gpio.cpp). Originally intended to be increments of 0.1v, a difference of 0.05v seems sufficient for accurate readings, depending on the quality and tolerance of the resistors used for R121 and R130 on the control board schematic (connected to Teensy pin 41, "HW_ID").

* 0.10v == Paul's [Rev3](https://github.com/PaulStoffregen/O_C_T41) reference design
* 0.15v == Rev3 with 20Vpp (+/-10V) DAC calibration
  - Detected with HW_ID > 0.11v
* 0.20v == ALA
* 0.30v == CalSynth XL / JakPlugg
* 0.50v == NLM/Buchla-land
  - Unipolar 10V I/O