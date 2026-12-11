# Contributing

For anyone changing this repository's files. To write a cartridge from this template, the [README](../README.md) is
all you need.

## What you need

- [cc65](https://cc65.github.io/) (`brew install cc65` on macOS).
- [Node.js](https://nodejs.org/), for the tools in `tools/`: the config generator, the size report and the layout
  check.
- Optional: minipro to burn an EEPROM, and the `6502` command for `make run`.
  [Prerequisites](reference.md#prerequisites) says how to install them.

## Changing the template

1. **Keep the plain build the same.** `make` with no arguments builds the same 32,768-byte `Cart.crt` it always has.
   Everything the Flash Cart adds to `Cart.asm` stays inside `.ifdef FLASH`, and `NEEDS = 0` leaves the hardware
   check out.
2. **Change the bank layout in the generator, never in a config.** Edit `tools/make-cart-cfg.mjs`, run
   `make configs`, and commit the four `.cfg` files. AC6502-C generates its own banked configs from the same layout,
   so make the same change in its `tools/make-cart-cfg.mjs` ([Build commands](flash-cart.md#build-commands) says
   why there are two).
3. **Change `6502.inc` and `6502-VDP.inc` everywhere at once.** They are the same bytes in five repositories (see
   [Conventions](#conventions)).
4. **Rebuild every variant.** `make`, `make VDP=1`, `make all-flash` and `make VDP=1 all-flash` write the ten
   images and their listings. Commit them all.

## Files you don't edit by hand

| File | Made by |
|---|---|
| `6502-128K.cfg`, `6502-256K.cfg`, `6502-512K.cfg`, `6502-1M.cfg` | `tools/make-cart-cfg.mjs`, run by `make configs` |
| `Cart*.crt`, `Cart*.lst` | `make`, with each `VDP` and `FLASH` setting |

## Checks

- **`make check-configs`**: the four banked configs match what the generator writes now.
- **`make verify-layout`** after a cc65 upgrade: ld65 still writes the banks in the order the configs declare them.
  [Build commands](flash-cart.md#build-commands) says why this matters.
- **An include or a banked config you changed** is checked by us, when we take your pull request: that every copy in
  the other repositories still matches, and that the includes agree with a build of the BIOS. With
  [AC6502-FORGE](https://github.com/AC6502/AC6502-FORGE) beside the other repositories, `forge check copies bios-include` is that check.

## Conventions

- **`6502.inc` and `6502-VDP.inc` are one file in five repositories:** the same bytes here and in AC6502-ASM,
  AC6502-PRG, AC6502-BIN and AC6502-C. A change is made in all of them.
- **The four banked configs are owned here.** AC6502-ASM holds copies; AC6502-C's are its own, generated from the
  same layout.
- **Commit what the source builds:** every `.crt` and `.lst`, for each `VDP` and `FLASH` combination, so a reader
  sees the output without assembling anything. `.map` files are ignored.
- US English, and the names: AC6502 (the family), A.C. Wright (the author), A.C. Wright Design (the copyright holder).

## Sending a change

Open a pull request. A cartridge of your own doesn't belong here: [When it works](../README.md#when-it-works) says
where it goes.
