# Initial Load Cell Circuit

KiCad project for the capstone load cell PCB. The design is split into hierarchical sheets, one per subsystem.

## Opening the project

1. Install [KiCad](https://www.kicad.org/download/) (version 10 or newer).
2. Clone this repository, or download it as a ZIP.
3. Open `Initial_LoadCell_Circuit.kicad_pro` in KiCad.

## Versions

Each version is a commit in this repository's history. To open an older version, check out its commit, or use **Browse files** on that commit in GitHub and download it as a ZIP.

| Version | Summary | Details |
|---------|---------|---------|
| V4 | Separated power | Power supply and regulation moved onto their own sheet (`Power.kicad_sch`). |
| V5 | Moved to new nRF | Switched to the new nRF module (E73-2G4M08S1C, nRF52840). |
| V6.1 | Completed nRF52840 board (pre-layout review) | Full nRF52840 design, before the layout review. |
| V6.2 | Completed board using NORA | Same circuit with the u-blox NORA-B206 (nRF54L15) module as the MCU. |
| V7 | ESP32 version (prototype board) | 2-layer prototype using an ESP32-S3 module and 4× HX711 load cell amplifiers. |
| **V8** | **Final PCB using nRF52840 (post-layout review)** | **Current version.** nRF52840 board with the layout review changes applied. |

## Files

| File | Contents |
|------|----------|
| `Initial_LoadCell_Circuit.kicad_pro` | Project file (open this one) |
| `Initial_LoadCell_Circuit.kicad_sch` | Top-level schematic that links the subsystem sheets |
| `Initial_LoadCell_Circuit.kicad_pcb` | PCB layout |
| `Load Cells.kicad_sch` | Load cell inputs and signal conditioning |
| `Power.kicad_sch` | Power supply and regulation |
| `nRF_Module.kicad_sch` | nRF wireless microcontroller module |
| `Display, RTC, thermistor.kicad_sch` | Display, real-time clock and temperature sensing |
| `Initial_LoadCell_Circuit.kicad_prl` | Local view settings (not part of the design) |
