A battery cell tester on the hub: every slot live, next to your other machines. The first one is the **MegaCell Charger**, on the agent over your network. The driver is a port of [megacnc](https://github.com/alex3dbros/megacnc) (GPL-3.0), MegaCell's own management software: the same requests, the same pace. The design is meant for other multi-slot testers too, not only this one.

A capacity test is started and stopped per slot from the hub ([#295](https://github.com/CuriousTimo/Maker-Connect/issues/295)); the hub follows every slot, keeps every **measurement** with its report, and exports it as **Battery Data Format** ([#296](https://github.com/CuriousTimo/Maker-Connect/issues/296)).

![The MegaCell Charger's page: 16 slots with their state, voltage, current, capacity, ESR, temperature, runtime and cycles; slot 1 charging, with its graphs of voltage, current and temperature](images/cell-tester.png)

## Supported

| Tester | Connection | Reference | Status |
|---|---|---|---|
| MegaCell Charger, firmware MCCReg V1.0.2 | the charger's HTTP API on the LAN, through the agent | megacnc `1d4ea31` | **Tried** on the real charger |
| Other MegaCell firmware (such as 1.1.0, MCCPro) | | megacnc's API notes are for 1.1.0 | Not tried; some of 1.1.0's API is not on 1.0.2 |

## Setting up a MegaCell Charger

1. Put the charger on your network (its Wi-Fi), and note its IP address.
2. On the agent's page, under **MegaCell Charger**, give that IP address, then **Turn on** (see [The Agent](The-Agent)). The agent must be on the same network as the charger; it is the agent that connects out to the hub.
3. Add it on the hub with the code the agent's page shows.

## Its page

Every 5 seconds, as megacnc does, the agent reads all 16 slots. For each slot:

- its **state**, as the charger names it, with counts at the top (how many are charging, done, empty and so on);
- **voltage**, **current**, **charge and discharge capacity** (mAh), **ESR** (shown in mΩ), **temperature** as the charger sends it, **runtime** and **cycles**;
- a **graph** of voltage, current and temperature, each on its own scale, over the slot's whole running measurement (see below), not only since the page opened.

On firmware 1.0.2 the runtime counts in seconds, though megacnc's notes for 1.1.0 say hours. The page shows it as hours, minutes and seconds.

## Measurements and reports

The hub keeps a slot's readings as one **measurement**: it starts when the current passes 50 mA and ends when the cell is taken out ("Not Inserted"), as megacnc does. Readings are only written while a measurement runs, every 5 seconds, each value as the charger sends it. Nothing is thrown away after a while.

Each measurement has its own **report**:

- the cell as its title, with Done or Running;
- tiles for the discharge capacity, the ESR (DC), the charge capacity and the duration;
- one graph with voltage, current and temperature in bands over one time axis, charging and discharging shaded, and the values under the pointer;
- the phases, with their start and length;
- a field for the cell's ID. An ID already on the cell, such as an old sticker, can be used.

It fits a phone without scrolling sideways.

An example: cell 0707, rated 1108 mAh on its sticker, through a capacity test (mCap) on 2026-11-29: charged 531 mAh, ESR 0.66 Ω, then **960 mAh** discharged at about 840 mA, then stored.

## Stickers and receipts

From a measurement's report, or with the tick boxes on the cell tester's page, a tested cell gets:

- a **receipt** on the Star TSP143IIILAN, as long as its content;
- or a **sticker** of 25 × 13 mm, two side by side on the LabelWriter 320's `S0722530` roll.

Both carry a QR code that opens the cell's report ([#329](https://github.com/CuriousTimo/Maker-Connect/issues/329)). The receipt is tried on the Star; the sticker is not yet printed on a 320.

## Export: Battery Data Format

A measurement downloads as **[Battery Data Format](https://github.com/battery-data-alliance/battery-data-format)** (BDF, Apache-2.0, at `354d2e5`), an open standard for battery test data, so it opens in other battery tools:

- `MakerConnect__<cell>__YYYYMMDD_<nr>.bdf.csv`, named as BDF's README says. "MakerConnect" as the institution code is our choice; BDF does not set one.
- Columns with BDF's preferred labels: Test Time, Unix Time, Voltage, Current, Step Type (the charger's state as sent), Schedule Charging and Discharging Capacity (as the charger sends them: it starts them at 0 with each new action, which BDF allows), DC Internal Resistance, Surface Temperature and Cycle Count. The hub calculates nothing itself.
- Beside it, `<name>.bdf.metadata.json`: the cell's serial number, the slot as the channel, the charger as the equipment, the same file BDF's own library writes.
- The extension is `.bdf.csv`: BDF's own library, batterydf 0.2.0, saves and recognises only that.
- Checked with BDF's own validator (batterydf 0.2.0, `bdf validate`) on a real capacity test, in CI; BDF's `bdf.read` reads both files back.

TmP is the cell's temperature (owner); it is not accurate yet, so it is exported as Surface Temperature as sent, and calibration is still to come.

## Not yet

- Charge, discharge, store and ESR started from the hub.
- A cell as its own record (BattINFO).
- Calibration of the temperature.
- Only tried with 18650 cells so far.

## How it fits in

The tester speaks the same protocol as every other device here: part 12 of the [Prusa SDK Extension](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Prusa-SDK-Extension), a generic multi-slot cell tester with the MegaCell Charger as the first one.
