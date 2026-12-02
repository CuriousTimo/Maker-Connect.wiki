From nothing to a machine on the website: the hub first, then your machines: a Prusa with built-in Connect, machines on USB through the agent, network cameras.

## Finding your way

![The sidebar: pages, your machines live with their state and progress](images/machines.png)

- **The sidebar**, on every page: the pages (Now; Machines and Queue and farm; Files and Materials; Cameras) and your **machines, live**, each with its state. The **＋ next to "Machines"** adds a machine. On a phone the pages are a tab bar at the bottom.
- **Now** is what runs, what needs someone, and what ends next; it also works as a wall screen.
- **⌘K** (Ctrl-K): type part of a name to go to a machine, a file or a page. **`/`** puts the cursor in the page's search.
- Changes are saved in the background: a short message in the corner says so, the page does not reload.

## 1. The hub

One program over a PostgreSQL database, the uploaded files on disk beside it. It runs on your own network: a Raspberry Pi, an old laptop, a NAS.

Download the hub for that computer from the [releases](https://github.com/CuriousTimo/Maker-Connect/releases) (a `hub-v…` release), unpack it, and start it in its folder with the database given as `DATABASE_URL`:

```sh
./maker-connect-hub                            # http://localhost:8460
```

The database (PostgreSQL 17, TimescaleDB's image), its roles and the nightly dumps are in the [README](https://github.com/CuriousTimo/Maker-Connect#try-it); a Raspberry Pi set up that way, step by step: [docs/pi-hub.md](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/pi-hub.md).

**On Proxmox VE:** one line in the Proxmox shell makes a container with the hub and its database in it, and an `update` command: see [Proxmox](Proxmox).

> **First start:** the hub prints a **setup code** in its log. Open it in a browser and make the first account with that code: it runs the server and owns the first space. Others come in by an invite link from the **Space** page, with a role (owner, admin, member, guest).

## 2. Add a machine

![Add machine: a tab per kind (built-in Connect, a machine on USB, a network camera), the settings file for the printer, the code it shows, then who may use it](images/add-machine.png)

Click the **＋ next to "Machines"**. It asks what you are adding:

- **A printer with built-in Connect** (a Prusa MINI on Buddy 8.0.2): the page gives a settings file with this hub's address for the printer's USB stick. The printer shows a **code** on its screen; enter it on the page.
- **A Prusa printer running PrusaLink** (MK2.5, MK2.5S, MK3, MK3S): give PrusaLink this hub's address as its Connect. Its own **connect** button then opens the hub's Add machine page with the printer's code filled in. The hub sends it files into PrusaLink's own storage (its folder, then *SD Card*); **Home** is PrusaLink's own `G28 X Y Z`; **Mesh bed leveling** sends `G28 W` and `G80`, as Prusa's own start G-code, and the mesh PrusaLink reports is drawn. Its **Machine** tab says *PrusaLink (Prusa Connect)*.
- **A machine on USB**: the page offers the agent for the computer the machine is plugged into. Start it there, open its page (`http://<that computer>:8470`), give it the hub's address and switch on the device that is plugged in: a DYMO LabelManager PnP, a LabelWriter 450, or a Marlin printer with its serial port. It shows a **code**; enter it on the hub's page. See [The Agent](The-Agent).
- **A network camera**: added under **Space → Cameras**, no code ([Cameras](Cameras)).
- **A USB webcam**: on the agent's **Cameras** tab, switched on with a code like a machine on USB; the webcam then appears under **Space → Cameras** ([Cameras](Cameras)).

Then say who may use it, in **Space → Permissions**.

A device that registered but waits for a space (a stray code) can be removed on **Instance** with **Forget**; when it registers again it gets a new code.

## 3. A machine's page

![A printer's page: the head with its chips, and the tabs](images/printer-control.png)

Laid out after Prusa Connect: a head with the machine's state and live chips (nozzle, bed, speed, flow) and **Set ready**, then the tabs:

- **Now**: what it does, the print with its progress, pause and stop.
- **Queue**: what waits for it, next first. It starts by itself once the bed is clear.
- **Controls**: moves, heating, speed and flow, and **Bed level** for a printer that measures its bed.
- **Files**: what is on the machine's own storage.
- **Cameras**: the cameras linked to it.
- **Machine**: its name, profile, how it connects.
- **History**: what ran on it, and its temperatures over time.
- **Advanced**: the terminal.

A label printer has its label editor instead; see [Label Printers](Label-Printers).

## Running a space

- **A finished print on the bed**: the printer shows *Cooling* until its bed is cool, then *Take the print*; the next job waits until someone presses **Set ready**.
- **A stopped or failed print**: the queue waits until someone says the bed is clear.
- **The spool loaded** in a machine (from [Materials](Materials)) is on its page.

## Keeping it up to date

**About** (the menu at your name) says which release the hub is, what it runs on, and whether a newer one is out; who runs the server updates it there. The hub checks every release against Maker Connect's signature and goes back by itself if a new build does not work: see [Updates](Updates).

## Next

- Choose the machine's **profile** on its **Machine** tab: see [Machine Profiles](Machine-Profiles).
- For a label printer, say which **tape** (or, for the LabelWriter 450, which roll) is loaded: see [Label Printers](Label-Printers).
- Keep track of filament and tapes: see [Materials](Materials).
