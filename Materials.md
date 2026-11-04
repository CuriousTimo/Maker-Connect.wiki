The **Materials** page (in the sidebar) keeps what the space has: filament, label tapes, sheets. Each spool and cassette is an **item** with a code and a label; each shelf, drawer or dry box a **location** with one too. The design behind it: [Consumables and Stock](Design:-Consumables-and-Stock).

![The stock page](images/stock.png)

## Getting started

1. **New location** for each place things are kept: *Shelf A1*, *Dry box 1*, *Drawer D12*. Each gets a code (`L-0001`) and a **Label** button.
2. **New material** for what you buy. Start from the catalogue by typing a few letters (it forgives typos: *prsa petg*, *devl pla*) (the tapes your label printers take, drawn as they look; 271 filaments from [PrusaSlicer's profiles](https://github.com/prusa3d/PrusaSlicer-settings-prusa-fff): Prusament, Devil Design, Fiberlogy, colorFabb… with their density, empty spool weight and temperatures) or by hand: its kind, brand, name, colour, how much one comes with (1000 g, 7 m), how many to keep at least, and its **EAN** (the barcode on the box), so a scan finds it.
3. **Receive** what came in: the material, how many, where. Each gets a code: `S-0001`, `S-0002`…
4. Print their labels: on an item, **Print its label** opens your label printer's editor with its code, its name and a QR code filled in.

## Every day

![An item](images/stock-item.png)

- **Scan** anything: a USB or Bluetooth barcode scanner types the code and Enter, anywhere on the page (or in the scan box). An item opens; a location shows what is there; a product's EAN starts receiving it; an unknown barcode becomes a new material.
- **Move** an item: open it, then scan a location's label.
- **Load** an item into a machine: a spool into a printer, a cassette into a label printer. What was loaded there goes back to stock; a tape tells the label printer which tape it has.
- **Weigh** a spool: put it on the scale with its spool and type what it says; the empty spool (278 g for Prusament, 250 g for Devil Design, or what you weighed) is taken off. Or set what is left, or count it. The difference is kept.
- **Used up** when it is empty.
- **Edit** a material to change it, such as its **colour name** (*Galaxy Black*), which shows with its name everywhere and on its labels.

Every change is a movement with its time, shown as the item's history. The jobs taking what they use from the loaded item (grams from the slicer, metres of tape per label) come next.
