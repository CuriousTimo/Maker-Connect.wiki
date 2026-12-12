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
| Prusa MK2.5, MK2.5S, MK3, MK3S | Prusa's own PrusaLink, with the hub as its Connect | **Verified on hardware** | 2026-12-06, [7219922](https://github.com/CuriousTimo/Maker-Connect/commit/7219922): tried on an MK3 |  |
| AtomX MK3 (Marlin 2.1.2.10) | Agent, USB serial | **Verified on hardware** | 2026-12-06, [9c7a90e](https://github.com/CuriousTimo/Maker-Connect/commit/9c7a90e): prints run from the hub to the end, also from its own SD card (#239) |  |
| Prusa MK3, MK3S, MK2.5S | Agent, USB serial (a port of PrusaLink) | **Audit done, waiting for hardware** | [prusalink-port.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/prusalink-port.md) | On the agent as experimental ([#79](https://github.com/CuriousTimo/Maker-Connect/issues/79)). |
| Klipper printers | Moonraker | **Planned** | [#105](https://github.com/CuriousTimo/Maker-Connect/issues/105) | Tested against a simulated printer only. |

## Label printers

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| DYMO LabelManager PnP | Agent, USB (tape) | **Verified on hardware** | 2026-11-21, [982b2fb](https://github.com/CuriousTimo/Maker-Connect/commit/982b2fb): tape printed from the hub |  |
| DYMO LabelMANAGER PC, LabelMANAGER PC II, LabelPoint 350, LabelManager 280 | Agent, USB (tape) | **Same driver, not tested** | Driven like the DYMO LabelManager PnP: labelle 5e8f1e5, src/labelle/lib/constants.py:37-49 |  |
| DYMO LabelManager 420P, LabelManager Wireless PnP, MobileLabeler | Agent, USB (tape) | **Same driver, not tested** | Driven like the DYMO LabelManager PnP: labelle 5e8f1e5, src/labelle/lib/constants.py:37-49 | labelle itself calls these unconfirmed. |
| DYMO LabelWriter 450 | Agent, USB (labels) | **Verified on hardware** | 2026-11-21, [982b2fb](https://github.com/CuriousTimo/Maker-Connect/commit/982b2fb): labels printed from the hub, two side by side on an S0722530 roll |  |
| DYMO LabelWriter 450 Turbo, LabelWriter 450 DUO (labels) | Agent, USB (labels) | **Audit done, waiting for hardware** | [dymo-labelwriter-own-ppds.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/dymo-labelwriter-own-ppds.md) |  |
| DYMO LabelWriter 400 | Agent, USB (labels) | **Audit done, waiting for hardware** | [dymo-labelwriter-400.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/dymo-labelwriter-400.md) | Not tried on a printer yet. |
| DYMO LabelWriter 400 Turbo, LabelWriter DUO (labels) | Agent, USB (labels) | **Audit done, waiting for hardware** | [dymo-labelwriter-own-ppds.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/dymo-labelwriter-own-ppds.md) |  |
| DYMO LabelWriter 320 | Agent, USB (labels) | **Verified on hardware** | 2026-12-07, [072f84a](https://github.com/CuriousTimo/Maker-Connect/commit/072f84a): added on the agent by its serial, a label printed from the hub (#220) |  |
| DYMO LabelWriter 330, LabelWriter 330 Turbo | Agent, USB (labels) | **Audit done, waiting for hardware** | [dymo-labelwriter-330.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/dymo-labelwriter-330.md) |  |
| DYMO LabelWriter 4XL, LabelWriter 300, 310, 315, LabelWriter SE450 | Agent, USB (labels) | **Audit done, waiting for hardware** | [dymo-labelwriter-widths.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/dymo-labelwriter-widths.md) |  |
| DYMO LabelWriter Twin Turbo, LabelWriter 450 Twin Turbo | Agent, USB (labels) | **Audit done, waiting for hardware** | [dymo-labelwriter-twin-turbo.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/dymo-labelwriter-twin-turbo.md) | Two rolls. |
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

## Oscilloscope multimeters

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| ZOYI ZT703S (OpenOSC v0.23.20) | Agent, USB serial (SCPI, OpenOSC) | **Audit done, waiting for hardware** | [openosc.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/openosc.md) | Needs OpenOSC on the meter (not ZOYI's own firmware) and Settings → Files & USB → USB Remote on. DMM, generator, scope (overview strip, pan, rolling), protocol decoders, FFT/Bode, screenshot, CSV and the calibration guide, as zoyi_gui ([#331](https://github.com/CuriousTimo/Maker-Connect/issues/331)). |
| ZOYI ZT706S (OpenOSC v0.23.20) | Agent, USB serial (SCPI, OpenOSC) | **Audit done, waiting for hardware** | [openosc.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/openosc.md) | Needs OpenOSC on the meter (not ZOYI's own firmware) and Settings → Files & USB → USB Remote on. DMM, generator, scope (overview strip, pan, rolling), protocol decoders, FFT/Bode, screenshot, CSV and the calibration guide, as zoyi_gui ([#331](https://github.com/CuriousTimo/Maker-Connect/issues/331)). |
| ZOYI ZT702S (OpenOSC-ZT702S v0.23.20-702s) | Agent, USB serial (SCPI, OpenOSC) | **Audit done, waiting for hardware** | [openosc.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/openosc.md) | Needs OpenOSC-ZT702S on the meter and Settings → Files & USB → USB Remote on. As the ZT703S with one input: CH2, X-Y, Bode and the other generator shapes are greyed out ([#331](https://github.com/CuriousTimo/Maker-Connect/issues/331)). |

## E-paper tags

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| Hanshow Stellar-MN@ E31HA 2.13" black/white (OpenEPaperLink firmware) | Agent, with an ESP32-C6 running OpenEPaperLink | **Verified on hardware** | 2026-12-09, [8da8cb5](https://github.com/CuriousTimo/Maker-Connect/commit/8da8cb5): each tag shows a printer's state, sent when it changes (#316) |  |
| 1.54" black/white/red tag, 200×200 (OpenEPaperLink type TLSR BWR 1.54") | Agent, with an ESP32-C6 running OpenEPaperLink | **Verified on hardware** | 2026-12-10, [5475481](https://github.com/CuriousTimo/Maker-Connect/commit/5475481): a square picture with a red band while a job runs (#316) |  |

## Cell testers

| Model | How it connects | Status | Proof | Note |
|---|---|---|---|---|
| MegaCell Charger (firmware MCCReg V1.0.2) | Agent, over the LAN (its HTTP API, megacnc) | **Verified on hardware** | 2026-12-06, [6c54060](https://github.com/CuriousTimo/Maker-Connect/commit/6c54060): its 16 slots live on the hub; a capacity test started from the hub, with its report (#295) | Only firmware MCCReg V1.0.2 seen. |
