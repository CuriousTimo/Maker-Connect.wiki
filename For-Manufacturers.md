This page is for companies that make machines, tools and devices for makers: 3D printers, lasers, label printers, scales, cameras, input devices and the like. It says how Maker Connect supports a device, how each claim is proved, and how you can help get your device verified on real hardware.

## Maker Connect in short

Maker Connect is one place for all of a workshop's machines, for makerspaces and for serious home makers. A small **agent** next to the machines (or a machine's own firmware) connects out to a **server** the space hosts itself. The website shows every machine live, sends it files, follows its jobs and keeps who may use what. It is open source under the [AGPL-3.0](https://github.com/CuriousTimo/Maker-Connect/blob/main/LICENSE), written in Rust, and runs on small boards: the agent below runs on an Orange Pi PC in 21 MB of memory.

![The server's Now page: every machine of a space by kind, Prusa, Creality, Ortur and DYMO side by side (the public demo, made-up names)](images/hub-now.png)

![The agent's own page: four DYMO label printers and a Marlin printer, all connected to the server](images/agent-devices.png)

Between the agent and the server, every device speaks **one protocol: the printer side of the Prusa Connect SDK**, to the letter, with Buddy 8.0.2 as the firmware reference. Where a device needs something the protocol does not have, we add to it only: nothing is renamed or changed, and a Prusa printer never notices. The additions are written down, each one sourced in Prusa's code, in the [SDK extension proposal](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/design/prusa-sdk-extension.md).

That is how devices that are not printers take part: DYMO label printers, GRBL lasers, cameras, a scale, a door controller for lockers, and a Stream Deck as an overview at the bench.

![A Stream Deck's keys as Maker Connect draws them: a key per machine with its state, the lockers, the bottom row for navigation (a render of the demo)](images/streamdeck-demo-1-printers.png)

## How a device is supported

1. **One reference.** For each device we pick one working, maintained reference that already drives it: the maker's own software first (your driver, your firmware, your app), otherwise the established open project. We name it and its exact commit.
2. **Ported, not paraphrased.** We translate the reference's code to Rust, file by file, keeping its licence and naming it as the source. The machine must not be able to tell it is not talking to the reference: the same bytes, in the same order, with the same timing. Nothing is invented on the wire: no own timings, retries or "safety" checks the reference does not have.
3. **Proved by running both.** An audit runs the reference's own code and ours on the same examples and compares what both send and read. Each row is "identical", or says exactly where it differs. A script checks every audit, and anything not compared is listed as not covered. The audits are in [docs/audits](https://github.com/CuriousTimo/Maker-Connect/tree/main/docs/audits).
4. **Tested on the machine.** Only a test on the real device, with the date and the commit, makes a device "Verified on hardware".

The [Hardware](Hardware) page lists every device with one of four statuses, each with its proof, and a script refuses a row without it:

- **Verified on hardware**: tested on the real machine, with the date and the commit.
- **Same driver, not tested**: the reference's own source drives it like a verified model.
- **Audit done, waiting for hardware**: the audit is identical, but nobody has tried it on the device.
- **Planned**: an issue, nothing more yet.

## What we ask

Many devices on the [Hardware](Hardware) page stop at "Same driver, not tested", "Audit done, waiting for hardware" or "Planned", for one reason: we do not have the device. A loan or a donation of one unit moves it to "Verified on hardware", in public, with the date, the commit and what was done.

What you get:

- Your device supported by a driver that follows your own software to the letter, with a public audit anyone can rerun.
- A public test result on real hardware, and an issue on the repository for any problem we find.
- Your device on the [Hardware](Hardware) page and on [maker-connect.xyz/hardware](https://maker-connect.xyz/hardware/).

What we do not do: change your device's firmware, ask you for source code you have not published, or claim support we have not tested.

## Security

Maker Connect has no security policy file yet. To report a problem, open an issue at [github.com/CuriousTimo/Maker-Connect/issues](https://github.com/CuriousTimo/Maker-Connect/issues). Please leave out exploit details, keys and personal data: say only that you found a security problem and which part it touches. We will then agree how to hand over the details.

## Licence

Maker Connect is AGPL-3.0. Ported code keeps its own licence and names its source; the full list is in the [README](https://github.com/CuriousTimo/Maker-Connect#readme).

Some of the code we port has no licence file. PrusaLink and the printer side of the Prusa Connect SDK have none on GitHub, and the SDK's `setup.py` says "Freeware". We port them and name them as the source in the [README](https://github.com/CuriousTimo/Maker-Connect#readme). We have not asked Prusa for a licence, and we make no claim about what the word "Freeware" allows.

If Prusa wants other terms, such as different credit, a licence, or a part left out, please say so in an [issue](https://github.com/CuriousTimo/Maker-Connect/issues) on the repository, and we will talk about it.

Other ported code keeps its own licence: OctoPrint (AGPL-3.0), labelle (Apache-2.0), gcode-metadata (LGPL-2.0 or later). Prusa-Firmware-Buddy (GPL-3.0) is read for the protocol.

## Contact

Write to us on GitHub: open an issue at [github.com/CuriousTimo/Maker-Connect/issues](https://github.com/CuriousTimo/Maker-Connect/issues), or contact the maintainer, [CuriousTimo](https://github.com/CuriousTimo). A loan or donation of a device, a question about a driver, or a correction to how we describe your product can all start there.
