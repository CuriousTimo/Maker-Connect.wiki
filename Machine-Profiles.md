A profile is what Maker Connect knows of a machine model: its size, its firmware, how an agent recognises it, and a drawing. One TOML file and one SVG per model, in [profiles/](https://github.com/CuriousTimo/Maker-Connect/tree/main/profiles), by brand. They are built into the cloud, so it stays one file to install.

![A label printer's machine card: its drawing, profile, the tapes it takes, resolution](images/label-overview.png)

## Today

| Brand | Model | Kind |
|---|---|---|
| Prusa | MINI, MK2.5S, MK3S | 3D printer |
| Zaribo | 320 | 3D printer |
| Ultimaker | 3 Extended | 3D printer |
| Ortur | Laser Master 2 Pro S2 | Laser |
| DYMO | LabelManager PnP | Label printer |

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

`profiles/<brand>/<model>.svg`, 160 × 160, in the style of the others: a light rounded square, a soft shadow, the machine in a few flat shapes from the side it is best known by. No logos.

## Adding one

1. Copy a profile of the same kind; measure or look up the values; mark what you could not check with `# check`.
2. Draw it (or leave the drawing out: the page then says "No picture yet").
3. `cargo test -p maker-connect-cloud` loads every profile, so a typo shows at once.
4. A pull request per machine.
