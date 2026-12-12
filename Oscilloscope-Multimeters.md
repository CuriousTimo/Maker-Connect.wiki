A ZOYI oscilloscope multimeter on the hub: its multimeter, its scope and its signal generator in the browser, through the agent over USB. The meter must run **OpenOSC**, the open firmware for these meters, not ZOYI's own. What the hub sends, and when, follows [zoyi_gui](https://github.com/fletto2/zoyi_gui) v0.1.21 (MIT), the desktop app made for OpenOSC; the replies are checked against OpenOSC's own SCPI code ([audit](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/openosc.md)).

**Not tried on a real meter yet.** Everything below is built and checked against the firmware's code, but no meter has been connected. There are no screenshots for that reason.

## Supported

| Meter | Firmware | Connection | Status |
|---|---|---|---|
| ZOYI ZT703S | OpenOSC v0.23.20 | USB, through the agent | Audit done, waiting for a meter |
| ZOYI ZT706S | OpenOSC v0.23.20 | USB, through the agent | Audit done, waiting for a meter |
| ZOYI ZT702S | OpenOSC-ZT702S v0.23.20-702s | USB, through the agent | Audit done, waiting for a meter |

The ZT702S has one input: CH2, X-Y, Bode and the generator shapes it lacks are greyed out, with the reason.

## Setting up a meter

1. Put OpenOSC on the meter (for the ZT702S: OpenOSC-ZT702S).
2. On the meter: **Settings → Files & USB → USB Remote** on.
3. Connect its USB port to the computer with the agent. The agent finds it by its USB id (`0483:572A`); there is no port to choose. On Linux the agent's user must be in the group `dialout` (`uucp` on Arch), as zoyi_gui's README says. One meter per agent.
4. On the agent's page, under **ZOYI meter**, **Turn on**, and add it on the hub with the code the agent's page shows (see [The Agent](The-Agent)).

## Its page

- **Multimeter**: the reading, range, hold, relative, statistics, a trend and logging.
- **Generator**.
- **Scope**: the live plot, with run, stop and single; the mouse wheel sets the timebase and dragging a channel's or the trigger's tag sets its offset or level. An **overview strip** shows the whole record with a box for what is in view; drag in the plot or the strip to pan. At 200 ms/div and slower it **rolls**. Measurements and cursors. It follows the meter's swapped channels and its sample reduction.
- **Protocol decoders** on the held record, on the hub: UART, I²C, SPI, CAN, LIN, Modbus, DMX, 1-Wire, IR, MDIO and WS2812.
- **FFT** and **Bode**.
- A **screenshot** of the meter's own screen, **CSV** of a frame or the whole record, and a clean view.
- A **calibration** guide.

## How it fits in

The meter speaks the same protocol as every other device here: part 16 of the [Prusa SDK Extension](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Prusa-SDK-Extension) adds its keys. Work and the last open step (a real meter) are in [#331](https://github.com/CuriousTimo/Maker-Connect/issues/331).
