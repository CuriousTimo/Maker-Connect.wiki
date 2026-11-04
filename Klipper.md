Printers on Klipper connect **without an agent**: their Moonraker connects to Maker Connect by itself, as a Prusa MINI does with Prusa Connect. Not yet tried on a real printer: tested against a stand-in that says what Moonraker says.

## Why no agent

A printer on Klipper always has a Linux computer (a Raspberry Pi, or one built into the printer): Klipper's logic runs there, the board only moves. Beside it nearly always runs **Moonraker**, the service Mainsail and Fluidd talk to. Moonraker has a component that connects outward to SimplyPrint's cloud; its address can be set, so it can connect here instead.

## Adding one

1. **＋ next to Machines → A printer on Klipper**, and give it a name.
2. The wizard shows two lines, with this cloud's address filled in:

   ```ini
   [simplyprint]
   url: ws://192.168.1.20:8460/simplyprint/<token>
   ```

3. In Mainsail or Fluidd: **Machine** (or Configuration) → `moonraker.conf`, add the lines, save, and restart Moonraker.
4. The wizard says **Connected** once it reports. Choose its profile under **Settings → Change profile** (filter on Klipper, or type *voron*): Moonraker does not say which printer it is.

Open the page by this computer's address on the network, not as `localhost`: the printer must reach the address in the line. The lines are also on the printer's **Settings → Connection**.

## What works

- Its state, temperatures (with targets), Klipper's version and its computer.
- **Commands** from Control and the Terminal, with what Klipper answered.
- **Files**: print one from the Files page; Moonraker fetches it from here and starts it. Progress, time left, pause, resume, stop.
- **Bed level**: *Probe bed* sends `G28` and `BED_MESH_CALIBRATE`; the mesh comes by itself.
- What every printer has: the spool loaded, *Take the print*, out of use, speed and flow.

## Good to know

- The `url` option is in Moonraker's code, not its documentation: a newer Moonraker may change it.
- A printer has one `[simplyprint]` section: pointed here, it is not on SimplyPrint at the same time.
- Next for Klipper: Maker Connect's Materials speaking Spoolman's API, so Moonraker's `[spoolman]` reports the filament each print uses.

## Profiles

46 printers on Klipper have a profile: 37 made from [Klipper's printer configurations](https://github.com/Klipper3d/klipper/tree/master/config) (the ones Marlin's examples lack) and the Vorons by hand from [VoronDesign](https://github.com/VoronDesign)'s stock configs: 0.2, Trident 250/300/350, 2.4 250/300/350, Switchwire, Legacy. See [Machine Profiles](Machine-Profiles).
