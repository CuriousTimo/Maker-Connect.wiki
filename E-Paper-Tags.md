Small e-paper tags next to your printers show each printer's state: what it is doing, the file and its temperatures. The hub draws the picture and sends it only when the state changes.

## What you need

- **Tags:** the Hanshow Stellar-MN@ E31HA, 2.13", black and white, with [OpenEPaperLink](https://github.com/OpenEPaperLink/OpenEPaperLink)'s firmware. Tried with two of them.
- **A radio:** an ESP32-C6 running OpenEPaperLink's own radio firmware, plugged into the computer with the agent over USB.
- **The agent** on that computer (see [The Agent](The-Agent)).

## Setting up

Which printer a tag shows is chosen per tag on the hub, under **Space → Displays**.

## Not yet

- Other tags, such as the 1.54" black/white/red ones.
