What else to connect, and what to build next. The guides say what works today; this page says what might come, and how sure that is.

Every idea sits under one of four headings:

| Heading | Means |
|---|---|
| **Definitely** | Decided. Next in line, or already under way. |
| **Likely** | Wanted and it fits. Not planned yet. |
| **Maybe** | A good idea. Depends on demand, on hardware to test with, or on something else first. |
| **Possible** | Worth remembering. No plans. |

Where an idea comes from another project, it says so: ideas only, built our own way, never their code. Sources read so far: [OctoFarm](https://github.com/OctoFarm/OctoFarm) (2026-11-04), Fabman, MakerOps and Coworks (2026-11-06). What is already built is listed at the end.

## Definitely

**Hub Core** (user, 2026-11-18)
- The hub's core rebuilt in seven steps: see [Hub Core](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Hub-Core). It comes first; the items below build on it.

**Materials, phase 2: jobs counting stock down**
- **Job history with costs** (from OctoFarm): per job the machine, file, start, end, time, how it ended (done, cancelled, failed) with a reason and a note ("bed adhesion again"), the spool and what it used (m and g), the **material cost** and the **machine cost** (watts × hours × the price of power, plus wear: purchase price over lifetime, and upkeep). Totals on top: longest job, the file printed most, use and cost per machine.
- **Use and costs**: minutes, kWh and grams per member or per job.

**Permissions, the next steps** (user, 2026-11-06)
- **Needs training**: a third choice per machine, besides open and needs permission.
- **Ask the staff**: whoever may not use a machine asks on its page; the staff give or decline under Members.
- **PPE before use**: a switch per space (Space → General), off at home and on for a makerspace. Each machine has a list (a laser: laser safety glasses; a CNC: safety glasses and hearing protection). Before using a machine, someone ticks each item off, and that holds for 12 hours. Starting, resuming, framing and commands wait for it; stopping, pausing and switching off never do.

**Access**
- Getting in, through doors with locks and an RFID or NFC badge per member, on our own door controller: see [Door Access](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Door-Access) and [Door Controller](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Door-Controller). The lockers are built (below); badges and building doors are next. A machine switched on (relay or plug) only after a badge.

**OpenPrintTag** (user, 2026-11-25: "ik wil OpenPrintTag 100% gebruiken"; 2026-12-02: OpenPrintTag in place of Spoolman; [#275](https://github.com/CuriousTimo/Maker-Connect/issues/275))
- Materials is built on [OpenPrintTag](https://openprinttag.org), all of it: every field, writing back to the tag, a Prusa printer's own reader, and its open material database (Devil Design among its 140 brands). The catalogue, spools, locations and printer tools are built (see Already built). Spoolman is temporarily out of the hub; whether it comes back on top of OpenPrintTag: [#126](https://github.com/CuriousTimo/Maker-Connect/issues/126).

**Machines**
- **More of the Prusa range**: XL tool heads, the Core One's chamber, MMU3, cancel object.
- **Print farm, the rest**: what is still design in [Print Farm](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Print-Farm), and trying what is built on real printers.

## Likely

**Bookings** (user, 2026-11-06)
- Members book a machine for a time slot. Permissions decide who may book what.
- This touches the queues: a booked machine gets no plates from the dispatcher during the booking, and the schedule ([Print Farm](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Print-Farm), 19) shows bookings and jobs together, so a long print does not run into someone's slot.
- With bookings come:
  - **A machine out of use tells its bookings** (from a Fabman forum request): taking a machine out of use offers to notify everyone with a booking in a chosen window (today, the next two days, the week).
  - **A gap between bookings**, for cooling down or cleaning, and **a minimum notice** before a booking (from Coworks).

**Permissions and safety**
- **A reminder before a permission ends**, so someone renews it in time (from MakerOps).
- **A session timer** per machine (from MakerOps): a default and a maximum length, warnings before the end, then switch off or keep warning (per machine); the member can extend up to the maximum.

**Power, and devices behind it**
- **Smart plugs and power meters**: Shelly (Gen2+ RPC over HTTP, WebSocket and MQTT), Tasmota (MQTT, HTTP). Switch and measure anything with a plug; the base for most of what follows.
- **Devices behind a plug**: one or more devices hang behind a plug's channel (a printer, a power strip with a dryer and a lamp). The plug's state explains theirs ("off at the plug", not "disconnected"), a device can be switched on from its own page, and the plug's energy counts for them. See [Devices in a Tree](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Devices-in-a-Tree).
- **Rules between devices**: the fume extractor on while the laser runs and two minutes after; the dryer on before a planned print; a printer off once it is done and cooled down; the laser's power off when its flame sensor fires.

**Machines**
- **Prusa firmware 6.4 and later** (user, 2026-11-08: later, not now): these printers only talk to Connect over a WebSocket (`/p/ws`), and get their files inline over it (`START_INLINE_DOWNLOAD`); Prusa stops supporting older firmware. The hub keeps the HTTP polling for 6.3 and older beside it. Everything needed is in `docs/prusa-connect-protocol.md`.
- **Klipper printers**: built, through Moonraker's SimplyPrint component (see [Klipper](Klipper)); to try on a real printer.
- **CNC** on GRBL, grblHAL, FluidNC: close to free with `maker-connect-grbl`; the jog pad and the origin are there already ([Lasers](Lasers)), a Z for the spindle to add.
- **Label printers**: Brother QL and PT next (TCP 9100), then the other DYMO families.
- **A label for every finished print** (for print farms): when a print ends, a label printer chosen for those machines (a bigger one, such as a DYMO LabelWriter 450) prints a label for the part: when it started and ended, the job or order, the file name, the printer, the filament type, and a QR code that opens everything about the print, its job and its order. The label's layout comes from the label designer. Needs the LabelWriter family first (above).

**Stock**
- **Sheets and resin** as consumables: see [Consumables and Stock](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Consumables-and-Stock).
- **A reorder point** per material, with a notice when stock runs low (from MakerOps).
- **Labels on paper** (A4 sheets with presets, many spools at once; with the label designer), automatic daily backups, other languages.

**Upkeep**
- Upkeep on printing hours is built. Next (from MakerOps): upkeep on a date as well as on hours, a fault report from the machine's page that stays open until someone fixes it, and a **round** that ticks off every machine of one model in one go ("checked the belts on all MK4s").

**Outward**
- **Notifications**: ntfy, Telegram, Discord ("print done", "laser stopped with an alarm").
- **Alerts on events** (from OctoFarm): a trigger (done, failed, offline, attention), the machines it is for, and what to do (ntfy, Telegram, Home Assistant, a webhook).
- **Home Assistant**, through MQTT discovery: every device as entities.

**For a makerspace** (an overview with how far each part is: [maker-connect.xyz/makerspaces](https://maker-connect.xyz/makerspaces/))
- **Chat** (user, 2026-11-06): between members, with fixed topics instead of free channels, so messages stay findable and quiet:
  - **My jobs**: a personal job status, for example "your print is done" or "the plate waits for you to confirm it".
  - **Waiting for a machine**: "tell me when the laser is free". The message comes when the machine you wanted becomes available, and goes only to whoever asked.
  - **A machine**: questions and remarks about one machine ("the MK4's nozzle is clogged"), next to its page.
  - **The space**: general messages from the admins.

  Also through the notifications above, for whoever wants them outside the website.
- **Requests between locations** (user, 2026-11-06): an organisation with several spaces (locations) can send a print, an order or a job to another location.
  - The request comes in at that location's managers: what, how many, which material, by when, and from whom.
  - A manager there approves it and assigns it to a machine. Or refuses it, with a reason.
  - Nothing starts unattended: a request never goes straight to a machine at a place where nobody expects it.
  - The requester follows the status (asked, approved, printing, ready to collect or to send) and gets the result.
  - This builds on organisations and spaces ([Multi-Tenant Hub](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Multi-Tenant-Hub)) and on projects ([Print Farm](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Print-Farm)).
- **What runs now**, in one strip (from OctoFarm): every running job sorted by time left, with when it ends; in the top bar or on a kiosk page.
- **Status displays**: a kiosk page (a Pi with a screen, an old tablet) with what runs where and how long it still takes.

**The website**
- Login, users and rights: see [Multi-Tenant Hub](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Multi-Tenant-Hub).
- **Files**: filters on material and layer height.
- **Label templates**: a label kept as a template, to print again. Until then, a printed label is not kept.

## Maybe

**Machines**
- **Bambu Lab** printers (MQTT in LAN mode), as a bridge: see [Print Farm](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Print-Farm), 22.
- **Resin printers** (Elegoo's SDCP on the network), wash and cure stations.
- **Cutting plotters** (Graphtec/Silhouette GPGL, Roland HPGL). Silhouette is under way (see Already built).
- **Filament dryers** and **fume extractors**: mostly through a plug; dryers with their own Wi-Fi (temperature, humidity, time left) where they have an open protocol.

**The electronics bench**
- **Riden RD6006W**: built over USB through the agent, see [Bench Power Supplies](Power-Supplies). Next: its Wi-Fi dongle with the Modbus firmware (Modbus TCP), and the rest of the RD60xx family ([#294](https://github.com/CuriousTimo/Maker-Connect/issues/294)).
- **Battery cell testers**: the MegaCell Charger is built, with capacity tests from the hub, see [Cell Testers](Cell-Testers). Next: cells as their own record, with labels.
- **ZOYI oscilloscope multimeters on OpenOSC**: built, not tried on a meter yet, see [Oscilloscope Multimeters](Oscilloscope-Multimeters) ([#331](https://github.com/CuriousTimo/Maker-Connect/issues/331)).
- **Instruments over SCPI** (LAN, USBTMC): oscilloscopes, multimeters, electronic loads (Rigol, Siglent, OWON).

**For a makerspace**
- **A snack vending machine** (user, 2026-11-06), such as a Eurosnacky, connected over RS232 or similar through the agent: a member pays with their badge, and the purchase lands on their account, next to their machine use. First find out what the machine speaks; vending machines often use MDB for payment and DEX for sales counts. Needs a balance per member first.
- **Lending tools** (from MakerOps): a QR or NFC tag on the tool plus the member's badge; per tool a rule (not lent out, staff only, or self-serve), a maximum loan time, a checklist of accessories, a photo of its state; reminders the day before it is due and when it is late; a limit per member.
- **A locked cupboard for portable tools** (from Happylab on the Fabman forum): a lock plus a sensor that knows the tool is back in its dock. The session runs from opening until the tool is back and the door is shut, so it is always returned and charged. The cupboard is a machine with permissions, not a door.
- **Use per machine** (from OctoFarm): hours busy, idle, offline and failed; a heatmap by weekday and hour.

**Air, safety, the room**
- Air quality (PM2.5, VOC) at the laser and the resin printer; temperature in enclosures.
- A flame sensor in the laser, cutting power through a plug; the chiller's alarm (CW-5200), air assist pressure; smoke detectors.
- **The room** (from OctoFarm): temperature, humidity, pressure and air quality (a BME680) kept over time.
- **Cameras** per machine (webcam, RTSP): live view, timelapses.

**Starting without the hub** (from MakerOps): if the hub cannot be reached, a member can still start a machine with a short-lived token handed out while it could.

**Machines, smaller**
- **A temperature offset per spool** (nozzle and bed), added to what the job asks: a roll that wants 5 °C more than its profile (from OctoFarm).
- **Buttons of your own**: a name, a colour, a few lines of G-code, and the machines they are for ("Change filament", "Wipe the nozzle", "Air assist on") (from OctoFarm).
- **Labels for bins**.

**Scales**
- Scales that speak to a Spoolman ([SpoolmanScale](https://github.com/Niko11111/SpoolmanScale): ESP32, NFC, touch display) wait for Spoolman's return ([#126](https://github.com/CuriousTimo/Maker-Connect/issues/126)). Others to look at: [Filament-Scale-Database](https://github.com/TheoCominotto/Filament-Scale-Database) (ESP32 and RFID), [spoolscale](https://github.com/arslansadiq87/spoolscale) (ESP32-C3 and HX711). Next: a scale of our own reading a spool's QR code or barcode as well as NFC; FilaMan and BamBuddy as peers.

**At the machine**
- **A Stream Deck for quick management and overview** (idea, work in progress; [#190](https://github.com/CuriousTimo/Maker-Connect/issues/190)): keys that show the machines and act on them, the lockers, and a weigh station at the desk that books filament per member with their badge. A demo with made-up data runs on a deck: see [Stream Deck](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Stream-Deck).

**The website**
- A G-code viewer. Binary G-code (`.bgcode`) is read since 2026-11-06; converted for a Marlin on the agent since 2026-12-01 (see Already built).

## Possible

- **Events** (from Coworks): public or members only, guests tied to the member who invited them, a waiting list. Comes after bookings.
- **Soldering irons** with telemetry: Pinecil (Bluetooth LE).
- **Embroidery machines.**
- Small **ESP32 displays** reading the live events.
- **Cameras**: all side by side (from OctoFarm), later failure detection.
- **A connection log** per machine: when it went away and why, with the agent's log in the hub (from OctoFarm).
- **Spoolman compatibility** again, on top of OpenPrintTag ([#126](https://github.com/CuriousTimo/Maker-Connect/issues/126)).
- **Metrics out**, to Prometheus or InfluxDB (from OctoFarm and Spoolman).

## Already built

- **Permissions** (2026-11-06): who may use which machine, per machine or per machine group, as use or operate, until a date. A matrix of people and groups, under Space → Members. For everyone, owners included: managing is not using. Whoever adds a machine may operate it.
- **Materials on OpenPrintTag** (2026-12-05, see [Materials](Materials)): the OpenPrintTag database as catalogue, custom materials and favourites, spools with labels and QR codes, label rolls, locations with dry boxes and their slots, a board with the printers' tools on top.
- **Label printers**: the DYMO LabelManager PnP and the LabelWriter 450.
- **Print farm, partly**: see [Print Farm](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Print-Farm) for the list, upkeep on printing hours among it.
- From OctoFarm: **cool enough to take** (a finished print shown cooling, then waiting to be taken), **a machine out of use** with why, **speed and flow** set from Control.
- **Files**: filters by type and machine, a list view with fixed columns, the storage as a bar, many removed at once.
- **Lockers** (2026-11-27): our own firmware on a KC868-A6 relay board as a door controller, on the Prusa Connect protocol; under Space → Devices a name per lock, who may open it through the same groups as the machines, Open from the hub, and a Door log. Firmware in Rust. Tried on the bench (2026-11-28): the four locks open from the hub. See [Door Controller](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Door-Controller).
- **Stream Deck** (2026-11-23): a module of the agent that shows its devices on the deck's keys, read-only. See [Stream Deck](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Stream-Deck).
- **The hub on Proxmox VE** (2026-11-25): one line in the Proxmox shell makes a container with the hub and its database, with an `update` command, the way the community-scripts work. See [Proxmox](Proxmox).

- **PrusaLink as a way in** (2026-12-02): a Prusa MK2.5, MK2.5S, MK3 or MK3S running PrusaLink with the hub as its Connect. Its files go into PrusaLink's own storage with `START_CONNECT_DOWNLOAD`; Home is PrusaLink's `G28 X Y Z`; the bed is measured with `G28 W` and `G80`, as Prusa's start G-code, and its mesh shown; PrusaLink's own **connect** button opens the hub's Add machine page with its code. The MK3 on the agent, PrusaLink ported to Rust, follows ([#78](https://github.com/CuriousTimo/Maker-Connect/issues/78)): its code is ported and compared with PrusaLink ([audit](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/prusalink-port.md)).
- **A DYMO M5 scale** (2026-12-02, [#131](https://github.com/CuriousTimo/Maker-Connect/issues/131)): on the agent (usbscale ported), its weight live on the hub's Now, Machines and its own page.
- **Silhouette cutters, partly** (2026-12-01, [#297](https://github.com/CuriousTimo/Maker-Connect/issues/297)): `mc-silhouette`, a port of inkscape-silhouette, driven by the agent; cut jobs go to the cutter's storage on the hub; an Inkscape extension *Send to Maker Connect (Silhouette)*. Not tried on a real cutter yet.
- **Binary G-code** (2026-12-01, [#279](https://github.com/CuriousTimo/Maker-Connect/issues/279)): Prusa's libbgcode ported to Rust, byte-identical to the original ([audit](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/libbgcode.md)). Buddy printers take a `.bgcode` as it is; a Marlin printer on the agent gets it converted to plain G-code. Tried on a Prusa MINI and an AtomX MK3.

## Not taken

- From OctoFarm: its dashboard (busy, many empty charts), and what is about managing OctoPrint itself (plugins, updates, finding instances).
- From MakerOps: the "AI" for service logs and stock questions. From Coworks: the CRM with leads. Neither belongs to what Maker Connect is for.
