Label printers are a real maker tool, and almost always awkward because of their software. Maker Connect drives them itself: no vendor software, no driver. Each printer follows one reference, and the agent's port is checked against it.

## Supported

| Printer | Connection | Reference | Status |
|---|---|---|---|
| DYMO LabelManager PnP (tape) | USB, through the agent | labelle | **Tried** on a Raspberry Pi, 12 mm tape |
| DYMO LabelWriter 450 (die-cut labels) | USB, through the agent | DYMO's CUPS driver 1.4.0 with `lw450.ppd` (DYMO Connect 1.6.4.18); the rolls from DYMO Connect's catalogue | **Tried** on the real printer |
| DYMO LabelWriter 320 (die-cut labels) | USB, through the agent | DYMO's CUPS driver 1.4.0 with `lw320.ppd` (DYMO Connect 1.6.4.18); the rolls from DYMO Connect's catalogue, as the 450's | **Tried** on the real printer |
| DYMO LabelWriter 400 (die-cut labels) | USB, through the agent | DYMO's CUPS driver 1.4.0 with `lw400.ppd` (DYMO Connect 1.6.4.18); the rolls from DYMO Connect's catalogue, as the 450's | **Not tried** on a printer yet: checked against DYMO's own driver only ([audit](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/dymo-labelwriter-400.md)) |
| DYMO LabelWriter 330, 330 Turbo, 400 Turbo, 450 Turbo, 450 DUO, DUO, 300, 310, 315, SE450, 4XL, Twin Turbo, 450 Twin Turbo | USB, through the agent | DYMO's CUPS driver 1.4.0 with each model's own PPD | **Not tried** on a printer yet: checked against DYMO's own driver. Chosen on the agent with [#220](https://github.com/CuriousTimo/Maker-Connect/issues/220) |
| DYMO LabelWriter 550, 5XL, Wireless | | | Only if hardware is donated ([#231](https://github.com/CuriousTimo/Maker-Connect/issues/231)) |
| Brother QL-580N (endless labels) | Network, through the agent | [brother_ql](https://github.com/pklaus/brother_ql) | **Tried** on the real printer: text in any size, upright or turned, left, centred or right, plus QR codes and barcodes |
| Brother QL-1060N | Network, through the agent | [brother_ql](https://github.com/pklaus/brother_ql) | **Tried** on the real printer ([audit](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/brother-ql.md)) |
| Brother PT; other DYMO families | | | Next: from [thermal-label](https://thermal-label.github.io/)'s protocol notes |

## Setting up a DYMO LabelManager PnP

1. Plug it in on the computer with the agent, switch it on. It shows up as a small USB stick ("LM PNP", DYMO's software for Windows): leave that alone, nothing needs installing or switching.
2. On the agent's page, switch on the **DYMO LabelManager PnP** (see [The Agent](The-Agent)). It finds the printer on USB by itself.
3. Add it on the hub with the code the agent's page shows.
4. On its **Label** tab, under **Tape loaded**, choose the cassette that is in: its article number is on the cassette (`45013` is 12 mm black on white). The printer only tells whether a cassette is in, not which.

![A label printer's Overview: cassette, tape with its article number, battery and job](images/label-overview.png)

The PnP has a battery and switches itself off after a while; it then shows as Disconnected and comes back when switched on. A battery that was flat for long may need some time on USB first.

## Setting up a DYMO LabelWriter 450

1. Plug it in on the computer with the agent, and switch it on. No driver is needed.
2. On the agent's page, switch on the **DYMO LabelWriter 450** (see [The Agent](The-Agent)).
3. On Linux the agent needs access to the USB device, so a udev rule is needed, once ([The Agent](The-Agent#on-a-raspberry-pi)). Without it the agent cannot open the printer.
4. Add it on the hub with the code the agent's page shows.
5. It has its own **Label** page. Under the roll loaded, choose your roll from DYMO Connect's 57 rolls, by the number on the box (for example `S0722530`, which holds two labels side by side). The label is drawn at that roll's size.

Labels print on the real printer.

## Setting up a DYMO LabelWriter 320

The same steps as for the 450, with two differences:

- On the agent's page, switch on the **DYMO LabelWriter 320**.
- DYMO Connect itself does not list the 320, but its catalogue's rolls are all label sizes of the 320's PPD (`lw320.ppd`). So the 320 has the same 57 rolls as the 450, by the number on the box: `S0722530` (sold as 11353) holds two labels side by side.

If the print sits to one side, move it with the shift controls on the Label page. They are kept per printer and roll.

On every LabelWriter, the **Turn** starts where DYMO Connect has it for the roll (`DefaultOrientation` in its catalogue): turned 90° for most rolls, upright for square and small ones such as `30332 1 in x 1 in`. A turn you choose is kept per printer and roll.

## Setting up a DYMO LabelWriter 400

The same steps as for the 450, with one difference: on the agent's page, switch on the **DYMO LabelWriter 400**. Its rolls are DYMO Connect's, the same as the 450's, on the 400's own label sizes (for example `30321 Large Address`).

Not tried on a printer yet. If you have a 400 and it works or does not, please say so in [#230](https://github.com/CuriousTimo/Maker-Connect/issues/230).

## The label editor

![The Label tab: text, font, a QR code, and the preview of the dots that will burn on 12 mm tape](images/label.png)

The **Label** tab draws the label as SVG at the tape's size, and the preview shows the **dots that will burn**, in the tape's own colours: what you see is what prints.

- **Text**: up to three lines, filling the tape's height (or less with *Size*); a font (sans, serif, mono, narrow) and bold or regular.
- **Frame** and **Inverted** (white on a burned background).
- **Code**: a **QR code**, **Code 128** or **EAN-13**, before the text. *What it encodes* defaults to the text.
- **Drawing**: an SVG (or PNG) placed before the text at the tape's height.
- **Print** sends the label as a PNG, one pixel a dot. A label is printed once and done: it is not kept in **Files**, and the hub removes its picture when the job ends. Saved templates may come later as their own feature.

### Codes that scan

On 12 mm tape there are 64 dots across (180 dpi), so codes are drawn on whole dots, never in between:

- A **QR code** gets as many dots a module as fit: two for up to 29 modules (QR version 3: about 50 characters), then one, with a warning that it may not scan. Short codes (an id, not a long URL) scan best.
- A **barcode** gets two dots a bar (0.28 mm) and the tape's full height, with quiet zones. Code 128 packs digits in pairs, so an even number of digits is shortest.
- Wider tape gives more room: 9 mm has 48 dots, 6 mm 32.

## The battery

The PnP runs on a Li-ion pack (DYMO S0895880) that charges over USB, from a **powered** USB port, with the printer **switched on**. After a label, the printer answers with a few status bytes: the hub shows byte 3 as the battery's **percentage** when it is at most 100, and the cassette as in when bit `0x40` of byte 0 is set. That is what the owner saw on their own PnP (2026-11-16); DYMO does not document these bytes, so it is a reading, not a promise. The first eight bytes are shown as they came, in hex. The hub does not hold labels back for a low battery.

A pack that stays low on USB is likely worn out (they age, also unused in the printer); the user guide says to take it out when the printer is not used for long.

## How it works

The hub makes the label and the job; the agent prints it. The DYMO's protocol (thermal-label calls it "D1") is small: the tape type, the bytes a column, then one column at a time with its 64 dots. Found on the printer: bit 7 of a column's first byte is the **bottom** of the label as it is read. The details are in [docs/integrations.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/integrations.md#dymo-labelmanager-pnp-tried-2026-11-04).
