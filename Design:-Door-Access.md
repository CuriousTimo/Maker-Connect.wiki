> For makerspaces, in short and with how far each part is: **[maker-connect.xyz/makerspaces](https://maker-connect.xyz/makerspaces/)**.

> **2026-11-27, superseded in part:** door rights are no longer apart from machine permissions, and there is no separate Access tab. See [Devices and Rights](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Devices-and-Rights): groups hold machines and locks, with time windows, opening hours and closed days; the door controller is a device under Space → Devices.

**Status:** the lockers are built (2026-11-27, issue #123): each lock named on the door controller's page under Space → Devices, who may open it through the groups, Open from the hub, and a Door log. RFID badges and building doors are not built.

Access means **getting in**: doors with locks, door sensors, RFID badges. It is separate from machine **permissions** (who may use which machine). They look alike, a person × a thing × a time, but serve different purposes: being in the building is not the same as being allowed on the laser.

> **2026-11-19:** the hardware gets our own firmware, not ESPHome or Tasmota: see [Door Controller](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Door-Controller).

## The plan: Home Assistant does the hardware

At first, Home Assistant handles the hardware:
- the RFID readers (ESPHome with a PN532 or RC522, or a ready-made reader)
- the door sensors (`binary_sensor.*`)
- the locks (`lock.*`)

Maker Connect decides **who may open which door, and when**.

1. **Scan.** Someone holds their badge to the reader at the door.
2. **Home Assistant asks.** An automation calls Maker Connect: may tag `04:A3:5F:1C` open the front door now?
3. **Maker Connect answers** from the badge, the person, their role and the door's times. Yes or no, with a reason, and it writes the door log.
4. **The lock opens.** Home Assistant unlocks the door. The door sensor reports when it is closed again.

When the server cannot be reached, Home Assistant goes on with the last list of allowed tags it got. The doors keep working; only new changes wait.

## What the Access tab will hold

- **Home Assistant:** the connection, its address and a long-lived access token.
- **Doors:** per door, its lock and sensor entities, its state now, and when it may be opened.
- **Badges:** an RFID tag per person. Hold a new one to a reader to add it. Block a lost one at once.
- **Who may open which door:** per door, a role (members and up), or a group of people, at set times.
- **Door log:** who opened which door when, and who was refused (also unknown badges).

## Open questions

- Groups of people for doors: their own groups, or shared with machine groups? They are kept apart for now.
- Opening hours per door, or per role? Holidays?
- Later, without Home Assistant: an ESP32 reader that asks Maker Connect directly.
- A badge for machines too: tap to start a job, or to unlock a laser's power. That would join access and permissions at the machine.

Related: [Multi-Tenant Hub](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Multi-Tenant-Hub) (roles, machine permissions), [Roadmap](Roadmap).
