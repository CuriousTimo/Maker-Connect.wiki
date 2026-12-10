Small e-paper tags next to your printers show each printer's state: what it is doing, the file and its temperatures. The hub draws the picture and sends it only when the state changes.

| Printing | Idle |
|---|---|
| ![The picture the hub sends to a 1.54" tag while its printer prints: PRINTING in a red band with who started it, the ready time, the file and the temperatures](images/etag-154-printing.png) | ![The same tag when the printer is idle: a black band](images/etag-154-idle.png) |

*The pictures the hub sends to a 1.54" tag, with sample data.*

## What you need

- **Tags** that already run [OpenEPaperLink](https://github.com/OpenEPaperLink/OpenEPaperLink) firmware. Tried: the Hanshow Stellar-MN@ E31HA, 2.13", black and white, and a 1.54" black, white and red tag (200×200). On the 1.54" the state band turns red while a job runs.
- **A radio:** an ESP32-C6-DevKitC-1 with OpenEPaperLink's own prebuilt firmware, `binaries/ESP32-C6/OpenEPaperLink_esp32_C6uart0.bin`. Flash it as OpenEPaperLink's instructions say. The `uart0` build talks over the board's USB-to-UART port: that is the port to plug into the agent's computer.
- **The agent** on that computer (see [The Agent](The-Agent)). Its helper `mc-oepl` comes with it in the release.

## Setting up

1. On the agent's page, **Add device** → **E-paper radio · USB · ESP32-C6**, and choose its serial port when you turn it on.
2. Tags appear by themselves on the hub under **Space → Displays** once they check in through the radio, with their type, size and battery.
3. Per tag, choose which machine it shows. A new tag shows nothing until you do.

## Not yet

- Other tags.
