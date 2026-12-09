> **Status:** designs, 2026-12-09. The cell sticker and receipt are built in [#329](https://github.com/CuriousTimo/Maker-Connect/pull/329) (not merged yet). The material labels are design only: [#330](https://github.com/CuriousTimo/Maker-Connect/issues/330). The e-paper tags are mockups for [#316](https://github.com/CuriousTimo/Maker-Connect/issues/316).

What Maker Connect prints or shows about a thing, on the thing itself: a cell, a spool, a machine, a locker. Black and white throughout, red only where a tag has it and something asks for attention.

## A cell: sticker and receipt

Printed from a MegaCell measurement: on the report one cell, on the MegaCell's page several picked at once.

![Two 13×25 mm cell stickers on one page of the LabelWriter 320: Maker Connect mark, cell 0707, 1407 mAh, 370 mΩ, 2026-12-04, QR code](images/cell-sticker-13x25.png)

**Sticker**, LabelWriter 320, S0722530 (`w72h72.2`, "30333 1/2 in x 1 in (2 up)"): two stickers of 13×25 mm per page, two cells per page. Cell ID, discharge capacity, ESR, date, and a QR code to the measurement.

![Receipt on the Star TSP143: logo, cell 0707, 1407 mAh at 910 mA, charge, ESR, start and stored voltage, cycles, temperatures, duration, a voltage graph, the phases, and a QR code to the full report](images/cell-receipt.png)

**Receipt**, Star TSP143, 80 mm roll (72 mm printed): the whole measurement, with the voltage over time (discharge hatched, charge dotted) and every phase. Measurement 3, real data.

## A material: label from OpenPrintTag

![Material label 89×36 mm: PETG GRAPHITE by Devil Design](images/material-label-89x36.png)

**LabelWriter 450**, Large Address 89×36 mm. No location on the label.

![Two 13×25 mm material stickers: PETG #1 and #2](images/material-label-13x25.png)

**LabelWriter 320**, the same two-up 13×25 mm roll as the cells: a sticker per spool. Real data from the OpenPrintTag database; the QR codes in these pictures are placeholder patterns.

## A machine or locker: e-paper tags

OpenEPaperLink tags (#316): 1.54" white/black/red (200×200) and 2.13" black/white (250×122). The pictures are at twice the tag's pixels.

| | | |
|---|---|---|
| ![Prusa MINI, idle, nozzle 11 °C, bed 10 °C, firmware 8.0.2](images/etag-idle.png) | ![Printing, 62 %, 1 h 14 m left, by member, file, temperatures, PETG, ready at 16:06](images/etag-printing.png) | ![Attention: Filament runout, by member, the printer's own message, paused at 48 %](images/etag-error.png) |
| **Idle.** Real values from the hub. | **Printing.** Example. | **Attention.** Example; the text under it is the printer's own message. |
| ![Locker 12, in use, member, until date](images/etag-locker.png) | ![Locker 13, free](images/etag-locker-free.png) | |
| **Locker in use.** | **Locker free.** | |

| | |
|---|---|
| ![Prusa i3 MK3S printing 62 %, 1 h 14 m left, by member](images/etag-wide.png) | ![Ortur Laser Master 2 Pro S2 burning 37 %, 12 m left, by member](images/etag-laser.png) |
| **Printer, 2.13".** Example. | **Laser, 2.13".** Example. |
| ![MegaCell: 16 slots with voltage or capacity and state](images/etag-cells.png) | |
| **MegaCell, 16 slots.** Example. | |

- **Who:** a print or laser job shows who started it (`jobs.by_user`); older jobs have none. Whether a name may be on a tag in the room is the space's choice.
- **Red** only for printing, attention and in use. The 2.13" tags have no red.
- **Times, not countdowns:** a tag shows a new image only when it checks in next. Without an instruction that is every 40 seconds (`powermgt.h:28` in OpenEPaperLink's tag firmware: `#define INTERVAL_BASE 40 // interval (in seconds) (when 1 packet is sent/received) for target current (7.2µA)`), so "ready at 16:06" and "updated 14:52" stay true where "1 h 14 m left" lags.
- Values in [brackets] are things not known yet.
