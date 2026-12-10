# Working in this repository

For people and agents changing the template itself. Someone writing a cartridge needs none of this: the
[README](README.md) is for them.

## Generated files: change the source, then make them

| Generated | From | By |
|---|---|---|
| `6502-128K.cfg`, `6502-256K.cfg`, `6502-512K.cfg`, `6502-1M.cfg` | the bank layout in the generator | `tools/make-cart-cfg.mjs`, run by `make configs` |

Never edit a banked config by hand: change `tools/make-cart-cfg.mjs`, run `make configs`, and commit the four files.
`make check-configs` fails on a stale one. `make verify-layout` checks that ld65 still writes the banks in the order
the configs declare them; run it after a cc65 upgrade. [docs/flash-cart.md](docs/flash-cart.md#build-commands) says
why both checks exist.

## Rules that hold here

- **The ACE includes are one file in several repositories.** `6502.inc` and `6502-VDP.inc` are the same bytes here
  and in AC6502-ASM, AC6502-PRG, AC6502-BIN and AC6502-C. A change is made in all of them. AC6502-ASM's
  `make check-copies` compares its copies, and the four banked configs, against this repository's, and its
  `tools/check-include.py` checks the includes against a BIOS build.
- **`make` with no arguments builds the same 32,768-byte `Cart.crt` it always has.** Everything the Flash Cart adds
  to `Cart.asm` stays inside `.ifdef FLASH`, and `NEEDS = 0` leaves the hardware check out.
- **Commit what the source builds:** every `.crt` and `.lst`, for each `VDP` and `FLASH` combination, so a reader sees
  the output without assembling anything. `.map` files are ignored.
- **Names:** AC6502 is the family, A.C. Wright the author, A.C. Wright Design the copyright holder. US English.
- **No plan references** (planning files or their item numbers) in any file here.
