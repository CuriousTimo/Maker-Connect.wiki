Printers on Klipper connect **without an agent**: their Moonraker connects to Maker Connect by itself, as a Prusa MINI does with Prusa Connect. Not yet tried on a real printer: tested against a stand-in that says what Moonraker says.

## Why no agent

A printer on Klipper always has a Linux computer (a Raspberry Pi, or one built into the printer): Klipper's logic runs there, the board only moves. Beside it nearly always runs **Moonraker**, the service Mainsail and Fluidd talk to. Moonraker has a component that connects outward to SimplyPrint's hub; its address can be set, so it can connect here instead.

## Adding one

The v2 **Add machine** page has no Klipper choice yet: it comes with [#9](https://github.com/CuriousTimo/Maker-Connect/issues/9), with the check of every row against Moonraker. The hub already serves Moonraker's link (`/simplyprint/<token>`).

## What works

- Its state, temperatures (with targets), Klipper's version and its computer.
- **Commands** from Control and the Terminal, with what Klipper answered.
- **Files**: print one from the Files page; Moonraker fetches it from here and starts it. Progress, time left, pause, resume, stop.
- **Bed level**: *Probe bed* sends `G28` and `BED_MESH_CALIBRATE`; the mesh comes by itself.
- What every printer has: the spool loaded, *Take the print*, out of use, speed and flow.

## Good to know

- The `url` option is in Moonraker's code, not its documentation: a newer Moonraker may change it.
- A printer has one `[simplyprint]` section: pointed here, it is not on SimplyPrint at the same time.
- Moonraker's `[spoolman]` cannot use the hub now: Spoolman is temporarily out of the hub ([#126](https://github.com/CuriousTimo/Maker-Connect/issues/126)).

## Profiles

46 printers on Klipper have a profile: 37 made from [Klipper's printer configurations](https://github.com/Klipper3d/klipper/tree/master/config) (the ones Marlin's examples lack) and the Vorons by hand from [VoronDesign](https://github.com/VoronDesign)'s stock configs: 0.2, Trident 250/300/350, 2.4 250/300/350, Switchwire, Legacy. See [Machine Profiles](Machine-Profiles).
