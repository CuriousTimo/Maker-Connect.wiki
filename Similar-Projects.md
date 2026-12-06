Other projects that manage 3D printers or makerspaces, and how Maker Connect differs. Checked on 2026-11-23, and for bench power supplies and cell testers on 2026-11-29: licences, languages and last activity come from each project's GitHub page. What commercial products do is taken from their own pages, so read it as what they say about themselves.

## In short

Many projects manage 3D printers, and a few manage makerspaces with machine access. Almost none do both, and none we found drives lasers, label printers and cameras as well, nor a bench power supply or a battery cell tester. Maker Connect aims at that whole, the machines a maker actually uses rather than printers alone: one open hub you host yourself for every machine on the bench and in a space, with members and permissions, and one protocol (Prusa Connect's, to the letter) for every device. Where Maker Connect stands today is on [Hardware](Hardware) and the [Roadmap](Roadmap).

## Open projects for 3D printers

| Project | Licence | Written in | Last push | What it does |
|---|---|---|---|---|
| [OctoPrint](https://github.com/OctoPrint/OctoPrint) | AGPL-3.0 | Python | 2026-11 | One printer per instance, with many plugins; several instances on one server work but are not supported ([forum](https://community.octoprint.org/t/multiple-printers-per-server-megathread/7778)) |
| [Obico](https://github.com/TheSpaghettiDetective/obico-server) | AGPL-3.0 | Python, Vue | 2026-11 | Self-hosted; spots failing prints from the camera |
| [Moonraker](https://github.com/Arksine/moonraker) | GPL-3.0 | Python | 2026-10 | The API in front of Klipper |
| [Mainsail](https://github.com/mainsail-crew/mainsail), [Fluidd](https://github.com/fluidd-core/fluidd) | GPL-3.0 | Vue, TypeScript | 2026-11 | Web pages for one Klipper printer |
| [FDM Monster](https://github.com/fdm-monster/fdm-monster) | AGPL-3.0 | TypeScript | 2026-11 | A print farm on top of OctoPrint and Klipper |
| [OctoFarm](https://github.com/OctoFarm/OctoFarm) | AGPL-3.0 | JavaScript | 2023-05 | Quiet since 2023; FDM Monster carries on the idea |
| [Spoolman](https://github.com/Donkie/Spoolman) | MIT | Python, TypeScript | 2026-11 | Filament stock; Maker Connect's [Materials](Materials) followed its API until 2026-12-02; temporarily out ([#126](https://github.com/CuriousTimo/Maker-Connect/issues/126)) |

## Commercial print farms

- **SimplyPrint**: cloud, several brands, a plan for schools.
- **Printago**: cloud, production from order to print, a student role since September 2026.
- **3DPrinterOS**: cloud fleet management, mostly for education.
- **Repetier-Server**: commercial, self-hosted, several brands.
- **Prusa Connect** and **Bambu Lab's farm manager**: each for its own brand.

## Makerspace management

| Project | Licence | Written in | Last push | What it does |
|---|---|---|---|---|
| [Fabman](https://fabman.io/) | Commercial, cloud | — | — | Members, required training, doors (also Nuki), payments through Stripe; a machine is switched on and off by its power (the Fabman Bridge) |
| [Fab-manager](https://github.com/sleede/fab-manager) | AGPL-3.0 | Ruby, TypeScript | 2026-11 | Fab labs: booking machines, memberships, invoices |
| [MemberMatters](https://github.com/membermatters/MemberMatters) | MIT | Python, Vue | 2026-04 | Members, payments, doors, and an ESP32 interlock that releases a machine |
| [machine-access-control](https://github.com/jantman/machine-access-control) | MIT | Python | 2026-11 | Decatur Makers: an RFID release per machine |
| [SpaceWorks](https://github.com/SpaceWorks-Labs/SpaceWorks) | AGPL-3.0 | Python, TypeScript | 2026-11 | See below |

**SpaceWorks** comes closest. It is self-hosted makerspace software (Django and React, started June 2026): inventory, lending, events, a certification per machine type, and a print queue with filament. Its devices module lets printers and label printers enrol with their own key and send signed heartbeats, much like Maker Connect's agent dialling the hub. By its own documentation, driving the printers themselves is still to come ("arrive with their adapter lanes"), and it has its own protocol. We saw no lasers, cameras or lockers in it.

## How Maker Connect differs

| | Maker Connect | Most of the others |
|---|---|---|
| Kinds of machine | 3D printers, label printers, cameras, a bench power supply, a battery cell tester and lockers; lasers almost; CNC routers and cutting plotters on the list | 3D printers only |
| Drives the machine and manages who may use it | Both, in one hub | One or the other: OctoPrint and Obico drive, Fabman and MemberMatters manage access |
| Protocol | Prusa Connect's, to the letter, for every device | Each its own |
| Hosting | Self-hosted, AGPL-3.0 | Often cloud or commercial |
| Proof | Every claim on [Hardware](Hardware) has its proof: a date and a commit, or the reference's source | Rarely this strict |
| Written in | Rust: native programs, no interpreter or runtime to install | Mostly Python, TypeScript or Ruby |

## Many systems, native Rust

The hub and the agent are written in Rust and built as native programs for every system below, from one code base. CI builds and tests on four of them on every push to main; a release adds the cross-builds.

| System | Processor | Build | In CI on every push |
|---|---|---|---|
| Linux | x86-64 | cross-built (zig) | yes |
| Linux | ARM 64-bit (Raspberry Pi 3, 4, 5) | cross-built (zig) | yes |
| Linux | ARM 32-bit (`armv6`, 32-bit Raspberry Pi OS) | cross-built (zig) | — |
| macOS | Apple silicon | native | yes |
| macOS | Intel | native | — |
| Windows | x86-64 | cross-built (zig) | yes |

Builds are not tests on hardware: the machines on [Hardware](Hardware) are tested on a Raspberry Pi (Linux, 32-bit ARM), and only that is called verified. The hub stores its data in PostgreSQL. How to build and run the agent yourself is on [The Agent](The-Agent).
