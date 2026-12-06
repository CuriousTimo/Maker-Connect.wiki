<!-- Made by scripts/hardware-page.py from docs/hardware.json; do not edit here. -->

What Maker Connect works with, and how each claim is proved. Every row has one status, and the script that makes this page refuses a row without its proof:

- **Verified on hardware**: tested on the real machine, with the date and the commit.
- **Same driver, not tested**: the reference's own source drives it like a verified model.
- **Audit done, waiting for hardware**: an audit with result identical.
- **Planned**: an issue.

The data is [docs/hardware.json](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/hardware.json); [maker-connect.xyz/hardware](https://maker-connect.xyz/hardware/) shows the same.

## 3D printers

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| Prusa MINI | Its own firmware (Buddy 8.0.2), Prusa Connect protocol | **Verified on hardware** | 2026-11-24, [e1d2d5b](https://github.com/CuriousTimo/Maker-Connect/commit/e1d2d5b): moving and heating (2026-11-21); files sent from the hub's Files page to its USB stick, and a file already on the stick left alone (#212); the files on its USB stick listed on the hub, with details and pictures (#87) |  |
| Prusa MK3.5 (Buddy 8.0.3) | Its own firmware, Prusa Connect protocol | **Verified on hardware** | 2026-12-04, [0e345bd](https://github.com/CuriousTimo/Maker-Connect/commit/0e345bd): registered with the hub, the files on its USB stick listed, and a print uploaded from PrusaSlicer and run through the hub to the end (#306) |  |
| Prusa MK2.5, MK2.5S, MK3, MK3S | Prusa's own PrusaLink, with the hub as its Connect | **Verified on hardware** | 2026-12-06, [7219922](https://github.com/CuriousTimo/Maker-Connect/commit/7219922): tried on an MK3 with PrusaLink on its Pi, approved by the owner |  |
| AtomX MK3 (Marlin 2.1.2.10) | Agent, USB serial | **Verified on hardware** | 2026-11-28, [ebda110](https://github.com/CuriousTimo/Maker-Connect/commit/ebda110): a 20 mm test cube (dry-cube-20mm.gcode) run from the hub: time left from the start (18 min, the slicer's estimate, #186), progress and time left on the printer's screen; the hub restarted at 57 % and the print ran on and ended as finished | The printer's own SD card is not supported yet ([#84](https://github.com/CuriousTimo/Maker-Connect/issues/84)). |
| Prusa MK3, MK3S, MK2.5S | Agent, USB serial (a port of PrusaLink) | **Audit done, waiting for hardware** | [prusalink-port.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/prusalink-port.md) | Coming to the agent ([#79](https://github.com/CuriousTimo/Maker-Connect/issues/79)). |
| Klipper printers | Moonraker | **Planned** | [#105](https://github.com/CuriousTimo/Maker-Connect/issues/105) | Tested against a simulated printer only. |

## Label printers

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| DYMO LabelManager PnP | Agent, USB (tape) | **Verified on hardware** | 2026-11-21, [982b2fb](https://github.com/CuriousTimo/Maker-Connect/commit/982b2fb): tape printed from the hub |  |
| DYMO LabelMANAGER PC, LabelMANAGER PC II, LabelPoint 350, LabelManager 280 | Agent, USB (tape) | **Same driver, not tested** | Driven like the DYMO LabelManager PnP: labelle 5e8f1e5, src/labelle/lib/constants.py:37-49 |  |
| DYMO LabelManager 420P, LabelManager Wireless PnP, MobileLabeler | Agent, USB (tape) | **Same driver, not tested** | Driven like the DYMO LabelManager PnP: labelle 5e8f1e5, src/labelle/lib/constants.py:37-49 | labelle itself calls these unconfirmed. |
| DYMO LabelWriter 450 | Agent, USB (labels) | **Verified on hardware** | 2026-11-21, [982b2fb](https://github.com/CuriousTimo/Maker-Connect/commit/982b2fb): labels printed from the hub, two side by side on an S0722530 roll |  |
| DYMO LabelWriter 450 Turbo, LabelWriter 450 DUO (labels) | Agent, USB (labels) | **Same driver, not tested** | Driven like the DYMO LabelWriter 450: dymo-cups-drivers 1.4.0, src/lw/raster2dymolw.cpp:92-98 | Driven with the 450's PPD. Their own (lw450t.ppd, lw450dl.ppd) is in the engine and audited (docs/audits/dymo-labelwriter-own-ppds.md); choosing it on the agent comes with [#220](https://github.com/CuriousTimo/Maker-Connect/issues/220). |
| DYMO LabelWriter 400 | Agent, USB (labels) | **Audit done, waiting for hardware** | [dymo-labelwriter-400.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/dymo-labelwriter-400.md) | Its own PPD (lw400.ppd) and DYMO Connect's rolls for it; not tried on a printer yet. |
| DYMO LabelWriter 400 Turbo, LabelWriter DUO (labels) | Agent, USB (labels) | **Same driver, not tested** | Driven like the DYMO LabelWriter 450: dymo-cups-drivers 1.4.0, src/lw/raster2dymolw.cpp:92-98 | Their own PPDs (lw400t.ppd, lwduol.ppd) are in the engine and audited (docs/audits/dymo-labelwriter-own-ppds.md); choosing them on the agent comes with [#220](https://github.com/CuriousTimo/Maker-Connect/issues/220). |
| DYMO LabelWriter 320 | Agent, USB (labels) | **Verified on hardware** | 2026-11-24, [386f000](https://github.com/CuriousTimo/Maker-Connect/commit/386f000): a label printed from the hub on a 99012 roll | Its place across the label is still open ([#233](https://github.com/CuriousTimo/Maker-Connect/issues/233)). |
| DYMO LabelWriter 330, LabelWriter 330 Turbo | Agent, USB (labels) | **Planned** | [#230](https://github.com/CuriousTimo/Maker-Connect/issues/230) | DYMO's filter drives them with its base class, as the 320; their own PPD is not in the agent yet. |
| DYMO LabelWriter 4XL, LabelWriter 300, 310, 315, LabelWriter SE450 | Agent, USB (labels) | **Planned** | [#216](https://github.com/CuriousTimo/Maker-Connect/issues/216) | Another print width than the 450's. |
| DYMO LabelWriter Twin Turbo, LabelWriter 450 Twin Turbo | Agent, USB (labels) | **Planned** | [#217](https://github.com/CuriousTimo/Maker-Connect/issues/217) | Two rolls. |
| Brother QL-580N | Agent, network (labels) | **Verified on hardware** | 2026-12-04, [37fc231](https://github.com/CuriousTimo/Maker-Connect/commit/37fc231): a label printed from the hub |  |
| Brother QL-1060N | Agent, network (labels) | **Verified on hardware** | 2026-12-04, [b145ccb](https://github.com/CuriousTimo/Maker-Connect/commit/b145ccb): a die-cut label printed from the hub |  |
| Star TSP143IIILAN (receipt printer, labels) | Agent, network | **Verified on hardware** | 2026-12-06, [7c09fc3](https://github.com/CuriousTimo/Maker-Connect/commit/7c09fc3): a label printed from the hub, its state during the job as CUPS reports it |  |

## Lasers

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| Ortur Laser Master 2 Pro S2 | Agent, USB serial (GRBL, LaserFoundry) | **Verified on hardware** | 2026-11-23, [132e4f8](https://github.com/CuriousTimo/Maker-Connect/commit/132e4f8): homing, jogging, setting the origin and framing, with the laser off | Nothing engraved yet; a job is only ever started by someone at the laser. |
| Other GRBL 1.1 lasers | Agent, USB serial (GRBL, LaserFoundry) | **Same driver, not tested** | Driven like the Ortur Laser Master 2 Pro S2: gnea/grbl wiki 86e8ecd; LaserFoundry v0.6.0 (8f07f98) | What was measured on the Ortur (grblHAL) is in [#165](https://github.com/CuriousTimo/Maker-Connect/issues/165). |

## Cameras

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| LSC Smart Connect indoor camera (Action), firmware 4.0.6 | Straight to the hub, RTSP and ONVIF | **Verified on hardware** | 2026-11-17, [39e6e05](https://github.com/CuriousTimo/Maker-Connect/commit/39e6e05): live view in the browser | Only after rooting it with the SD-card method; out of the box it has no RTSP. |
| Logitech C270 (USB webcam) | Agent, USB | **Verified on hardware** | 2026-12-06, [d1c5c74](https://github.com/CuriousTimo/Maker-Connect/commit/d1c5c74): stills and live view in Space → Cameras; unplugged and plugged back in, it came back by itself |  |

## Scales

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| DYMO M5 | Agent, USB (usbscale) | **Verified on hardware** | 2026-12-02, [ae251d5](https://github.com/CuriousTimo/Maker-Connect/commit/ae251d5): its weight live on the hub |  |
| DYMO M1, M2, M10 | Agent, USB (usbscale) | **Same driver, not tested** | Driven like the DYMO M5: the USB HID scale standard, crates/engine/src/ports/usbscale/hid.rs:9 | Buying an M1 or M2? Get one with USB: not every M1 or M2 has it. |
| DYMO M25, S180 | Agent, USB (usbscale) | **Same driver, not tested** | Driven like the DYMO M5: usbscale 9ed1cb5, scales.h:39-42 | No profile in the hub yet. |

## Cutting plotters

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| Silhouette Portrait 4, Cameo 4 and the other models inkscape-silhouette drives | Agent, USB (mc-silhouette, inkscape-silhouette d3c97e4) | **Audit done, waiting for hardware** | [silhouette.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/silhouette.md) | Not tried on a real cutter yet ([#297](https://github.com/CuriousTimo/Maker-Connect/issues/297)). |

## Input devices

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| Elgato Stream Deck Original V2 (firmware 1.03.000) | Agent, USB (deckhand) | **Verified on hardware** | 2026-11-23, [f399e17](https://github.com/CuriousTimo/Maker-Connect/commit/f399e17): the agent's devices shown on the keys, read-only, on macOS | No key acts on a machine yet, and the deck does not talk to the hub ([#190](https://github.com/CuriousTimo/Maker-Connect/issues/190)). Windows, Linux and other models not tried. |

## Door controllers

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| Kincony KC868-A6 (our firmware) | Straight to the hub, Prusa Connect protocol | **Verified on hardware** | 2026-11-28, [27ff0f8](https://github.com/CuriousTimo/Maker-Connect/commit/27ff0f8): each of four cabinet locks opened from the hub on the bench, on our ESP32 firmware 0.1.4 (#124) | Firmware and hub side: [#122](https://github.com/CuriousTimo/Maker-Connect/issues/122), [#123](https://github.com/CuriousTimo/Maker-Connect/issues/123). RFID badges at the door are not built yet. |

## Bench power supplies

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| Riden RD6006W (firmware 1.36) | Agent, USB serial (Modbus RTU, riden-dongle) | **Verified on hardware** | 2026-11-29, [fe50254](https://github.com/CuriousTimo/Maker-Connect/commit/fe50254): the supply's live voltage, current and power on the hub's page, with its firmware (1.36) and preset M0's OVP (30.00 V) and OCP (1.000 A); voltage (5.0, 5.25, 6.0 V), current limit (1.0 to 1.25 A) and the output on and off set from the hub | Over USB only; through its Wi-Fi dongle is not built ([#294](https://github.com/CuriousTimo/Maker-Connect/issues/294)). OVP and OCP are preset M0's: setting them from the hub is built, not tried on the supply yet; M1-M9 are not read. |

## Cell testers

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| MegaCell Charger (firmware MCCReg V1.0.2) | Agent, over the LAN (its HTTP API, megacnc) | **Verified on hardware** | 2026-11-29, [366a8d7](https://github.com/CuriousTimo/Maker-Connect/commit/366a8d7): its 16 slots read every 5 seconds and shown live on the hub's page: state, voltage, current, capacity, ESR and runtime | Read only: charging, discharging and tests are not started from the hub yet ([#295](https://github.com/CuriousTimo/Maker-Connect/issues/295)). Only firmware MCCReg V1.0.2 seen. |
