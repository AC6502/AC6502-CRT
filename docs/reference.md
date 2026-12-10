# AC6502-CRT reference

The details behind the [AC6502-CRT](../README.md) template: how a cartridge starts, the memory it has, the Kernal it
calls, how it says which cards it needs, and every way to build and burn it. The banked Flash Cart has a page of its
own, [flash-cart.md](flash-cart.md).

## How It Works

1. The cartridge ROM physically overrides the BIOS ROM in the `$C000–$FFFF` range
2. The CPU fetches the RESET vector from `$FFFC–$FFFD` — now supplied by the cartridge
3. The cartridge's reset handler calls `KernalInit` (`$A078`) to initialize all hardware
4. After init, the cartridge takes full control — display its own UI, run its program, etc.

## Memory Layout

| Range | Contents |
|-------|----------|
| `$0000–$7FFF` | RAM (32 KB — zero page, stack, input buffer, variables, program space) |
| `$8000–$9FFF` | I/O hardware registers (directly addressable) |
| `$A000–$A0FF` | **Kernal jump table** — stable API entry points (available to cartridges) |
| `$A100–$BFFF` | Kernal implementation (available to cartridges); on BIOS 1.x the character set is at `$B800–$BFFF` |
| `$C000–$FFF9` | **Cartridge ROM** — your code goes here |
| `$FFFA–$FFFF` | **CPU vectors** — NMI, RESET, IRQ (supplied by cartridge) |

This is the flat 32 KB cartridge. A **Flash Cart** splits `$C000–$FFFF` into a switchable 8 KB window and a fixed 8 KB the vectors live in, for 120 KB to 1 MB of code — see [Building for the Flash Cart](flash-cart.md).

## Kernal Services

After calling `KernalInit`, the full Kernal jump table is available. Key entry points:

| Address | Routine | Description |
|---------|---------|-------------|
| `$A078` | `KernalInit` | Initialize all hardware; caller must reset stack pointer first. Returns via RTS (no CLI, no splash) |
| `$A07B` | `KernalVersion` | Get BIOS version (A=major, X=minor) |
| `$A000` | `Chrout` | Output character (routed by IO_MODE) |
| `$A003` | `Chrin` | Read character from input buffer |
| `$A030` | `Beep` | Play startup beep (skips if no SID) |
| `$A018` | `VideoClear` | Clear screen and reset cursor (skips if no video card) |
| `$A01E` | `VideoSetCursor` | Set cursor position (X=col, Y=row; skips if no video card) |
| `$A00F` | `SetIOMode` | Set console output mode (A=0 video, A=1 serial, A=2 video mirrored to serial on BIOS 1.8 and 2.2 or later) |

See `6502.inc` for the complete jump table and hardware register definitions. On BIOS 2.x the jump table grew by thirteen PICOVDP entries (`VdpInfo` through `VdpStatus`, `$A0B1–$A0D5`): see Section 4 of `6502-VDP.inc`.

Routines that drive an optional card check `HW_PRESENT` themselves, so calling
one on a machine without that card is safe. Video and sound routines return
silently; storage routines report failure in the carry.

## Interrupt Handling

The cartridge owns the hardware vectors at `$FFFA–$FFFF`. The template uses trampoline routines that jump through the RAM-based vectors (`IRQ_PTR` at `$0300`, `NMI_PTR` at `$0304`) which `KernalInit` sets to the default Kernal handlers. This means:

- **Keyboard input works out of the box** — the default IRQ handler processes keyboard scancodes
- **Custom IRQ handling** — override `IRQ_PTR` after `KernalInit` to install your own handler
- **Direct vectors** — alternatively, point the hardware vector directly at your handler (bypasses the RAM indirection)

## Hardware Detection

After `KernalInit`, read `HW_PRESENT` (`$030D`) to discover installed hardware:

```asm
lda HW_PRESENT
and #HW_VID            ; Is video card present?
beq @NoVideo           ; Skip video-specific code if not
```

On BIOS 2.x, `HW_VID` means an AC6502-PICOVDP with its built-in font.

## What it needs

**This template needs nothing but a console:** a screen or a serial port. It beeps if there is a SID.

Put a line like that near the top of your own cartridge's README, in the words of the [cartridge symbols](https://github.com/AC6502/AC6502-VCS/blob/main/CAD/README.md), and the same symbols on its label:

