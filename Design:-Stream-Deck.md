> **Idea, work in progress.** Nothing here is built into Maker Connect yet: the screenshots are a demo with made-up data that talks to no hub. Decisions and the discussion: [#190](https://github.com/CuriousTimo/Maker-Connect/issues/190).

An Elgato Stream Deck beside the machines: small screens as keys, showing what the machines do and letting you act on them where you stand. It would be a device of the agent, like the DYMO printers, plugged into the computer beside it.

![Printers: a key per machine, its state in its own colour, the bottom row for navigation](images/streamdeck-demo-1-printers.png)

## What the demo shows

The demo runs on a Stream Deck Original V2 (15 keys) through **[deckhand](https://github.com/CuriousTimo/deckhand)**, our fork of the Rust crate `elgato-streamdeck` (its example `maker_connect_demo`).

- **The bottom row is always navigation**, on every screen: Back, previous page, **where you are** (the house colour; press it to go home), next page.
- **The top two rows are the content.** A page per group of machines; a key per machine with its name, its value (percent done, or its state), a line under it (time left, "free", "needs a look") and a bar in its state's colour.
- **A machine in error blinks**, the whole key in the fault colour.
- **Press a machine** for its own page: state, done, time left, nozzle and bed; Pause/Resume, and Cancel that asks for a second press.

Overview, AtomX blinking | A machine
---|---
![blink](images/streamdeck-demo-5-printers-blink.png) | ![machine](images/streamdeck-demo-3-mk3s.png)

**Lockers**: the four locks of the [Door Controller](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Door-Controller). Press one to open it: "Opening" (the lock's pulse), the door "Open", then the lock rests 10 s before it can open again.

![lockers](images/streamdeck-demo-6-lockers.png)

## A weigh station at the desk

A DYMO scale, a LabelWriter 450 and the deck side by side. The deck shows only **the spool on the scale**, picked by scanning its QR label or tag (a stock has hundreds of spools; no list on the deck).

- **Scale**: the weight live, "settling" then "steady".
- **The spool**: its colour, material, number, name and brand; the weight last saved and the filament left; **used** since then.
- **Badge**: who is at the desk (an RFID card). **Save** puts the weight in [Materials](Materials) and books the grams used on that person: filament use per member.
- **New spool**: a new roll on the scale, Save adds it with its weight only and prints its **QR label** at once; type and brand are filled in later in Materials.

Spool scanned, steady | Saved: 231 g booked on Timo | A new spool, QR label printing
---|---|---
![weigh](images/streamdeck-demo-7-weigh.png) | ![saved](images/streamdeck-demo-8-weigh-saved.png) | ![new](images/streamdeck-demo-9-new-spool.png)

## House style

The deck is black, so the keys use the dark colours of the [House Style](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-House-Style): every key is a card with the one 45° cut corner top right, status colours are their own and never translucent, the house colour `#93A682` carries dark text.

## Built so far (work in progress)

On the branch `wip/191-192`, not in a release: **the agent drives the deck** (see [The Agent](The-Agent#a-stream-deck-idea-work-in-progress)). It shows the agent's own devices as their cards on the agent's page show them, read only, in this style, with the bottom row as navigation; a card on the agent's page turns it on and off. It does not talk to the hub yet: the groups and pages of machines, the lockers and the weigh station above need the hub and a new part of the agent's protocol (to be written).

## Still open

- How the deck talks to the hub: keys in, what each key shows out (a new part of the agent's protocol).
- **Who presses**: a laser job is started only by a person; a badge at the deck could say who.
- The badge reader and the spool scanner (QR or RFID): which, and on which device.
- Windows and Linux (so far tried on macOS only).
- **A key is not an emergency stop.** Stopping stays the machine's own button.
