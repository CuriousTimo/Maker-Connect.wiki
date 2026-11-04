The **Materials** page (in the sidebar) keeps every spool and cassette the space has: what is left, where it is, what is loaded in which machine. It is built on [Spoolman](https://github.com/Donkie/Spoolman)'s model (vendors, filaments, spools) and speaks its API, so what works with a Spoolman works with Maker Connect: Moonraker, OctoPrint's Spoolman plugin, Mainsail, Fluidd, and scales such as SpoolmanScale. See [Spoolman](#spoolman-compatible) below.

![The library: spools grouped by filament, what is left of each, and the chosen spool in the inspector beside it](images/materials.png)

## The library

On the left, the spools **grouped** by filament (or by vendor, location, material, or not at all), each with what is left as a bar and in grams, its location or what it is loaded in. A group shows the total and how many spools, and *low* in red when there are fewer than you keep; a group folds shut. **Search** narrows it (a name, a colour such as *orange*, a location, a lot, `S-0007`); **+ Filter** by material, vendor or location; **Sort** by name, what is left, last used or newest; **Used up** shows the archived ones too.

On the right, the **inspector** for what you click:

- **A spool**: what is left of what it came with, and its actions:
  - **Adjust weight**: *Weigh* it (type what the scale says, with its spool: the empty spool is taken off, from the spool, its filament or its vendor), or take off what was *Used*.
  - **Print label** on your label printer.
  - **Duplicate**: a new, full spool like this one (same filament, weights, price, lot, location and your fields), as when a second one of the same arrives. It is not loaded and not in a slot: those stay with the original.
  - **Archive** when it is used up (and back again).

  Below, its **Location**, its **Slot** in a dry box and the machine it is **Loaded in**, and its details (lot, weights, price, dates, a note, your own fields): they save as you change them. Its **NFC tags**, and its **history**: every weighing, move, load and job, with when.
- **A filament** (click its group): its name, vendor, material, colour and colour name, diameter, density, what one spool holds, the empty spool, temperatures, how many to keep at least, its article number or EAN. *Add spools of it*, or **Duplicate** it: a new filament with the same settings, to change only its colour or name (it is your own from then on, not SpoolmanDB's).
- **A vendor**: its name and the weight of its empty spools, and its filaments.

On a phone the inspector slides up from below.

## Adding spools

![Add spools: "prusament pla galaxy" typed, SpoolmanDB's Prusament Galaxy filaments found](images/materials-add.png)

**Add spools**, then type what it is: your own filaments, your label printers' tapes, and **SpoolmanDB** (thousands of filaments of their makers, with their colours, weights, empty spools and temperatures) are searched at once. Pick one, then how many, where, what each holds, the empty spool, the lot and the price: each becomes a spool with its number (`S-0012`). Not found? **Make a new filament**: a vendor (an existing one or a new one), a material (picking one from SpoolmanDB's list fills in its density and temperatures), its colour.

## Locations, dry boxes, and the board

![The board: the 3D printers and the label printer on top with what each has loaded, below the locations: a cabinet with tapes, a RepBox dry box with its six slots, and spools without a location](images/materials-board.png)

**Locations** shows the board. On top, the **machines grouped by kind** (3D printers, label printers), each with the spool or cassette loaded in it; this strip stays in view as you scroll. Below, a column per **location** (a shelf, a cabinet, a dry box: each with a code such as `L-0003`) and one for spools without a location. **Drag** a spool onto a location, a slot or a machine, or tap it and then where it goes.

- **New location**: a name, a description (*under the bench, left*), and what it is. Pick a **dry box** from the list (SUNLU, eSUN, Creality, Bambu Lab, Polymaker, Anycubic, EIBOS, BlueRolls, Repkord's RepBox) and its slots are filled in, or give a number of **slots** yourself.
- A location with slots is drawn with them: a spool goes in a slot, and an empty slot says so.
- In a column's head, the **tag icon** prints the location's label (its code as a QR code, scanning it moves the open spool there) and the **pencil** changes its name, description and slots, or removes it (its spools go to *No location*). Hover over either to see what it does.

![Editing a location: a Repkord RepBox v2.5 with 6 slots, its name and description, Save and Remove](images/materials-location.png)

**What fits where.** A label tape goes into a label printer, a filament into a 3D printer, and a dry box holds filament only. When you pick a spool, the places it cannot go are greyed out, and dropping it there is refused with a reason.

**Loading from a dry box.** A spool loaded from a dry box keeps its location and slot: the filament runs from the box into the printer, and the printer's Spool tile says *from RepBox v2.5, slot 2*. A spool loaded from a shelf or with no location leaves it: it is on the printer now. Moving a loaded spool to another dry box keeps it loaded; moving it to a shelf takes it off the machine. *Not loaded* in the inspector unloads it.

![A printer's Overview: the Spool tile with the spool's colour, 1000 g left, S-0001 Prusa Orange PETG from RepBox v2.5, slot 2](images/printer-spool.png)

**Board by** groups the board by one of your own fields instead (a choice or a short text: *Drying: open, sealed, in the dryer*), and dragging sets that field.

## Scanning

Type or scan into the search box, or anywhere on the page (a USB or Bluetooth barcode scanner types the code and Enter):

- `S-0007` opens that spool; a link from a label (`…/stock#S-0007`) does too, and so do Spoolman's own labels (`WEB+SPOOLMAN:S-7`, `…/spool/show/7`): labels printed before moving here still work.
- `L-0002` (a location's label) moves the open spool there, or shows what is there.
- An **EAN** finds the filament it is the article number of, and starts adding spools of it.
- An **NFC tag's UID** opens the spool it is linked to.
- The camera button reads a **QR code or a barcode** with the camera (Chrome and Edge; the browser allows the camera on https or on localhost). A phone's own camera app opens a label's QR code directly.

## Jobs count it off

A print that finishes counts the filament its file says (grams, or metres turned into grams) off the spool loaded in its machine; a stopped one, the part it got through. A label counts its length in metres off the cassette. Each is a line in the spool's history (*used −12.5 g · job cube.gcode*). When Moonraker reports use itself while a print runs, the job does not count it again.

## Your own fields, and the label

![Fields and labels: your own fields for spools and filaments, and what a spool's label says](images/materials-fields.png)

**Fields and labels** adds fields to every spool or filament: text, a number, a date, yes or no, a choice (*Last dried*, *Drying*, *Shore hardness*). They are asked in the inspector, shown to Spoolman's clients, and can group the board. **A spool's label** says what its label holds, one line each: `{code}`, `{vendor}`, `{name}`, `{material}`, `{color}`, `{diameter}`, `{weight}`, `{nozzle}`, `{bed}`, `{lot}`, `{location}`, and your fields by their key. The QR code beside it opens the spool.

## Spoolman compatible

- **Its API**, at this cloud's address: `http://<cloud>:8460/api/v1/…`, as Spoolman's: vendors, filaments and spools with their filters, sorting and paging; `use` and `measure`; NFC tags (linking, scanning, readers) as Spoolman 0.27 has them; extra fields; settings; export as CSV or JSON; its WebSockets. Give it to:
  - **Moonraker** (Klipper): `[spoolman]` `server: http://<cloud>:8460` in `moonraker.conf`: it then counts filament off the active spool as it prints.
  - **OctoPrint**'s Spoolman plugin, **Mainsail** and **Fluidd** (through Moonraker), **KlipperScreen**.
  - **Scales**: SpoolmanScale and others that speak to a Spoolman weigh a spool and write it back here.
- **Moving here**: *Import from Spoolman* reads a running Spoolman (its address) or its JSON export of spools: vendors, filaments, spools, tags and fields. A spool keeps its number where it is free, so its labels and tags still find it.
- **Moving back**: export the spools as CSV or JSON, or *Copy to that Spoolman* writes everything to a running one through its API.

What Spoolman does not have stays Maker Connect's and goes out as extra fields: a material's kind and unit (a label tape counts metres), its colour's name, a tape's ink and width, the machine a spool is loaded in (`loaded_in`) and its slot in a dry box (`slot`). A dry box's slots and model stay here too; Spoolman sees the location by its name. Spools from before this model moved over by themselves: a brand became a vendor, a material a filament, an item a spool with its number.
