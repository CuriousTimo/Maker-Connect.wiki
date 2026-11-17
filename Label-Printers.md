Label printers are a real maker tool, and almost always awkward because of their software. Maker Connect drives them itself: no vendor software, no driver. Each printer follows one reference, and the agent's port is checked against it.

## Supported

| Printer | Connection | Status |
|---|---|---|
| DYMO LabelManager PnP (tape) | USB, through the agent, `--mode dymo-pnp` | **Tried**: macOS and Windows, 12 mm tape. Follows labelle |
| DYMO LabelWriter 450 (die-cut labels) | USB, through the agent, `--mode labelwriter-450` | **Tried** on the real printer. Follows DYMO's CUPS driver 1.4.0, with DYMO Connect's catalogue |
| Brother QL, PT; other DYMO families | | Next: from [thermal-label](https://thermal-label.github.io/)'s protocol notes |

## Setting up a DYMO LabelManager PnP

1. Plug it in on the computer with the agent, switch it on. It shows up as a small USB stick ("LM PNP", DYMO's software for Windows): leave that alone, nothing needs installing or switching.
2. Run the agent with `--kind label --mode dymo-pnp` (see [Getting Started](Getting-Started)). It finds the printer on USB by itself.
3. Add it with its code, and choose its profile (LabelManager PnP) under **Settings**.
4. On its **Label** tab, under **Tape loaded**, choose the cassette that is in: its article number is on the cassette (`45013` is 12 mm black on white). The printer only tells whether a cassette is in, not which.

![A label printer's Overview: cassette, tape with its article number, battery and job](images/label-overview.png)

The PnP has a battery and switches itself off after a while; it then shows as Disconnected and comes back when switched on. A battery that was flat for long may need some time on USB first.

## Setting up a DYMO LabelWriter 450

1. Plug it in on the computer with the agent, and switch it on. No driver is needed.
2. Run the agent with `--kind label --mode labelwriter-450` (see [Getting Started](Getting-Started)).
3. On Linux the agent needs access to the USB device, so a udev rule is needed, once. Without it the agent cannot open the printer.
4. Add it with its code.
5. It has its own **Label** page. Under the roll loaded, choose your roll from DYMO Connect's 57 rolls, by the number on the box (for example `S0722530`, which holds two labels side by side). The label is drawn at that roll's size.

Labels print on the real printer.

## The label editor

![The Label tab: text, font, a QR code, and the preview of the dots that will burn on 12 mm tape](images/label.png)

The **Label** tab draws the label as SVG at the tape's size, and the preview shows the **dots that will burn**, in the tape's own colours: what you see is what prints.

- **Text**: up to three lines, filling the tape's height (or less with *Size*); a font (sans, serif, mono, narrow) and bold or regular.
- **Frame** and **Inverted** (white on a burned background).
- **Code**: a **QR code**, **Code 128** or **EAN-13**, before the text. *What it encodes* defaults to the text.
- **Drawing**: an SVG (or PNG) placed before the text at the tape's height.
- **Print** sends the label as a PNG, one pixel a dot; it lands in **Files** as well, to print again.

### Codes that scan

On 12 mm tape there are 64 dots across (180 dpi), so codes are drawn on whole dots, never in between:

- A **QR code** gets as many dots a module as fit: two for up to 29 modules (QR version 3: about 50 characters), then one, with a warning that it may not scan. Short codes (an id, not a long URL) scan best.
- A **barcode** gets two dots a bar (0.28 mm) and the tape's full height, with quiet zones. Code 128 packs digits in pairs, so an even number of digits is shortest.
- Wider tape gives more room: 9 mm has 48 dots, 6 mm 32.

## The battery

The PnP runs on a 7.4 V Li-ion pack (two cells, DYMO S0895880) that charges over USB, from a **powered** USB port, with the printer **switched on**. The agent reads its voltage from the printer's status answer (not documented by DYMO: found by reading the answers, so marked *reading to confirm*):

| Pack | A cell | What Maker Connect does |
|---|---|---|
| 7.2 V or more | 3.6 V | Idle, the voltage on the Battery tile |
| under 7.2 V | 3.6 V | "low" on the tile; printing still works |
| under 7.0 V | 3.5 V | **Attention**: "battery too low to print reliably"; labels wait until it is back above 7.2 V |

The website shows it as a **percentage** with a charge icon (the Overview's Battery tile, the machine list), estimated from the voltage with a Li-ion cell's usual curve: an estimate, since a pack on the charger or under load reads off it, and an old one more so. What is known of the printer's status bytes, and what is still to confirm (which bit says it is charging): [docs/integrations.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/integrations.md#dymo-labelmanager-pnp-tried-2026-11-04).

Under load the print head pulls a weak pack below the point where the printer starts over, and a printer starting over feeds tape: that is why labels wait. A pack that stays low on USB, or that DYMO's own software says is *not charging*, is likely worn out (they age, also unused in the printer); the user guide says to take it out when the printer is not used for long.

## How it works

The hub makes the label and the job; the agent prints it. The DYMO's protocol (thermal-label calls it "D1") is small: the tape type, the bytes a column, then one column at a time with its 64 dots. Found on the printer: bit 7 of a column's first byte is the **bottom** of the label as it is read. The details are in [docs/integrations.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/integrations.md#dymo-labelmanager-pnp-tried-2026-11-04).
