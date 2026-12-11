# RTAL MiniAmused — Firmware

## Current source tree and release status

- **Last documented hardware-confirmed baseline:** `v1.3.0 FINAL` (prior release; its archive is not included in this repository snapshot).
- **Source shipped here:** [`RTAL_MINIAMUSED_1_3_1_FINAL/`](RTAL_MINIAMUSED_1_3_1_FINAL/). Despite its internal `FINAL` banner, the repository does not provide an independent verified compile/flash/hardware test for this reset-modified revision. Treat it as a **hardware-specific release candidate**, not as a universal drop-in upgrade.

**Important:** the v1.3.1 source enables the NV3041A display-reset on **GPIO5** and requires a **220 Ω connection to LCD RSTI (R10/C35) with R25 removed**. Do not install on an unmodified board without checking the wiring and reset configuration. See [display reset and GPIO5 allocation](../docs/technical/MINIAMUSED_V1_3_1_DISPLAY_RESET.md).

## Install

1. Check the [hardware reset note](../docs/technical/MINIAMUSED_V1_3_1_DISPLAY_RESET.md) and match the actual board revision, Flash size and partition scheme.
2. Open [`RTAL_MINIAMUSED_1_3_1_FINAL.ino`](RTAL_MINIAMUSED_1_3_1_FINAL/RTAL_MINIAMUSED_1_3_1_FINAL.ino) inside the identically named folder.
3. Keep the `.ino`, `.cpp`, `.h`, `lv_conf.h`, and splash sources together; compile with the project-compatible LVGL 8.4.0, Arduino_GFX and MIDI dependencies.
4. Test display reset, audio, DIN/USB MIDI, ARP, SEQ, LOAD/SAVE and SD startup before calling this modified build hardware-approved.

## Documentation

- [Project home](../README.md)
- [Detailed German manual (v1.3.0 with v1.3.1 hardware addendum)](../docs/RTAL_MiniAmused_v1.3.0_Handbuch.pdf)
- [v1.3.1 source-specific README](RTAL_MINIAMUSED_1_3_1_FINAL/README.md)
- [Hardware-reset notes](../docs/technical/MINIAMUSED_V1_3_1_DISPLAY_RESET.md)
- [SD factory library](../sdcard_content/README.md)

**Preset compatibility:** 128 possible positions (000–127); supplied factory bank holds 127 **V2** files (000–126). Saving with v1.3.x creates **V3** files; back up the card first because v1.2.7 cannot read V3 files.
