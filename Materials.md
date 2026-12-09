The **Materials** page (in the sidebar) keeps the space's filament, resin and label stock: which materials there are, the spools of each, what is left, where they are and what is on which printer. It is built on [OpenPrintTag](https://openprinttag.org), Prusa's open standard for a spool's tag, and works as Prusa Connect Local's Materials does ([#275](https://github.com/CuriousTimo/Maker-Connect/issues/275)).

> **Spoolman** is temporarily not in the hub: Moonraker, OctoPrint's Spoolman plugin and other Spoolman clients cannot use it now. Whether it comes back on top of OpenPrintTag: [#126](https://github.com/CuriousTimo/Maker-Connect/issues/126).

## Filament and resin

The catalogue is the [OpenPrintTag database](https://database.openprinttag.org): its brands, materials and packages, with colours, temperatures, density and drying. **Search** matches every word you type, in any order; narrow it by printing technology (FFF or SLA), type, manufacturer and colour, and with the chips **★ Favourites**, **In stock**, **My custom** and **On a printer**. **Sort** by relevance, name, brand, type, spools or weight left.

Each row shows a material's colour, name, brand, type, its spools and the weight left. **+** adds a spool of it, **☆** stars it.

- **Add material**: find it in the database, pick its package (the spool it comes on), and add its spools.
- **+ Custom material**: one that is not in the database, with its manufacturer, type, colour (and RAL code) and its temperatures.

## A material and its spools

A material's page shows its nozzle, bed and chamber temperatures, preheat, drying, density and hardness, and below them its spools.

- **Add spool**: the package, how many, the filament weight when new, the empty spool, the length, and what it weighs now on a scale or the weight left. Each spool gets a number.
- On each spool: **Label**, **Edit**, **Copy**, **Delete**. A spool a Prusa printer read from its tag is marked **NFC**.
- **Label** makes a label from the material's OpenPrintTag data, with a QR code that opens this material or spool again: 89 × 36 mm on a LabelWriter 450 (Large Address), or two 25 × 13 mm stickers on a LabelWriter 320. You see it before it prints ([#330](https://github.com/CuriousTimo/Maker-Connect/issues/330)).

## Labels

The tapes and label rolls your label printers know (DYMO, Brother), searchable and by maker, with the chips **★ Favourites**, **In stock** and **On a printer**. **Add rolls** puts them in stock.

## Board

The **Board** shows the printers on top, each with what it has loaded and what the printer reports itself, and below them a column per location. **Drag** a spool to a printer, a location or a dry box slot; with the keyboard, pick its place from the list on the spool.

- **New location**: a name, and whether it is a **dry box**: pick a model and its slots are filled in, or give the number of slots yourself.
- **Edit** on a column changes its name or slots, or removes it.
