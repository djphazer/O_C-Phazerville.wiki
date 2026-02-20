# **[User Docs Live Here Now](https://firmware.phazerville.com/)**
(processed with Jekyll and published from the `wiki-docs` code branch)

***

# Development

To customize App selection, edit `platformio.ini` (or `OC_options.h` if using Arduino IDE)

To customize Applet selection, edit `hemisphere_config.h`

## Roadmap

* TODO: describe future goals here
* Jump to v2.0 happens in 2026 - lots of refactoring

## Guidelines / Suggestions

* Write code, not comments
* Less is more
* Organize and squash your commits with `git rebase -i`
* `git pull --rebase`

TODO: rewrite API-notes.md here

### Using `CONSTRAIN()` vs `constrain()`
Throughout the codebase, you may notice these two macros which perform a similar operation in two distinct ways:
* `CONSTRAIN(param, min, max)` - reads, clamps and replaces the existing value of a variable
  - more efficient where applicable
* `param = constrain(param + direction, min, max)` - clamps the input before returning the result
  - more thread-safe for shared variables
  - also safer for unsigned rollover

In UI event handlers for buttons and encoders, it is important to **avoid temporarily assigning an invalid value to a shared variable** - the Controller() may interrupt at any moment to use it! In that case, the latter form is preferred - read the parameter, add something to it, and constrain the result _before_ assigning it back to the parameter. In the case of unsigned variables, this should also prevent unintentional roll-over/under when subtracting 1 from 0.