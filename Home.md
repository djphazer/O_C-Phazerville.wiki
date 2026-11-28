# **[User Docs Live Here Now](https://firmware.phazerville.com/)**
(processed with Jekyll and published from the `wiki-docs` code branch)

***

# Development

To customize App selection, edit `apps/_config.h` directly (formerly in `OC_apps.cpp`).
Build flags are set in `platformio.ini` for different App combos (or `OC_options.h` if using Arduino IDE).

To customize Applet selection, edit `applets/_config.h` (or `hemisphere_config.h` on older branches)

See also: [API-notes.md](https://github.com/djphazer/O_C-Phazerville/blob/main/API-notes.md)

## Roadmap

v2.0 has landed! More ideas are scribbled in the [TODO.md](https://github.com/djphazer/O_C-Phazerville/blob/main/TODO.md) file in the repo.

## T41 Multi-Boot
The release builds now consist of 3 hex files stitched together:
* Slot A == `T41_audio`
* Slot B == `T41`
* Slot X == `T41_MTP`

If you build and upload only one of them, it erases all of flash from 0 up to the last page that slot will occupy. So you can safely reflash Slot A, leaving the later ones on an older version. But uploading Slot B by itself erases Slot A, killing the software bootloader.

To ensure all slots work, you have to make a complete stitched build. There's a `build.sh` that does the full thing, but that includes the T40 builds. It takes like 5 minutes... for ORN8 modules, it really just needs to be the main 3 in succession:
```
pio run -t clean
pio run -e T41_audio -e T41 -e T41_MTP
```
The MTP build also runs the Python script to assemble the 3 hex files into ONE.

If you don't wanna screw around with multiboot, just use an env entry that's configured for `slot0.ld` to upload, and keep booting into Slot A only.

## Guidelines / Suggestions

* Write code, not comments
* Less is more
* Organize and squash your commits with `git rebase -i`
* `git pull --rebase`

While rebasing, if you run into conflicts that aren't related to your own changes, you might need to use `git rebase --skip` to drop old versions of my commits.

### Using `CONSTRAIN()` vs `constrain()`
Throughout the codebase, you may notice these two macros which perform a similar operation in two distinct ways:
* `CONSTRAIN(param, min, max)` - reads, clamps and replaces the existing value of a variable
  - more efficient where applicable
* `param = constrain(param + direction, min, max)` - clamps the input before returning the result
  - more thread-safe for shared variables
  - also safer for unsigned rollover

In UI event handlers for buttons and encoders, it is important to **avoid temporarily assigning an invalid value to a shared variable** - the Controller() may interrupt at any moment to use it! In that case, the latter form is preferred - read the parameter, add something to it, and constrain the result _before_ assigning it back to the parameter. In the case of unsigned variables, this should also prevent unintentional roll-over/under when subtracting 1 from 0.