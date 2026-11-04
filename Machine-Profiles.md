A profile is what Maker Connect knows of a machine model: its size, its firmware, how an agent recognises it, and a drawing. One TOML file and one SVG per model, in [profiles/](https://github.com/CuriousTimo/Maker-Connect/tree/main/profiles), by brand. They are built into the cloud, so it stays one file to install.

![A label printer's machine card: its drawing, profile, the tapes it takes, resolution](images/label-overview.png)

## Today

**250 machines of 85 brands**: see [Supported Machines](Supported-Machines). Most 3D printers are made from [Marlin's example configurations](https://github.com/MarlinFirmware/Configurations); a few are made by hand (the Prusas with their own recognition, the Ortur laser, the DYMO with its tapes).

## Made from Marlin's examples

`scripts/import-profiles.sh` clones (or updates) Marlin's example configurations into `reference/`, makes one profile per machine model, and writes the [Supported Machines](Supported-Machines) page:

- **One profile per model**: the folder under the brand is the model; deeper folders are its variants (other boards, upgrades: the Ender-3 has 25), and the names they all give themselves (`CUSTOM_MACHINE_NAME`, what the printer says to `M115`) go into `[detect] machine_types`, so any of them is recognised.
- **Facts only**: bed size and height (`X_BED_SIZE`, `Y_BED_SIZE`, `Z_MAX_POS`, a delta's radius), the hottest usable nozzle and bed (Marlin's limits less 15 and 10 °C), extruders, how it moves (`COREXY`, `DELTA`: for its drawing), the firmware version (`CONFIGURATION_H_VERSION`).
- **Hand-made wins**: a profile without the `source = "marlin-configurations@…"` line is never overwritten; delete that line from a made one to take it over. When both know a machine, the hand-made one is recognised first.
- Run it now and then: Marlin updates its examples with each release.

The filament catalogue of the [Materials](Materials) page is made the same way, from PrusaSlicer's own vendor profiles (`filaments/prusaslicer-prusa-fff.toml`, by the same script).

Next sources to add the same way: Klipper's printer configs, and PrusaSlicer's vendor profiles (FFF and SLA), which also give the name a slicer writes into a file, so "sliced for" matches the machine.

## A profile

```toml
brand = "Prusa"
model = "Original Prusa i3 MK3S/+"
kind = "fdm"                       # fdm, laser, cnc, cutter, label, paper, other
build_volume_mm = [250, 210, 210]  # x, y, z
bed_origin_mm = [0, 0]             # where X0 Y0 is, from the bed's front left corner
nozzle_mm = 0.4
firmware = "prusa"                 # prusa, marlin, klipper, grbl, dymo-d1, ...
max_nozzle_c = 300
max_bed_c = 120
printer_models = ["MK3S"]          # the slicer's printer_model, to tell a file was sliced for it

[detect]                           # how an agent recognises it
model_code = 302                   # Prusa's M862.2 Q
machine_type = "Prusa i3 MK3S"     # M115's MACHINE_TYPE (or a USB product name)
```

A label printer has no build volume; it lists the media it takes instead:

```toml
dpi = 180
head_dots = 64

[[media]]
id = "45013"                       # the article number, on the cassette
name = "12mm Black on White"
width_mm = 12
ink = "#000"
background = "#fff"
```

Values marked `# check` are not yet confirmed on the machine itself.

## The drawing

`profiles/<brand>/<model>.svg`, 160 × 160, in the style of the others: a light rounded square, a soft shadow, the machine in a few flat shapes from the side it is best known by. No logos. A profile without one shows a drawing of its kind and how it moves (`profiles/_generic/`: bed slinger, CoreXY, delta, laser, CNC).

## Adding one

1. Copy a profile of the same kind; measure or look up the values; mark what you could not check with `# check`.
2. Draw it (or leave the drawing out: the page then says "No picture yet").
3. `cargo test -p maker-connect-cloud` loads every profile, so a typo shows at once.
4. A pull request per machine.