> **What it needs:** TMS or VDP, JOY or KEY. Uses SID if it's fitted.

Then tell the cartridge, with one line at the top of `Cart.asm`:

```asm
NEEDS = HW_VID | HW_GPIO
```

At power-on, after `KernalInit`, the cartridge checks `HW_PRESENT` for every card in `NEEDS`. If one is missing it prints the label's word for it and stops:

```
NEEDS VIA
```

| On the label | In `NEEDS` | Printed |
|---|---|---|
| `RAM 256` | `HW_RAM_L` | `RAM 256` |
| `RAM 512` | `HW_RAM_L \| HW_RAM_H` | `RAM 512` |
| `RTC` | `HW_RTC` | `RTC` |
| `CF` | `HW_CF` | `CF` |
| `SER` | `HW_SC` | `SER` |
| `JOY`, `KEY`, `VIA` | `HW_GPIO` | `VIA` |
| `SID` | `HW_SID` | `SID` |
| `TMS`, `VDP` | `HW_VID` | `TMS/VDP`, or `VDP` in a `VDP=1` build |

- **`NEEDS` is for the solid symbols only.** A card the cartridge can do without has an outline symbol: test `HW_PRESENT` where you use it.
- **`NEEDS = 0`, as the template ships, leaves the check out altogether.** `Cart.crt` is the same bytes as before the check existed.
- **The joystick and the keyboard print as `VIA`,** because the BIOS finds the VIA they are read through, not what is plugged into it.
- **The message goes to the screen, or to the serial port if there's no video card.** With neither, the cartridge stops without a message.
- **A cartridge that runs only on a TMS9918A,** because it uses Graphics II or Multicolor, changes `VIDEO_WORD` to `"TMS"`. On BIOS 2.x it passes the check with an AC6502-PICOVDP fitted, and then draws the wrong picture: the label is what says it needs the other card.
- **The check doesn't cover the clock speed or the BIOS release.** Nothing reports the clock speed, so the label has to. For the BIOS release, call `KernalVersion`.

To see the message without pulling a card, leave the card out of the emulator:

```bash
6502 run --headless --empty sound --cart Cart.crt
```

## Building

### Prerequisites

#### CC65 Compiler

On macOS, install via Homebrew:
```bash
brew install cc65
```

For other platforms, see the [cc65 project](https://github.com/cc65/cc65).

#### Optional: minipro (for EEPROM burning)

```bash
brew install minipro
```

#### Optional: 6502 CLI (for `make run`)

Installed via the [AC6502-EMULATOR](https://github.com/AC6502/AC6502-EMULATOR) app's Settings → Command Line → Install.

### Build Commands

| Command | Description |
|---------|-------------|
| `make` | Build the cartridge ROM (`Cart.crt`) |
| `make VDP=1` | Build the AC6502-PICOVDP / BIOS 2.x version (`Cart-VDP.crt`) |
| `make FLASH=512K` | Build a banked Flash Cart image (`Cart-512K.crt`) — see [Building for the Flash Cart](flash-cart.md) |
| `make view` | Display hexdump of the built ROM |
| `make size` | Report how much of the cartridge each segment uses |
| `make run` | Launch the emulator app with the built cartridge loaded (`make VDP=1 run` selects the PICOVDP card; add `ROM=path/to/BIOS.bin` to boot a local BIOS image) |
| `make eeprom` | Write the ROM to an AT28C256 EEPROM via TL866 programmer |
| `make clean` | Remove build artifacts |

### Build Output

```bash
make
```

Produces:
- `Cart.crt` — 32 KB ROM image (`$8000–$FFFF`), ready to burn to a 28C256 or 27C256 PROM
- `Cart.lst` — Assembly listing file for debugging

`make VDP=1` writes `Cart-VDP.crt` and `Cart-VDP.lst` beside them, and `make VDP=1 eeprom` burns `Cart-VDP.crt`. Adding `FLASH=` to either produces a banked image instead — `Cart-512K.crt`, `Cart-VDP-1M.crt` — which is burned with `make flash`, not `make eeprom`.

### Programming the EEPROM

```bash
make eeprom
```

Burns `Cart.crt` to an AT28C256 EEPROM using a TL866-compatible programmer and minipro.

