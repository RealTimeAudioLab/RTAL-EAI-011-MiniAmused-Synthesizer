# RTAL MiniAmused v1.3.1 — Hardware-specific source candidate

The embedded firmware identifies itself as **`v1.3.1 FINAL`**, which is the historical source-tree label. **Independent compilation and hardware validation of this exact v1.3.1 build are not documented.** Do not interpret that label as verified release readiness.

## Functional scope

The earlier **v1.3.0 FINAL** is the hardware-confirmed reference for the 16-step A/B sequencer, Markov ARP, ladder filter and MIDI/SD features. The v1.3.1 modification specifically adds an active hardware reset of the NV3041A display at startup; other functional subsystems were intended to remain unchanged, but independent equivalence testing is not recorded here.

## Hardware modification — REQUIRED for enabled reset

1. Remove **R25** on the compatible JC4827W543 hardware revision.
2. Wire **GPIO5 → 220 Ω series resistor → LCD RSTI (R10/C35 node)**.
3. Reset is **open-drain**: LOW for 50 ms then released for 150 ms before display initialization; it is **not driven push-pull HIGH**.
4. GPIO5 is now committed to LCD reset and therefore **cannot be used for the proposed MAIN ↔ ESP32 #3 RX UART** without changing the pin assignment.

The code enables `RTAL_LCD_HW_RESET_ENABLE` in `PINS_JC4827W543.h`. See [`docs/technical/MINIAMUSED_V1_3_1_DISPLAY_RESET.md`](../../docs/technical/MINIAMUSED_V1_3_1_DISPLAY_RESET.md).

## Build and verification

- Open `RTAL_MINIAMUSED_1_3_1_FINAL.ino` from this same-named directory.
- Match **actual board Flash/PSRAM and partition settings**; another project's 4-MB board test is not evidence that all MiniAmused boards have 4 MB Flash.
- Use the established compatible Arduino-ESP32, Arduino_GFX, LVGL 8.4.0 and MIDI toolchain settings.
- Verify reset, GUI, audio, MIDI, ARP/SEQ and V3 preset SAVE/LOAD on the modified board.

**SD note:** Back up `/RTAL_MINIAMUSED/presets/` before saving. Older V1/V2 patches can be loaded; V3 saves are not backward compatible with v1.2.7.

[Repository homepage](../../README.md) · [Firmware index](../README.md) · [Release notes](RELEASE_NOTES_DE.md)
