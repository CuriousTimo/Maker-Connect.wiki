What else to connect, and what to build next. Gathered 2026-11-04; none started unless marked. The guides say what works today.

## Devices

A maker's space is more than the machines that make things: power, air, safety and the people using it.

**Power, and devices behind it**
- **Smart plugs and power meters**: Shelly (Gen2+ RPC over HTTP, WebSocket and MQTT), Tasmota
  (MQTT, HTTP). Switch and measure anything with a plug; the base for most of what follows.
- **Devices behind a plug**: one or more devices hang behind a plug's channel (a printer, a
  power strip with a dryer and a lamp). The plug's state explains theirs ("off at the plug",
  not "disconnected"), a device can be switched on from its own page, and the plug's energy
  counts for them. See [Devices in a Tree](Design:-Devices-in-a-Tree).
- **Rules between devices**: the fume extractor on while the laser runs and two minutes after;
  the dryer on before a planned print; a printer off once it is done and cooled down; the
  laser's power off when its flame sensor fires.
- **Filament dryers** and **fume extractors**: mostly through a plug; dryers with their own
  Wi-Fi (temperature, humidity, time left) where they have an open protocol.

**The electronics bench**
- **Riden RD6006W** (and the RD60xx family): bench power supply, Modbus RTU over USB serial
  through the agent; its Wi-Fi module connects out to a server, so the cloud can be that
  server, as with the Prusa MINI. Volts, amps, watts live, output on and off, limits.
- **Instruments over SCPI** (LAN, USBTMC): oscilloscopes, multimeters, electronic loads
  (Rigol, Siglent, OWON).
- **Soldering irons** with telemetry: Pinecil (Bluetooth LE).

**More machines**
- **Klipper printers**: built, through Moonraker's SimplyPrint component (see [Klipper](Klipper)); not yet tried on a real printer.
- **Bambu Lab** printers (MQTT in LAN mode), **resin printers** (Elegoo's SDCP on the network),
  wash and cure stations.
- **CNC** on GRBL, grblHAL, FluidNC: close to free with `maker-connect-grbl`; the jog pad and the origin are there already ([Lasers](Lasers)), a Z for the spindle to add.
- **Cutting plotters** (Graphtec/Silhouette GPGL, Roland HPGL), later embroidery machines.
- **Label printers**: the DYMO LabelManager PnP is done; Brother QL and PT next (TCP 9100), then the other DYMO families.

**Air, safety, the room**
- Air quality (PM2.5, VOC) at the laser and the resin printer; temperature in enclosures.
- A flame sensor in the laser, cutting power through a plug; the chiller's alarm (CW-5200),
  air assist pressure; smoke detectors.
- **Cameras** per machine (webcam, RTSP): live view, timelapses, later failure detection.

**For a makerspace**
- **Status displays**: a kiosk page (a Pi with a screen, an old tablet) with what runs where
  and how long it still takes; small ESP32 displays reading the live events.
- **Access**: an RFID or NFC badge per member; who has had the laser induction; a machine
  switched on (relay or plug) only after a badge.
- **Use and costs**: minutes, kWh and grams per member or per job.
- **Materials**: built, compatible with Spoolman (see [Materials](Materials)): QR labels, a barcode scanner and the camera, NFC tags, SpoolmanDB, jobs counting off; locations with dry boxes and their slots, a board with the machines on top, what fits where; duplicating a spool or a filament.
- **Still from Spoolman**: labels on paper (A4 sheets with presets, many spools at once; with the label designer), automatic daily backups, other languages, Prometheus metrics.
- **Scales and tags**: scales that speak to a Spoolman work here: [SpoolmanScale](https://github.com/Niko11111/SpoolmanScale) (ESP32, NFC, touch display). Others to look at: [Filament-Scale-Database](https://github.com/TheoCominotto/Filament-Scale-Database) (ESP32 and RFID), [spoolscale](https://github.com/arslansadiq87/spoolscale) (ESP32-C3 and HX711). Next: a scale of our own reading a spool's QR code or barcode as well as NFC; FilaMan and BamBuddy as peers.

**Outward**
- **Home Assistant**, through MQTT discovery: every device as entities.
- **Notifications**: ntfy, Telegram, Discord ("print done", "laser stopped with an alarm").
- **Labels as output**: a label with a QR code to the job when a print is done; labels for
  spools and bins.

**Stock**
- **Consumables**: filament and tapes as spools with QR labels, loaded into machines, counted off by jobs (built: [Materials](Materials)); sheets and resin next: see [Consumables and Stock](Design:-Consumables-and-Stock).

## Ideas from OctoFarm

[OctoFarm](https://github.com/OctoFarm/OctoFarm) (AGPL-3.0, Node.js and MongoDB, one OctoPrint per printer) has been left since 2023, but some of its ideas fit here. Read on 2026-11-04; ideas only, not its code.

**Next, with the jobs counting stock down (Materials, phase 2)**: Materials becomes compatible with [Spoolman](https://github.com/Donkie/Spoolman) (MIT), its API and its data, so Moonraker, OctoPrint's plugin and Mainsail/Fluidd can use Maker Connect as their Spoolman, and moving from or to Spoolman is easy.
1. **Job history with costs**: per job the machine, file, start, end, time, how it ended (done, cancelled, failed) with a reason and a note ("bed adhesion again"), the spool and what it used (m and g), the **material cost** and the **machine cost** (watts × hours × the price of power, plus wear: purchase price over lifetime, and upkeep). Totals on top: longest job, the file printed most, use and cost per machine.
2. **The loaded spool on the machine's card**: "S-0007 · Galaxy Black · 412 g left". *Built.*
3. **A temperature offset per spool** (nozzle and bed), added to what the job asks: a roll that wants 5 °C more than its profile.
4. **Buttons of your own**: a name, a colour, a few lines of G-code, and the machines they are for ("Change filament", "Wipe the nozzle", "Air assist on").

**For a makerspace**
5. **What runs now**, in one strip: every running job sorted by time left, with when it ends; in the top bar or on a kiosk page.
6. **Use**: hours busy, idle, offline and failed per machine; a heatmap by weekday and hour.
7. **Alerts on events**: a trigger (done, failed, offline, attention), the machines it is for, and what to do (ntfy, Telegram, Home Assistant, a webhook).
8. **The room**: temperature, humidity, pressure and air quality (a BME680) kept over time.

**Smaller**
9. All cameras side by side.
10. A connection log per machine: when it went away and why (with the agent's log in the cloud).
11. Metrics out, to Prometheus or InfluxDB.

Also from OctoFarm, built: **cool enough to take** (a finished print shown cooling, then waiting to be taken) and **a machine out of use** with why; **speed and flow** set from Control.

Not taken: its dashboard (busy, many empty charts), and what is about managing OctoPrint itself (plugins, updates, finding instances).

## The website

**Files** (ideas from Prusa Connect's file list)
- Built: filters by type and machine, a list view with fixed columns, the storage as a bar, many removed at once.
- Still to do: filters on material and layer height; labels made in the editor cleaning themselves up after a while, unless kept.

**Everywhere**
- Login, users and rights: see [Multi-Tenant Cloud](Design:-Multi-Tenant-Cloud).
- Queues for a fleet (projects, parts, a dispatcher, Set Ready, part labels and rejects): see [Print Farm](Design:-Print-Farm).
- A G-code viewer. Binary G-code (`.bgcode`) is read since 2026-11-06.
