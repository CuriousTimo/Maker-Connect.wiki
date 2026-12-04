## How they connect

| Devices | How they connect | The one reference | On real hardware |
|---|---|---|---|
| **Prusa MINI** (Buddy 8.0.2) | Its own firmware, Prusa Connect's WebSocket: no agent | Buddy 8.0.2, Prusa's self-hosted Prusa Connect | Yes: a MINI on Buddy 8.0.2 |
| **Prusa MK3.5** (Buddy 8.0.3) | Its own firmware, Prusa Connect's WebSocket: no agent | Buddy 8.0.2, Prusa's self-hosted Prusa Connect | Yes: an MK3.5 on Buddy 8.0.3 |
| **3D printers on Marlin** | Agent, USB serial (Linux, macOS and Windows; on Windows files are tested in CI, not yet with a printer, [#185](https://github.com/CuriousTimo/Maker-Connect/issues/185); the printer's SD card listed and printed, read only, [#84](https://github.com/CuriousTimo/Maker-Connect/issues/84)) | OctoPrint 1.11.8; Bed Level Visualizer 1.1.2 for the mesh | Yes: an AtomX MK3 on Marlin 2.1.2.10 |
| **DYMO LabelManager PnP** (tape) | Agent, USB HID: no driver | labelle | Yes |
| **DYMO LabelWriter 450** (labels) | Agent, USB: no driver | DYMO's CUPS driver 1.4.0, DYMO Connect's catalogue | Yes |
| **DYMO LabelWriter 320** (labels) | Agent, USB: no driver | DYMO's CUPS driver 1.4.0, the rolls from DYMO Connect's catalogue | Yes |
| **Network cameras** (RTSP, ONVIF) | Straight to the hub | retina, go2rtc | Yes: an LSC Smart Connect camera |

**Lasers on GRBL** (LaserFoundry v0.6.0) are on the agent, reporting only so far ([#163](https://github.com/CuriousTimo/Maker-Connect/issues/163); buttons and jobs: [#164](https://github.com/CuriousTimo/Maker-Connect/issues/164)). Ported and proved, not yet on the agent in v2: **DYMO M-series scales** (usbscale, [#129](https://github.com/CuriousTimo/Maker-Connect/issues/129)), **USB webcams** (nokhwa, [#5](https://github.com/CuriousTimo/Maker-Connect/issues/5)). Still to port: the **Prusa MK3S and MK2.5S** (PrusaLink, [#78](https://github.com/CuriousTimo/Maker-Connect/issues/78)). **Klipper** through Moonraker connects by itself, not yet checked against Moonraker nor tried on a real printer ([#9](https://github.com/CuriousTimo/Maker-Connect/issues/9)).

| The agent runs on | Build | On real hardware |
|---|---|---|
| Linux ARM64: Raspberry Pi 4 and 5, Orange Pi Zero3 | `linux-aarch64` | Yes: a Raspberry Pi |
| macOS, Apple silicon; Windows 10/11, x64 | `macos-aarch64`, `windows-x86_64.exe` | Both run (2026-11-23). Windows: a Marlin printer connected and answering; files tested in CI, not yet with a printer ([#185](https://github.com/CuriousTimo/Maker-Connect/issues/185)); a release for both: [#141](https://github.com/CuriousTimo/Maker-Connect/issues/141) |

### Marlin firmware settings

What a Marlin printer's firmware needs for Maker Connect, and what the agent does with each option. The agent follows OctoPrint 1.11.8: it reads the `Cap:` lines of `M115` and uses a feature only when the printer says it has it. The settings of the AtomX MK3 are in the fork [CuriousTimo/Marlin, `MyBuilds---AtomX-MK3s`](https://github.com/CuriousTimo/Marlin/tree/MyBuilds---AtomX-MK3s), on Marlin 2.1.2.10.

| Option (`Configuration_adv.h`) | `M115` says | What Maker Connect does with it |
|---|---|---|
| `AUTO_REPORT_POSITION` | `Cap:AUTOREPORT_POS:1` | Asks the printer to report the head's position by itself (`M154 S…`, as OctoPrint does). Without it, the Controls tab offers to read X, Y and Z with `M114`. |
| `AUTO_REPORT_SD_STATUS` | `Cap:AUTOREPORT_SD_STATUS:1` | Asks for the SD card's print progress by itself (`M27 S…`, as OctoPrint does). It is used for prints from the printer's own SD card, and those are not supported yet ([#84](https://github.com/CuriousTimo/Maker-Connect/issues/84)). |
| `EMERGENCY_PARSER` | `Cap:EMERGENCY_PARSER:1` | Lets the printer act on `M112`, `M108` and `M410` at once, even while it is busy. The agent sends these three ahead of its queue whether the printer has this option or not (OctoPrint's `serial.emergencyCommands`). Without the option, a busy printer only reads them when it gets to them. |
| `HOST_ACTION_COMMANDS` | `Cap:HOST_ACTION_COMMANDS:1` | Lets the printer ask for something with `//action:` lines, such as `start`, `cancel`, `pause` or `resume` from its own screen. The agent handles these lines as OctoPrint does. |
| `LONG_FILENAME_HOST_SUPPORT` | `Cap:LONG_FILENAME:1` | Gives the long names of files on the printer's SD card (`M33`). It is used for the SD card, which is not supported yet ([#84](https://github.com/CuriousTimo/Maker-Connect/issues/84)). |
| `M115_GEOMETRY_REPORT` | `area:{…}` | Gives the bed's size (its `work` area) for a printer without a profile, when the space set none on the **Machine** tab; a size set there stays the size ([#152](https://github.com/CuriousTimo/Maker-Connect/issues/152)). Without the option, set the size there. |
| `SET_PROGRESS_MANUALLY` with `SET_PROGRESS_PERCENT` and `SET_REMAINING_TIME` | `Cap:BUILD_PERCENT:1` | Shows the progress and the time left that the agent sends, on the printer's screen (`M73 P… R…`, sent the way PrusaLink sends it, [#187](https://github.com/CuriousTimo/Maker-Connect/issues/187)). OctoPrint sends no `M73`; this is the one exception the owner allowed for Marlin. |
| `SHOW_REMAINING_TIME` | | Puts that time left on the screen. |

The AtomX MK3 also has `HEATER_0_MINTEMP` and `BED_MINTEMP` set to 1 °C (`Configuration.h`). The workshop is about 5 °C in winter, and with the usual 5 °C limit Marlin stopped with MINTEMP before it could heat. This is a setting for that room, not something Maker Connect needs.

## The machines

Every machine Maker Connect has a profile for: 332 machines of 99 brands. When a machine reports its model (a Prusa MINI on Prusa Connect gives its printer type), the hub picks the matching profile; otherwise it is chosen on the machine's **Machine** tab. A Marlin printer names itself with `M115`: when exactly one profile has that name, it gets that profile by itself. The agent itself does not recognise machines: on its page you turn on the device's card and, for a Marlin printer or a laser, choose its serial port. A virtual one of each can be added to try it.

Most 3D printers come from [Marlin's example configurations](https://github.com/MarlinFirmware/Configurations) (marlin-configurations@ef42fa5), more from [Klipper's printer configurations](https://github.com/Klipper3d/klipper/tree/master/config) (klipper-config@0cee841: those Marlin's do not have; a printer on Klipper is not connected yet); the others were made by hand. Made by `scripts/import-profiles.sh`.

### 3DFabXYZ

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Migbot | 3D printer | 219 × 280 × 200 mm | marlin 2.1.3 | Marlin's examples |

### 3DMatik

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| XL | 3D printer | 200 × 300 × 200 mm | marlin 2.1.3 | Marlin's examples |

### ADIMLab

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Gantry v1 | 3D printer | 325 × 325 × 415 mm | marlin 2.1.3 | Marlin's examples |
| Gantry v2 | 3D printer | 310 × 310 × 410 mm | marlin 2.1.3 | Marlin's examples |

### Alfawise

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| U20 | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| U20-bltouch | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| U30 | 3D printer | 230 × 222 × 250 mm | klipper | Klipper's configs |

### AliExpress

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| CL-260 | 3D printer | 220 × 220 × 260 mm | marlin 2.1.3 | Marlin's examples |
| UM2pExt | 3D printer | 220 × 220 × 300 mm | marlin 2.1.3 | Marlin's examples |

### Anet

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| A2 | 3D printer | 220 × 220 × 200 mm | marlin 2.1.3 | Marlin's examples |
| A2plus | 3D printer | 220 × 270 × 200 mm | marlin 2.1.3 | Marlin's examples |
| A4 | 3D printer | 140 × 140 × 215 mm | klipper | Klipper's configs |
| A6 | 3D printer | 222 × 222 × 230 mm | marlin 2.1.3 | Marlin's examples |
| A8 | 3D printer | 220 × 220 × 240 mm | marlin 2.1.3 | Marlin's examples |
| A8plus | 3D printer | 300 × 300 × 370 mm | marlin 2.1.3 | Marlin's examples |
| A9 | 3D printer | 159 × 159 × 200 mm | marlin 2.1.3 | Marlin's examples |
| E10 | 3D printer | 220 × 270 × 290 mm | marlin 2.1.3 | Marlin's examples |
| E16 | 3D printer | 300 × 300 × 300 mm | marlin 2.1.3 | Marlin's examples |
| ET4 | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| ET4-Pro | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| ET4X | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| ET5 | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| ET5-Pro | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| ET5X | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |

### AnyCubic

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| 4Max | 3D printer | 205 × 215 × 305 mm | klipper | Klipper's configs |
| 4Max Pro 2.0 | 3D printer | 270 × 215 × 195 mm | klipper | Klipper's configs |
| Chiron | 3D printer | 400 × 400 × 455 mm | marlin 2.1.3 | Marlin's examples |
| Kobra Go | 3D printer | 236 × 230 × 255 mm | klipper | Klipper's configs |
| Kobra Plus | 3D printer | 304 × 300 × 350 mm | klipper | Klipper's configs |
| KobraMax | 3D printer | 400 × 400 × 450 mm | marlin 2.1.3 | Marlin's examples |
| Kossel | 3D printer | 200 × 200 × 273 mm | klipper | Klipper's configs |
| Kossel Plus | 3D printer | 230 × 230 × 296 mm | klipper | Klipper's configs |
| Mega Zero | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Mega Zero 2.0 | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Vyper | 3D printer | 246 × 255 × 265 mm | marlin 2.1.3 | Marlin's examples |
| i3 | 3D printer | 210 × 210 × 250 mm | marlin 2.1.3 | Marlin's examples |
| i3 Mega | 3D printer | 210 × 210 × 205 mm | marlin 2.1.3 | Marlin's examples |

### Artillery

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Genius | 3D printer | 220 × 230 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Genius Pro | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Hornet | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Sidewinder X1 | 3D printer | 300 × 300 × 385 mm | marlin 2.1.3 | Marlin's examples |
| Sidewinder X2 | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| Sidewinder X3 Plus | 3D printer | 315 × 315 × 400 mm | klipper | Klipper's configs |

### AtomStack

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| A5 Pro | Laser | 410 × 400 mm | grbl | by hand |

### Atomstack

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| S20 Pro | Laser | 400 × 400 mm | grbl | by hand |
| X20 Pro | Laser | 400 × 400 mm | grbl | by hand |

### Azteeg

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| X5GT | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |

### BIBO

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| TouchX | 3D printer | 220 × 186 × 186 mm | marlin 2.1.3 | Marlin's examples |

### BIQU

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| B1 | 3D printer | 235 × 235 × 270 mm | marlin 2.1.3 | Marlin's examples |
| B1 SE | 3D printer | 235 × 235 × 270 mm | marlin 2.1.3 | Marlin's examples |
| B1 SE Plus | 3D printer | 310 × 310 × 340 mm | marlin 2.1.3 | Marlin's examples |
| BX | 3D printer | 250 × 250 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Hurakan | 3D printer | 231 × 235 × 270 mm | marlin 2.1.3 | Marlin's examples |
| Thunder Standard | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |

### BQ

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Hephestos | 3D printer | 215 × 210 × 180 mm | marlin 2.1.3 | Marlin's examples |
| Hephestos_2 | 3D printer | 210 × 297 × 210 mm | marlin 2.1.3 | Marlin's examples |
| WITBOX | 3D printer | 297 × 210 × 200 mm | marlin 2.1.3 | Marlin's examples |

### CNC

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| miniRambo | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |

### CTC

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| A13 | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Bizer | 3D printer | 200 × 150 × 150 mm | marlin 2.1.3 | Marlin's examples |
| i3 2560 Rev A | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |

### Copymaster3D

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| 300 | 3D printer | 310 × 310 × 400 mm | marlin 2.1.3 | Marlin's examples |
| 400 | 3D printer | 410 × 410 × 400 mm | marlin 2.1.3 | Marlin's examples |
| 500 | 3D printer | 510 × 510 × 500 mm | marlin 2.1.3 | Marlin's examples |

### Creality

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| CR-10 | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| CR-10 Max | 3D printer | 470 × 470 × 470 mm | marlin 2.1.3 | Marlin's examples |
| CR-10 Mini | 3D printer | 300 × 220 × 300 mm | marlin 2.1.3 | Marlin's examples |
| CR-10 S4 | 3D printer | 400 × 400 × 400 mm | marlin 2.1.3 | Marlin's examples |
| CR-10 S5 | 3D printer | 510 × 510 × 510 mm | marlin 2.1.3 | Marlin's examples |
| CR-10 Smart Pro | 3D printer | 305 × 302 × 400 mm | klipper | Klipper's configs |
| CR-10 V2 | 3D printer | 310 × 310 × 400 mm | marlin 2.1.3 | Marlin's examples |
| CR-10 V3 | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| CR-10S | 3D printer | 296 × 298 × 400 mm | marlin 2.1.3 | Marlin's examples |
| CR-10S Pro | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| CR-10S Pro V2 | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| CR-20 | 3D printer | 235 × 235 × 250 mm | marlin 2.1.3 | Marlin's examples |
| CR-20 Pro | 3D printer | 235 × 235 × 250 mm | marlin 2.1.3 | Marlin's examples |
| CR-30 PrintMill | 3D printer | 220 × 250 × 20000000 mm | marlin 2.1.3 | Marlin's examples |
| CR-5 Pro HT | 3D printer | 300 × 220 × 380 mm | klipper | Klipper's configs |
| CR-6 SE | 3D printer | 235 × 235 × 250 mm | marlin 2.1.3 | Marlin's examples |
| CR-8 | 3D printer | 220 × 220 × 310 mm | marlin 2.1.3 | Marlin's examples |
| Ender-2 | 3D printer | 150 × 150 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Ender-2 Pro | 3D printer | 165 × 165 × 180 mm | marlin 2.1.3 | Marlin's examples |
| Ender-3 | 3D printer | 235 × 235 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Ender-3 Max | 3D printer | 300 × 300 × 340 mm | marlin 2.1.3 | Marlin's examples |
| Ender-3 Max Neo | 3D printer | 300 × 300 × 320 mm | marlin 2.1.3 | Marlin's examples |
| Ender-3 Neo | 3D printer | 235 × 235 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Ender-3 Pro | 3D printer | 235 × 235 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Ender-3 S1 | 3D printer | 220 × 220 × 270 mm | marlin 2.1.3 | Marlin's examples |
| Ender-3 S1 Plus | 3D printer | 300 × 300 × 300 mm | marlin 2.1.3 | Marlin's examples |
| Ender-3 S1 Pro | 3D printer | 220 × 220 × 270 mm | marlin 2.1.3 | Marlin's examples |
| Ender-3 V2 | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Ender-3 V2 Neo | 3D printer | 235 × 235 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Ender-4 | 3D printer | 220 × 220 × 310 mm | marlin 2.1.3 | Marlin's examples |
| Ender-5 | 3D printer | 220 × 220 × 300 mm | marlin 2.1.3 | Marlin's examples |
| Ender-5 Plus | 3D printer | 358 × 370 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Ender-5 Pro | 3D printer | 220 × 220 × 300 mm | marlin 2.1.3 | Marlin's examples |
| Ender-5 S1 | 3D printer | 220 × 220 × 280 mm | marlin 2.1.3 | Marlin's examples |
| Ender-6 | 3D printer | 260 × 260 × 400 mm | marlin 2.1.3 | Marlin's examples |
| Falcon2 22W | Laser | 400 × 415 mm | grbl | by hand |
| Sermoon D1 | 3D printer | 290 × 270 × 320 mm | marlin 2.1.3 | Marlin's examples |
| Sermoon V1 | 3D printer | 177 × 177 × 166 mm | marlin 2.1.3 | Marlin's examples |

### DYMO

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| LabelManager PnP | Label printer | 6, 9, 12 mm tape | dymo-d1 | by hand |
| LabelWriter 320 | Label printer |  mm tape | dymo-lw | by hand |
| LabelWriter 450 | Label printer |  mm tape | dymo-lw | by hand |

### Dagoma

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Disco Ultimate | 3D printer | 205 × 205 × 200 mm | marlin 2.1.3 | Marlin's examples |

### Daycom

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| 3DP-100 | 3D printer | 149 × 149 × 99 mm | marlin 2.1.3 | Marlin's examples |

### E3D

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| BigBox Dual | 3D printer | 260 × 200 × 300 mm | marlin 2.1.3 | Marlin's examples |

### EXP3D

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Imprimante multifonction | 3D printer | 300 × 210 × 185 mm | marlin 2.1.3 | Marlin's examples |

### EasyThreeD

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| ET4000PLUS | 3D printer | 100 × 100 × 100 mm | marlin 2.1.3 | Marlin's examples |

### Eazao

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Zero | 3D printer | 150 × 150 × 240 mm | marlin 2.1.3 | Marlin's examples |

### Elegoo

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Neptune 2 | 3D printer | 235 × 235 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Neptune 3 Max | 3D printer | 430 × 430 × 506 mm | marlin 2.1.3 | Marlin's examples |
| Neptune 3 Plus | 3D printer | 330 × 330 × 410 mm | marlin 2.1.3 | Marlin's examples |
| Neptune 3 Pro | 3D printer | 235 × 234 × 283 mm | marlin 2.1.3 | Marlin's examples |

### Eryone

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| ER-20 | 3D printer | 250 × 235 × 250 mm | klipper | Klipper's configs |
| Thinker SE | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| Thinker V2 | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |

### FLSUN

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Q5 | 3D printer | 200 × 200 × 220 mm | klipper | Klipper's configs |
| QQ-S | 3D printer | 250 × 250 × 370 mm | klipper | Klipper's configs |

### FYSETC

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| AIO_II | 3D printer | 235 × 235 × 260 mm | marlin 2.1.3 | Marlin's examples |
| F6_13 | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| S6 | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |

### Felix

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| DUAL | 3D printer | 255 × 205 × 235 mm | marlin 2.1.3 | Marlin's examples |
| Single | 3D printer | 255 × 205 × 235 mm | marlin 2.1.3 | Marlin's examples |

### FlashForge

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Creator 2X | 3D printer | 230 × 150 × 150 mm | marlin 2.1.3 | Marlin's examples |
| CreatorPro | 3D printer | 227 × 148 × 150 mm | marlin 2.1.3 | Marlin's examples |

### FlyingBear

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| FlyingBearGhost_v3 | 3D printer | 230 × 230 × 210 mm | marlin 2.1.3 | Marlin's examples |
| P902 | 3D printer | 220 × 220 × 275 mm | marlin 2.1.3 | Marlin's examples |
| P905H | 3D printer | 218 × 218 × 200 mm | marlin 2.1.3 | Marlin's examples |

### Fokoos

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Odin-5 F3 | 3D printer | 235 × 235 × 250 mm | klipper | Klipper's configs |

### FolgerTech

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| FT-5 R2 | 3D printer | 300 × 300 × 380 mm | marlin 2.1.3 | Marlin's examples |

### Formbot

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Raptor | 3D printer | 400 × 400 × 500 mm | marlin 2.1.3 | Marlin's examples |

### Geeetech

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| 301 | 3D printer | 188 × 188 × 216 mm | klipper | Klipper's configs |
| A10 | 3D printer | 230 × 230 × 260 mm | marlin 2.1.3 | Marlin's examples |
| A10D | 3D printer | 220 × 220 × 260 mm | marlin 2.1.3 | Marlin's examples |
| A10M | 3D printer | 230 × 230 × 260 mm | marlin 2.1.3 | Marlin's examples |
| A10PRO | 3D printer | 230 × 230 × 260 mm | marlin 2.1.3 | Marlin's examples |
| A10T | 3D printer | 230 × 230 × 260 mm | marlin 2.1.3 | Marlin's examples |
| A20 | 3D printer | 255 × 255 × 250 mm | marlin 2.1.3 | Marlin's examples |
| A20M | 3D printer | 255 × 255 × 250 mm | marlin 2.1.3 | Marlin's examples |
| A20T | 3D printer | 255 × 255 × 250 mm | marlin 2.1.3 | Marlin's examples |
| A30 | 3D printer | 320 × 320 × 420 mm | marlin 2.1.3 | Marlin's examples |
| A30M | 3D printer | 320 × 320 × 420 mm | marlin 2.1.3 | Marlin's examples |
| A30T | 3D printer | 320 × 320 × 420 mm | marlin 2.1.3 | Marlin's examples |
| D200 | 3D printer | 300 × 180 × 180 mm | marlin 2.1.3 | Marlin's examples |
| Duplicator5 | 3D printer | 265 × 138 × 151 mm | marlin 2.1.3 | Marlin's examples |
| E180 | 3D printer | 130 × 130 × 130 mm | marlin 2.1.3 | Marlin's examples |
| GT2560 | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| I3_Pro_X-GT2560 | 3D printer | 205 × 230 × 170 mm | marlin 2.1.3 | Marlin's examples |
| M201 | 3D printer | 280 × 220 × 160 mm | marlin 2.1.3 | Marlin's examples |
| MeCreator2 | 3D printer | 160 × 160 × 162 mm | marlin 2.1.3 | Marlin's examples |
| Me_creator | 3D printer | 160 × 160 × 155 mm | marlin 2.1.3 | Marlin's examples |
| Me_ducer | 3D printer | 200 × 150 × 150 mm | marlin 2.1.3 | Marlin's examples |
| PI3A PRO | 3D printer | 220 × 220 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Prusa i3 Pro B | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Prusa i3 Pro C | 3D printer | 200 × 200 × 180 mm | marlin 2.1.3 | Marlin's examples |
| Prusa i3 Pro W | 3D printer | 200 × 200 × 180 mm | marlin 2.1.3 | Marlin's examples |

### Hictop

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| 3DP-17 | 3D printer | 220 × 220 × 180 mm | marlin 2.1.3 | Marlin's examples |

### Hiprecy

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Leo | 3D printer | 220 × 230 × 260 mm | klipper | Klipper's configs |

### Infitary

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| i3-M508 | 3D printer | 205 × 205 × 185 mm | marlin 2.1.3 | Marlin's examples |

### Intamsys

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| FunmatHT 4988 | 3D printer | 260 × 260 × 260 mm | marlin 2.1.3 | Marlin's examples |

### JGAurora

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| A1 | 3D printer | 310 × 305 × 310 mm | marlin 2.1.3 | Marlin's examples |
| A3 | 3D printer | 200 × 200 × 180 mm | marlin 2.1.3 | Marlin's examples |
| A5 | 3D printer | 305 × 305 × 320 mm | marlin 2.1.3 | Marlin's examples |
| A5S | 3D printer | 310 × 310 × 330 mm | marlin 2.1.3 | Marlin's examples |
| Magic | 3D printer | 236 × 223 × 250 mm | marlin 2.1.3 | Marlin's examples |

### Kingroon

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| KP3 | 3D printer | 180 × 180 × 180 mm | marlin 2.1.3 | Marlin's examples |
| KP3S | 3D printer | 165 × 170 × 180 mm | marlin 2.1.3 | Marlin's examples |
| KP3S_Pro | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| KP5L-DIY | 3D printer | 312 × 312 × 350 mm | marlin 2.1.3 | Marlin's examples |

### Labists

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| ET4 | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |

### Longer

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| LK4 Pro | 3D printer | 235 × 235 × 250 mm | klipper | Klipper's configs |
| LK4 X | 3D printer | 265 × 220 × 250 mm | klipper | Klipper's configs |
| LK5 | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| Laser B1 | Laser | 450 × 440 mm | grbl | by hand |
| Ray5 10W | Laser | 400 × 400 mm | grbl | by hand |
| Ray5 20W | Laser | 400 × 365 mm | grbl | by hand |

### LulzBot

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Mini | 3D printer | 159 × 173 × 162 mm | klipper | Klipper's configs |
| Mini 2 | 3D printer | 168 × 192 × 185 mm | klipper | Klipper's configs |
| TAZ 6 | 3D printer | 300 × 306 × 270 mm | klipper | Klipper's configs |
| TAZ4 | 3D printer | 298 × 275 × 250 mm | marlin 2.1.3 | Marlin's examples |

### MBot

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Cube | 3D printer | 200 × 200 × 180 mm | marlin 2.1.3 | Marlin's examples |

### MTW

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Create | 3D printer | 250 × 320 × 225 mm | klipper | Klipper's configs |

### MZ3D

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| 360 | 3D printer | 170 × 160 × 149 mm | marlin 2.1.3 | Marlin's examples |

### MakerBot

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Replicator 2 | 3D printer | 230 × 150 × 150 mm | marlin 2.1.3 | Marlin's examples |
| Replicator Dual | 3D printer | 227 × 148 × 150 mm | marlin 2.1.3 | Marlin's examples |
| Replicator Single | 3D printer | 227 × 148 × 150 mm | marlin 2.1.3 | Marlin's examples |

### MakerFarm

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Pegasus 12 | 3D printer | 250 × 250 × 250 mm | marlin 2.1.3 | Marlin's examples |

### MakerGear

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| M2 Rev H | 3D printer | 200 × 250 × 210 mm | marlin 2.1.3 | Marlin's examples |

### MakerTech3D

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Proforge2sDual | 3D printer | 300 × 200 × 250 mm | marlin 2.1.3 | Marlin's examples |

### Malyan

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| M150 | 3D printer | 200 × 200 × 180 mm | marlin 2.1.3 | Marlin's examples |
| M180 | 3D printer | 230 × 160 × 180 mm | marlin 2.1.3 | Marlin's examples |
| M200 | 3D printer | 120 × 120 × 120 mm | marlin 2.1.3 | Marlin's examples |

### Micromake

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| C1 | 3D printer | 240 × 240 × 260 mm | marlin 2.1.3 | Marlin's examples |
| D1 | 3D printer | 160 × 160 × 320 mm | klipper | Klipper's configs |

### Mks

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Robin | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Robin_Lite3 | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Robin_Pro | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Sbase | 3D printer | 213 × 220 × 200 mm | marlin 2.1.3 | Marlin's examples |

### Modix

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Big60 | 3D printer | 600 × 600 × 600 mm | marlin 2.1.3 | Marlin's examples |

### Monoprice

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| MP Mini Delta | 3D printer | 100 × 100 × 125 mm | klipper | Klipper's configs |
| MP Select Mini V1 | 3D printer | 120 × 120 × 120 mm | klipper | Klipper's configs |
| MP Select Mini V2 | 3D printer | 120 × 120 × 120 mm | klipper | Klipper's configs |

### NEJE

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| 3 Max V2 | Laser | 750 × 460 mm | grbl | by hand |

### ORD Bot

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Hadron | 3D printer | 200 × 200 × 170 mm | marlin 2.1.3 | Marlin's examples |

### Opulo

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Lumen_REV3 | 3D printer | 435 × 485 × 59 mm | marlin 2.1.3 | Marlin's examples |
| Lumen_REV4 | 3D printer | 433 × 487 × 63 mm | marlin 2.1.3 | Marlin's examples |

### Ortur

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Laser Master 2 Pro S2 (10W module) | Laser | 400 × 400 mm | grbl | by hand |
| Laser Master 3 (10W module) | Laser | 400 × 400 mm | grbl | by hand |
| Laser Master 3 LE 5W | Laser | 400 × 400 mm | grbl | by hand |

### Printrbot

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| PrintrboardG2 | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Simple Metal RevD | 3D printer | 152 × 152 × 152 mm | marlin 2.1.3 | Marlin's examples |
| Simple_Metal_RevF6 | 3D printer | 152 × 152 × 152 mm | marlin 2.1.3 | Marlin's examples |

### Prusa

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| MK3 | 3D printer | 250 × 210 × 320 mm | marlin 2.1.3 | Marlin's examples |
| Original Prusa MINI/+ | 3D printer | 180 × 180 × 180 mm | prusa-buddy | by hand |
| Original Prusa MK3.5 | 3D printer | 250 × 210 × 210 mm | prusa-buddy | by hand |
| Original Prusa MK3.5S | 3D printer | 250 × 210 × 210 mm | prusa-buddy | by hand |
| Original Prusa MK3.9 | 3D printer | 250 × 210 × 220 mm | prusa-buddy | by hand |
| Original Prusa MK3.9S | 3D printer | 250 × 210 × 220 mm | prusa-buddy | by hand |
| Original Prusa MK4 | 3D printer | 250 × 210 × 220 mm | prusa-buddy | by hand |
| Original Prusa MK4S | 3D printer | 250 × 210 × 220 mm | prusa-buddy | by hand |
| Original Prusa XL | 3D printer | 360 × 360 × 360 mm | prusa-buddy | by hand |
| Original Prusa i3 MK2 | 3D printer | 250 × 210 × 200 mm | prusa | by hand |
| Original Prusa i3 MK2.5 | 3D printer | 250 × 210 × 200 mm | prusa | by hand |
| Original Prusa i3 MK2.5S | 3D printer | 250 × 210 × 200 mm | prusa | by hand |
| Original Prusa i3 MK2S | 3D printer | 250 × 210 × 200 mm | prusa | by hand |
| Original Prusa i3 MK3 | 3D printer | 250 × 210 × 210 mm | prusa | by hand |
| Original Prusa i3 MK3S/+ | 3D printer | 250 × 210 × 210 mm | prusa | by hand |
| Original Prusa iX | 3D printer | 260 × 260 × 175 mm | prusa-buddy | by hand |
| Prusa CORE One | 3D printer | 250 × 220 × 270 mm | prusa-buddy | by hand |
| Prusa CORE One INDX | 3D printer | 248 × 205 × 270 mm | prusa-buddy | by hand |
| Prusa CORE One L | 3D printer | 300 × 300 × 330 mm | prusa-buddy | by hand |
| Prusa CORE One L INDX | 3D printer | 301 × 275 × 330 mm | prusa-buddy | by hand |
| Prusa Signature Oak | 3D printer | 250 × 220 × 270 mm | prusa-buddy | by hand |
| Prusa XL+ | 3D printer | 360 × 360 × 360 mm | prusa-buddy | by hand |

### Qidi

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Qidi 1 | 3D printer | 230 × 150 × 150 mm | marlin 2.1.3 | Marlin's examples |

### Raiscube

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| A8r | 3D printer | 210 × 210 × 225 mm | marlin 2.1.3 | Marlin's examples |

### RapideLite

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| RL200 | 3D printer | 200 × 200 × 190 mm | marlin 2.1.3 | Marlin's examples |

### RatRig

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| V-Minion | 3D printer | 180 × 180 × 180 mm | klipper | Klipper's configs |

### Renkforce

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| RF100 | 3D printer | 105 × 110 × 105 mm | marlin 2.1.3 | Marlin's examples |
| RF100XL | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| RF100v2 | 3D printer | 120 × 120 × 120 mm | marlin 2.1.3 | Marlin's examples |

### RepRapPro

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Huxley | 3D printer | 140 × 140 × 80 mm | marlin 2.1.3 | Marlin's examples |

### RepRapWorld

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Megatronics | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Minitronics11 | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Minitronics20 | CNC | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |

### Robo3D

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| R1+ | 3D printer | 240 × 254 × 240 mm | marlin 2.1.3 | Marlin's examples |
| R2 | 3D printer | 195 × 195 × 250 mm | klipper | Klipper's configs |

### Rolohaun

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Rook MK1 | 3D printer | 110 × 110 × 110 mm | marlin 2.1.3 | Marlin's examples |

### STM32

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Black_STM32F407VET6 | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| STM32F103RE | 3D printer | 200 × 200 × 180 mm | marlin 2.1.3 | Marlin's examples |

### Sculpfun

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| S30 Pro | Laser | 380 × 385 mm | grbl | by hand |
| S30 Pro Max | Laser | 410 × 400 mm | grbl | by hand |
| S9 | Laser | 410 × 415 mm | grbl | by hand |

### SeeMeCNC

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Rostock MAX v2 | 3D printer | 350 × 350 × 380 mm | klipper | Klipper's configs |

### Simax

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Mi-M200 | 3D printer | 235 × 235 × 250 mm | marlin 2.1.3 | Marlin's examples |

### Sovol

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| SV-01 | 3D printer | 290 × 250 × 310 mm | marlin 2.1.3 | Marlin's examples |
| SV-02 | 3D printer | 290 × 255 × 300 mm | marlin 2.1.3 | Marlin's examples |
| SV-03 | 3D printer | 360 × 360 × 410 mm | marlin 2.1.3 | Marlin's examples |
| SV-05 | 3D printer | 220 × 220 × 300 mm | marlin 2.1.3 | Marlin's examples |
| SV-06 | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |
| SV-06 Plus | 3D printer | 300 × 300 × 340 mm | marlin 2.1.3 | Marlin's examples |

### Sunlu

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| S8 | 3D printer | 310 × 310 × 400 mm | marlin 2.1.3 | Marlin's examples |
| T3 | 3D printer | 230 × 230 × 250 mm | marlin 2.1.3 | Marlin's examples |

### TPARA

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| AXEL_TPARA | 3D printer | 200 × 200 × 295 mm | marlin 2.1.3 | Marlin's examples |

### Tevo

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Flash | 3D printer | 235 × 235 × 250 mm | klipper | Klipper's configs |
| Michelangelo | 3D printer | 150 × 150 × 160 mm | marlin 2.1.3 | Marlin's examples |
| Nereus | 3D printer | 320 × 320 × 400 mm | marlin 2.1.3 | Marlin's examples |
| Tarantula | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Tarantula Pro | 3D printer | 240 × 240 × 260 mm | marlin 2.1.3 | Marlin's examples |
| Tornado | 3D printer | 310 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |

### Tinkerine

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Ditto Pro | 3D printer | 225 × 165 × 205 mm | marlin 2.1.3 | Marlin's examples |

### Tronxy

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Crux 1 | 3D printer | 180 × 180 × 180 mm | klipper | Klipper's configs |
| D01 | 3D printer | 220 × 220 × 220 mm | marlin 2.1.3 | Marlin's examples |
| P802E | 3D printer | 220 × 220 × 210 mm | klipper | Klipper's configs |
| P802M | 3D printer | 220 × 220 × 230 mm | klipper | Klipper's configs |
| X1 | 3D printer | 150 × 150 × 150 mm | marlin 2.1.3 | Marlin's examples |
| X3A | 3D printer | 220 × 220 × 316 mm | marlin 2.1.3 | Marlin's examples |
| X5S | 3D printer | 340 × 315 × 400 mm | marlin 2.1.3 | Marlin's examples |
| X5S-2E | 3D printer | 330 × 330 × 400 mm | marlin 2.1.3 | Marlin's examples |
| X5SA | 3D printer | 330 × 330 × 400 mm | marlin 2.1.3 | Marlin's examples |
| X5SA Pro | 3D printer | 330 × 330 × 400 mm | marlin 2.1.3 | Marlin's examples |
| X5SA-2E | 3D printer | 500 × 500 × 600 mm | marlin 2.1.3 | Marlin's examples |
| X8 | 3D printer | 220 × 220 × 210 mm | klipper | Klipper's configs |
| XY100 | 3D printer | 120 × 140 × 130 mm | marlin 2.1.3 | Marlin's examples |
| XY2-Pro | 3D printer | 255 × 255 × 245 mm | marlin 2.1.3 | Marlin's examples |

### Turnigy

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Fabrikator | 3D printer | 150 × 150 × 105 mm | marlin 2.1.3 | Marlin's examples |

### Two Trees

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| BlueR | 3D printer | 235 × 235 × 280 mm | marlin 2.1.3 | Marlin's examples |
| BlueR Plus | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| SP-5_V3 | 3D printer | 297 × 297 × 300 mm | marlin 2.1.3 | Marlin's examples |
| Sapphire Plus | 3D printer | 300 × 295 × 250 mm | marlin 2.1.3 | Marlin's examples |
| Sapphire Pro | 3D printer | 235 × 235 × 235 mm | marlin 2.1.3 | Marlin's examples |
| TS2 | Laser | 450 × 450 mm | grbl | by hand |

### TwoTrees

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| TTS-10 Pro | Laser | 300 × 300 mm | grbl | by hand |

### UltiMachine

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Archim1 | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| Archim2 | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |

### Ultimaker

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Ultimaker 2 | 3D printer | 226 × 224 × 213 mm | marlin 2.1.3 | Marlin's examples |
| Ultimaker 3 Extended | 3D printer | 215 × 215 × 300 mm | marlin | by hand |
| Ultimaker Original (1.5.7) | 3D printer | 210 × 210 × 205 mm | marlin 2.1.3 | Marlin's examples |
| Ultimaker Original Plus (2.1.1) | 3D printer | 210 × 210 × 205 mm | marlin 2.1.3 | Marlin's examples |
| Ultimaker Original Plus DXU | 3D printer | 218 × 210 × 205 mm | marlin 2.1.3 | Marlin's examples |

### Velleman

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| K8200 | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| K8200 Upgraded | 3D printer | 200 × 200 × 200 mm | marlin 2.1.3 | Marlin's examples |
| K8400 | 3D printer | 200 × 180 × 190 mm | marlin 2.1.3 | Marlin's examples |
| K8800 | 3D printer | 210 × 210 × 295 mm | klipper | Klipper's configs |

### Voron

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| 0.2 | 3D printer | 120 × 120 × 120 mm | klipper | by hand |
| 2.4 250 | 3D printer | 250 × 250 × 210 mm | klipper | by hand |
| 2.4 300 | 3D printer | 300 × 300 × 260 mm | klipper | by hand |
| 2.4 350 | 3D printer | 350 × 350 × 310 mm | klipper | by hand |
| Legacy | 3D printer | 235 × 230 × 240 mm | klipper | by hand |
| Switchwire | 3D printer | 250 × 250 × 250 mm | klipper | by hand |
| Trident 250 | 3D printer | 250 × 250 × 250 mm | klipper | by hand |
| Trident 300 | 3D printer | 300 × 300 × 250 mm | klipper | by hand |
| Trident 350 | 3D printer | 350 × 350 × 250 mm | klipper | by hand |

### Voxelab

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Aquila | 3D printer | 220 × 220 × 250 mm | marlin 2.1.3 | Marlin's examples |

### WASP

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| PowerWASP | 3D printer | 261 × 193 × 192 mm | marlin 2.1.3 | Marlin's examples |

### Wanhao

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Duplicator 4S | 3D printer | 230 × 150 × 150 mm | marlin 2.1.3 | Marlin's examples |
| Duplicator 6 | 3D printer | 200 × 200 × 170 mm | marlin 2.1.3 | Marlin's examples |
| Duplicator 9 | 3D printer | 300 × 300 × 400 mm | marlin 2.1.3 | Marlin's examples |
| Duplicator i3 2.1 | 3D printer | 200 × 200 × 150 mm | marlin 2.1.3 | Marlin's examples |
| Duplicator i3 Mini | 3D printer | 125 × 140 × 100 mm | marlin 2.1.3 | Marlin's examples |
| Duplicator i3 Plus | 3D printer | 200 × 200 × 180 mm | marlin 2.1.3 | Marlin's examples |
| Duplicator i3 v2.1 | 3D printer | 200 × 200 × 180 mm | klipper | Klipper's configs |

### Weedo

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Tina2 | 3D printer | 100 × 120 × 100 mm | marlin 2.1.3 | Marlin's examples |

### Weistek

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| wt150 | 3D printer | 150 × 150 × 143 mm | marlin 2.1.3 | Marlin's examples |

### Zaribo

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Zaribo 320 (MK3S) | 3D printer | 250 × 210 × 320 mm | prusa | by hand |

### Zonestar

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| P802M | 3D printer | 200 × 200 × 220 mm | marlin 2.1.3 | Marlin's examples |
| P802QR2 | 3D printer | 220 × 220 × 240 mm | marlin 2.1.3 | Marlin's examples |

### gCreate

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| gMax1.5+ | 3D printer | 420 × 420 × 500 mm | marlin 2.1.3 | Marlin's examples |

### tvrrug

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| Round2 | 3D printer | 205 × 205 × 120 mm | marlin 2.1.3 | Marlin's examples |

### xTool

| Model | Kind | Size | Firmware | From |
|---|---|---|---|---|
| D1 Pro 10W | Laser | 430 × 400 mm | grbl | by hand |

