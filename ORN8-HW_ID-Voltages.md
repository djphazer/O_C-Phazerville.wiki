These are the current assignments for dynamic feature sets implemented [here in the T41 firmware](https://github.com/djphazer/O_C-Phazerville/blob/phazerville/software/src/OC_gpio.cpp). Originally intended to be increments of 0.1v, a difference of 0.05v seems sufficient for accurate readings, depending on the quality and tolerance of the resistors used for R121 and R130 on the control board schematic (connected to Teensy pin 41, "HW_ID"). A resistor can be added to R202 to [modify](https://www.falstad.com/circuit/circuitjs.html?ctz=CQAgjCAMB0l3BWcMBMcUHYMGZIA4UA2ATmIxEO2QpRAQFMBaMMAKADdwxbtC8vaAFn6QoIQaOzQqo2dASsA7gPH8UE1VFYAnEOtHC9GtCPAJ4kHUdEnrIXqcEY4SlQ7vvLAeTu3cgvXxwLQAPI34WYj1iAO4hQJAAJTBcVjCUcz0MKJRiQj0CcQTklDYw7iiwBAiMJDBCCAC0JLQUK31AiJR+QgDJC0t07PBiJGxsWOJ+JoCAFQAFKtYgA) the voltage.

* 0.00v == assumes standard 4-channel O_C
  - may be broken in current T41 firmware; use T40 firmware on either Teensy 4.0 or 4.1
* 0.10v == Paul's [Rev3](https://github.com/PaulStoffregen/O_C_T41) reference design
* 0.15v == Rev3 with 20Vpp (+/-10V) DAC calibration
  - Detected with HW_ID > 0.11v
* 0.20v == ALA (reserved)
* 0.30v == CalSynth XL / JakPlugg
* 0.40v == NLM Serge 4U
  - Bipolar -5v to +5v I/O
* 0.50v == NLM/Buchla-land
  - Unipolar 10V I/O