Welcome to the Maker Connect wiki!

Maker Connect is one place for all of a maker's machines: 3D printers, lasers, label printers, and later CNC machines, cutting plotters and the rest of a workshop. A small **agent** next to each machine (or the machine's own firmware) connects out to a **hub** you host yourself; the website shows every machine live, sends it files and follows its jobs. No port has to be opened where the machines stand. Network cameras (RTSP, ONVIF) connect straight to the hub and show live.

```mermaid
flowchart LR
    subgraph Space["A makerspace"]
        P1["Prusa MINI<br/>(its own firmware)"]
        subgraph PC["Windows laptop"]
            A1["agent"] --- D["DYMO<br/>LabelManager"]
        end
        subgraph Pi["Raspberry Pi"]
            A2["agent"] --- L["GRBL laser"]
            A2 --- M["MK3S on USB"]
        end
    end
    P1 -->|"Prusa Connect"| C["Maker Connect hub<br/>website · API · files"]
    A1 -->|"HTTPS"| C
    A2 -->|"HTTPS"| C
    U["Browser"] <-->|"live pages"| C
```

![The machines of a space, grouped by kind and in the same columns: three printers, one printing a cube, a laser and a DYMO label printer](images/machines.png)

Every device follows one reference, proved by audits (see [docs/audits](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/README.md)). The [README](https://github.com/CuriousTimo/Maker-Connect#readme) says what works today, with screenshots. This wiki holds the guides and the designs.

## Guides

- [Getting Started](Getting-Started): the hub, a virtual machine to try, then a real one through an agent
- [Updates](Updates): the hub and its agents update themselves, signed, with a way back
- [The Agent](The-Agent): its options, its config file, the platforms, building it
- [Lasers](Lasers): GRBL lasers, the jog pad, the origin, loading a job, framing it and starting it at the laser; laser design in the browser (Prepare)
- [Label Printers](Label-Printers): the DYMO LabelManager PnP (tape) and LabelWriter 450 (labels), the label editor, QR codes and barcodes, tapes and rolls, the battery
- [Materials](Materials): filament and tapes, spools and cassettes with codes and labels, locations and dry boxes with slots, a barcode scanner, weighing; compatible with Spoolman
- [Machine Profiles](Machine-Profiles): what a profile says about a model, and adding one
- [Supported Machines](Supported-Machines): the 331 machines with a profile, by brand, with their firmware

## Design documents

- [Hub Core v2](Design:-Hub-Core-v2): **accepted 2026-11-18, step 1 under way**. Every machine a device that says what it can do; commands as records; one event stream; permissions as actions within a Space; Postgres with TimescaleDB; API first, with Prusa Connect's REST paths for 3D printers
- [Devices in a Tree](Design:-Devices-in-a-Tree): devices behind a plug's channel, and reached through an agent or a broker. **In the store, not yet on screen**
- [Multi-Tenant Hub](Design:-Multi-Tenant-Hub): **design draft**. Thousands of devices and users, makerspaces that never see each other's data, permissions per device, several hub servers sharing the load over a pub/sub backbone
- [Consumables and Stock](Design:-Consumables-and-Stock): **phase 1 built** (the [Materials](Materials) page). Filament, tapes and sheets as items with a QR label, loaded into machines, used up by jobs, counted per location, reordered in time; barcode scanners and a scale
- [Roadmap](Roadmap): what else to connect

Protocol notes stay beside the code: [printer protocols](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/archive/printer-protocols.md), [the printer side of Prusa Connect](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/archive/prusa-connect-protocol.md), [tools and drivers](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/integrations.md) (LaserFoundry for lasers, thermal-label for label printers).

## Current focus

1. **Done:** printers (the Prusa MINI on its own firmware, checked against Buddy 6.3.0; Marlin printers through the agent, a port of OctoPrint proved against OctoPrint itself, not yet on a real printer; the Prusa MK3 will come over Buddy's 6.4+ protocol), GRBL lasers through the agent with LaserFoundry (a jog pad, the origin, loading and framing a job; tried on a real Ortur, no burning yet), virtual machines of every profile
2. **Done:** 331 machine profiles of 99 brands, most made from Marlin's examples, 37 from Klipper's printer configurations, chosen with a searchable picker: see [Supported Machines](Supported-Machines)
3. **Done:** files and jobs: G-code read for what the slicer wrote, printed on the machines it fits; the Files page sorted, filtered and cleaned up many at once
4. **Done:** label printers: the DYMO LabelManager PnP over USB HID on macOS and Windows, the DYMO LabelWriter 450, a label editor with QR codes and barcodes
5. **Done:** the app: a sidebar with your machines live, a machine list in even columns, ⌘K, saving without reloading; the agent's config file, versions and downloads
6. **Done:** [materials](Materials), phase 1 of the [stock design](Design:-Consumables-and-Stock): spools and cassettes with codes and QR labels, locations, loading, a scan box for barcode scanners; 271 filaments from PrusaSlicer's profiles, found by typing, weighed with their spool taken off
7. **Now:** [Hub Core v2](Design:-Hub-Core-v2), step by step; new features wait until it stands
8. **After that:** the jobs counting stock down (phase 2), more profile sources (Klipper; PrusaSlicer's other vendors' printers, FFF and SLA), then smart plugs (Shelly, Tasmota) behind the [device tree](Design:-Devices-in-a-Tree)
9. **Thinking:** the [multi-tenant hub](Design:-Multi-Tenant-Hub), and the choices to make now so it stays possible
