# AGENTS.md

## Repository scope

- This is a snapshot of Marlin configuration and LCD assets, not a complete firmware tree. There are no repo-local build, lint, or test commands.
- The firmware configuration is the matched pair `Play_BTT_SKR_Mini_E3_30/Configuration.h` and `Configuration_adv.h` (configuration format `02010301`). Keep both compatible with the Marlin checkout used to build them.
- Although the configuration started from the Ender-3 V2 example in the subproject README, it is tuned for a Printrbot Play. Do not replace it wholesale with Ender defaults.

## Sync and build

- `Play_BTT_SKR_Mini_E3_30/sync.sh` imports **from** `~/git/rngkll/Marlin/Marlin/` **into this repository**; it does not deploy changes to Marlin. It overwrites same-named local files and is not a clean mirror.
- Run the importer with `cd Play_BTT_SKR_Mini_E3_30 && bash sync.sh`. Its relative destinations make the working directory important, and the file is not executable. Compare both checkouts first: the external Marlin files may be newer than this snapshot.
- To compile these settings, copy both headers into `Marlin/` in a compatible Marlin checkout, then run `pio run -e STM32G0B1RE_btt` from that checkout's root. Check for uncommitted external configuration changes before overwriting them.

## Printer-specific traps

- Hardware is a BTT SKR Mini E3 V3.0 with TMC2209 drivers, a CR Touch configured through Marlin's `BLTOUCH` option, and a DWIN knob display using `DWIN_MARLINUI_PORTRAIT` (not Creality UI or ProUI).
- Preserve machine-specific values unless the task is to recalibrate or change hardware: 100 x 100 x 130 mm volume, Y homes to MAX, Z defaults to 2020 steps/mm, and the probe offset is `{ 20, 0, -2.75 }`.
- The snapshot uses `MESH_BED_LEVELING`, not an `AUTO_BED_LEVELING_*` mode, and has `TEMP_SENSOR_BED 0`. Do not treat these as obvious Ender migration errors without confirming intent.
- EEPROM is enabled, so stored settings can override changed header defaults. `M502` followed by `M500` reloads and saves defaults but also discards saved calibration; do not send it (or flash firmware / run motion G-code) without explicit user approval.
- LCD update archives are `LCD Files/DWIN_SET.tar.gz` for DWIN and `LCD Files/private.tar.gz` for DACAI. Display wiring/flashing and custom-bootscreen requirements are documented in the READMEs under `Play_BTT_SKR_Mini_E3_30/`.
- USB serial uses `minicom -D /dev/ttyACM0 -b 115200`. The README's `M43` pin debugging requires `PINS_DEBUGGING`, which is disabled in this snapshot.
