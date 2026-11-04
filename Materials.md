The **Materials** page (in the sidebar) keeps what the space has: filament, label tapes, sheets. Each spool and cassette is an **item** with a code and a label; each shelf, drawer or dry box a **location** with one too. The design behind it: [Consumables and Stock](Design:-Consumables-and-Stock).

![The Materials page: totals, the materials with their spools and cassettes, a scan box](images/materials.png)

A spool or cassette **loaded** in a machine shows on that machine's card in the list and on its Overview, with what is left: `S-0007 · Galaxy Black · 412 g left`. Next: Materials compatible with [Spoolman](https://github.com/Donkie/Spoolman), its API and its data (see the [Roadmap](Roadmap)).

## Getting started

1. **New location** for each place things are kept: *Shelf A1*, *Dry box 1*, *Drawer D12*. Each gets a code (`L-0001`) and a **Label** button.
2. **New material** for what you buy, from the catalogue or by hand:
   - **Start from**: type a few letters and pick one; typos are forgiven (*prsa petg*, *devl pla*). The catalogue has the tapes your label printers take, drawn as they look, and 271 filaments from [PrusaSlicer's profiles](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff) (Prusament, Devil Design, Fiberlogy, colorFabb…), each with its density, empty spool weight and temperatures. The profiles do not name colours: add yours.
   - Then its kind, brand, name, **colour** and **colour name** (*Galaxy Black*), how much one comes with (1000 g, 7 m), how many to keep at least, its **empty spool** weight, and its **EAN** (the barcode on the box), so a scan finds it.

   ![New material: "prsa petg" typed, the Prusament PETGs found with their density, spool and temperatures](images/materials-new.png)
3. **Receive** what came in: the material, how many, where. Each gets a code: `S-0001`, `S-0002`…
4. Print their labels: on an item, **Print its label** opens your label printer's editor with its code, its name and a QR code filled in.

## Every day

![An item: what is left, where, its filament's facts, move, load, weigh on its spool, its label, its history](images/materials-item.png)

- **Scan** anything: a USB or Bluetooth barcode scanner types the code and Enter, anywhere on the page (or in the scan box). An item opens; a location shows what is there; a product's EAN starts receiving it; an unknown barcode becomes a new material.
- **Move** an item: open it, then scan a location's label.
- **Load** an item into a machine: a spool into a printer, a cassette into a label printer. What was loaded there goes back to stock; a tape tells the label printer which tape it has.
- **Weigh** a spool: put it on the scale with its spool and type what it says; the empty spool (278 g for Prusament, 250 g for Devil Design, or what you weighed) is taken off. Or set what is left, or count it. The difference is kept.
- **Used up** when it is empty.
- **Edit** a material to change it, such as its **colour name** (*Galaxy Black*), which shows with its name everywhere and on its labels.

Every change is a movement with its time, shown as the item's history. The jobs taking what they use from the loaded item (grams from the slicer, metres of tape per label) come next.
