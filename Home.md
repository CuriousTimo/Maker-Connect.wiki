Welcome to the Maker Connect wiki! The website: **[maker-connect.xyz](https://maker-connect.xyz)** (public beta: what works, what does not yet, the roadmap; download v0.5.0-beta.1 from the [releases](https://github.com/CuriousTimo/Maker-Connect/releases)), and its page **[for makerspaces](https://maker-connect.xyz/makerspaces/)** (permissions, several locations, filament with QR and NFC, lockers, doors and badges).

**Your whole workbench, not just your printers.** Print farm apps manage printers; Maker Connect brings together the machines a maker actually uses. Working now: 3D printers, DYMO label printers, cameras, a bench power supply ([Bench Power Supplies](Power-Supplies)) and a battery cell tester ([Cell Testers](Cell-Testers)). Almost there: GRBL lasers ([Lasers](Lasers)). On the list: CNC routers and cutting plotters, and the rest of a workshop ([Roadmap](Roadmap)). A small **agent** next to each machine (or the machine's own firmware) connects out to a **hub** you host yourself; the website shows every machine live, sends it files and follows its jobs. No port has to be opened where the machines stand. Network cameras (RTSP, ONVIF) connect straight to the hub and show live.

**Keep the software you know.** Maker Connect speaks the language your programs already use, so they reach the machines on your hub without a plugin. First up: PrusaSlicer uploads to your printers as if the hub were OctoPrint ([PrusaSlicer](PrusaSlicer)).

Everything is **native Rust**: the hub, the agent, every device driver (ported from the software each machine already works with, not wrapped around it) and the firmware of our door controller on its ESP32.

```mermaid
flowchart LR
    subgraph Space["A makerspace"]
        P1["Prusa MINI<br/>(built-in Connect)"]
        subgraph Pi["Raspberry Pi"]
            A["agent"] --- D["DYMO<br/>LabelManager PnP"]
            A --- W["DYMO<br/>LabelWriter 450"]
            A --- M["Marlin printer<br/>on USB"]
        end
        K["Network camera<br/>(RTSP, ONVIF)"]
    end
    P1 -->|"Prusa Connect"| C["Maker Connect hub<br/>website · API · files"]
    A -->|"Prusa Connect protocol"| C
    C -->|"RTSP"| K
    U["Browser"] <-->|"live pages"| C
```

![The Now page of one hub: 3D printers, a laser, label printers, a Riden bench power supply and a MegaCell cell tester, each in its own group](images/hub-workbench.png)

Every device follows one reference, proved by audits (see [docs/audits](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/README.md)). The [README](https://github.com/CuriousTimo/Maker-Connect#readme) says what works today, with screenshots. This wiki holds the guides and the designs.

## Guides

- [Getting Started](Getting-Started): the hub, adding a machine (built-in Connect, the agent, a camera), a machine's page
- [Updates](Updates): the hub updates itself, signed, with a way back
- [The Agent](The-Agent): its page, the devices it drives, a Raspberry Pi, building it
- [PrusaSlicer](PrusaSlicer): send from PrusaSlicer to a printer on the hub as to OctoPrint, no plugin: Upload, or Upload and print; a name already on the printer's USB stick
- [Lasers](Lasers): GRBL lasers, the jog pad, the origin, loading a job, framing it and starting it at the laser; laser design in the browser (Prepare)
- [Label Printers](Label-Printers): the DYMO LabelManager PnP (tape) and LabelWriters 450 and 320 (labels), the label editor, QR codes and barcodes, tapes and rolls, the battery
- [Bench Power Supplies](Power-Supplies): the Riden RD6006W over USB: live volts, amps and watts with a graph, set voltage, current limit, OVP and OCP, output on and off
- [Cell Testers](Cell-Testers): the MegaCell Charger on the network: all 16 slots live, capacity tests from the hub
- [Oscilloscope Multimeters](Oscilloscope-Multimeters): ZOYI ZT702S, ZT703S and ZT706S on OpenOSC over USB: multimeter, scope, generator, decoders; built, not tried on a meter yet
- [Materials](Materials): filament, resin and label rolls from the OpenPrintTag database, spools with labels, locations and dry boxes with slots, what is on each printer; Spoolman temporarily out (#126)
- [Machine Profiles](Machine-Profiles): what a profile says about a model, and adding one
- [Supported Machines](Supported-Machines): the 331 machines with a profile, by brand, with their firmware

## Design documents

- [Hub Core](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Hub-Core): **accepted 2026-11-18; steps 1, 2 and the agent link built**. Every machine a device that says what it can do; commands as records; one event stream; permissions as actions within a Space; Postgres with TimescaleDB; API first, with Prusa Connect's REST paths for 3D printers
- [Devices in a Tree](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Devices-in-a-Tree): devices behind a plug's channel, and reached through an agent or a broker. **In the store, not yet on screen**
- [Multi-Tenant Hub](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Multi-Tenant-Hub): **design draft**. Thousands of devices and users, makerspaces that never see each other's data, permissions per device, several hub servers sharing the load over a pub/sub backbone
- [Consumables and Stock](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Consumables-and-Stock): **phase 1 built** (the [Materials](Materials) page). Filament, tapes and sheets as items with a QR label, loaded into machines, used up by jobs, counted per location, reordered in time; barcode scanners and a scale
- [Roadmap](Roadmap): what else to connect

Protocol notes stay beside the code: [printer protocols](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/archive/printer-protocols.md), [the printer side of Prusa Connect](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/archive/prusa-connect-protocol.md), [tools and drivers](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/api/integrations.md) (LaserFoundry for lasers, thermal-label for label printers).

## Current focus

Built and tried on real hardware:

1. **One protocol for every device**: the printer side of Prusa Connect, the agent a port of Prusa's Connect SDK.
2. **The Prusa MINI** on its own firmware (Buddy 8.0.2), no agent; a Prusa MK3.5 (Buddy 8.0.3) connects the same way. Both print through the hub.
3. **The agent** with four devices side by side: the DYMO LabelManager PnP, the LabelWriter 450, a Marlin printer (an AtomX MK3: printing, the terminal, its M115 name, **Probe bed** with the mesh as Bed Level Visualizer reads it) and a GRBL laser (reporting only so far). On Linux; on Windows a Marlin printer connected and answered (files tested in CI, not yet with a printer: [#185](https://github.com/CuriousTimo/Maker-Connect/issues/185)), and it runs on macOS.
4. **The hub** on PostgreSQL, the pages after Prusa Connect, [materials](Materials) built on OpenPrintTag, network cameras with ONVIF.

5. **A DYMO M5 scale** on the agent: its weight live on the hub ([#131](https://github.com/CuriousTimo/Maker-Connect/issues/131)).

Also built: **a Prusa printer running PrusaLink** (MK2.5, MK2.5S, MK3, MK3S) with the hub as its Connect: its files in PrusaLink's own storage, Home, the bed mesh; see [Getting Started](Getting-Started).

Also done: agents update from the hub or their own page, and one agent drives several devices of a kind where its driver can tell them apart. Next, in order: the [roadmap](https://github.com/CuriousTimo/Maker-Connect/issues/144): lasers and the MK3 on the agent.
