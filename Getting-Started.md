From nothing to a machine on the website: the hub first, a virtual machine to try, then a real machine through an agent.

## Finding your way

![The sidebar: pages, your machines live with their state and progress, the counts at the top](images/machines.png)

- **The sidebar**, on every page: the pages (Machines, Files, Materials, Downloads), and your **machines, live**: a dot for their state (green idle or busy, amber attention, red error, grey offline), a stripe for their kind (green printer, orange laser, purple label printer), the progress of a print. The **＋ next to "Machines"** adds a machine. On a phone the pages are a tab bar at the bottom.
- **At the top**: how many machines, online, busy, and needing attention; the dot says the page is live.
- **The Machines page** lists them by kind, in the same columns: name and model, what each does now (its job, temperatures, the head, the tape and battery), how it connects and its firmware, when it was last seen, its state.
- **Prepare**, in the top menu after Files: the tools that make the work. Today that is **Laser design** (see [Lasers](Lasers)), shown to members who may use a laser.
- **⌘K** (Ctrl-K): type part of a name to go to a machine, a file or a page, or to add a machine. **`/`** puts the cursor in the page's search.
- Changes are saved in the background: a short message in the corner says so, the page does not reload.

## 1. The hub

One program, one SQLite file, the uploaded files beside it (with [Hub Core v2](Design:-Hub-Core-v2) the store moves to PostgreSQL). It runs on your own network: a Pi, an old laptop, a NAS, your own machine to start with.

The easiest way: download the hub for that computer from the [releases](https://github.com/CuriousTimo/Maker-Connect/releases) (a `hub-v…` release), unpack it, and start it in its folder:

```sh
./maker-connect-hub                            # http://localhost:8460
```

Or from the source:

```sh
git clone https://github.com/CuriousTimo/Maker-Connect.git
cd Maker-Connect
cargo run --release -p maker-connect-hub      # http://localhost:8460
```

Options: `--listen 0.0.0.0:8460` (the default: reachable from the network) and `--db maker-connect.db`. Beside the database it keeps `maker-connect-files/` (uploads) and `maker-connect-downloads/` (what the Downloads page offers).

> **First start:** the hub prints a **setup code** in its log. Open it in a browser and make the first account with that code: it runs the server and owns the first space. Others come in by an invite link from the **Space** page, with a role (owner, admin, member, guest); machines such as a laser can need permission from an admin.

## 2. A virtual machine

![The Add machine dialog: a code from an agent or a Prusa, or a virtual machine](images/add-machine.png)

Click the **＋ next to "Machines"** in the sidebar (or press **⌘K** and choose *Add a machine*), then **A virtual one**, and pick a printer, a laser or a label printer. It is simulated in the hub: a printer homes, heats, measures its bed and plays files (ten times faster than real); a laser runs on LaserFoundry's simulated GRBL; a label printer "prints" at a real one's pace. Drop a file on the **Files** page and print it: [examples/laser](https://github.com/CuriousTimo/Maker-Connect/tree/main/examples/laser) has two for a laser.

## 3. A real machine, through an agent

The agent runs on the computer the machine is plugged into (USB), and reports to the hub.

![The Downloads page: the agent for macOS and Windows, its version and build, and the command to start it against this hub](images/downloads.png)

1. On that computer, open the hub's **Downloads** page (`http://<hub address>:8460/downloads`) and download the agent for its system. To fill that page, run `scripts/build-downloads.sh` on the hub's computer once (see [The Agent](The-Agent#building-it)).
2. Start it once with its options, and `--save` to keep them. Say what the machine is: `--kind` and `--mode` are both required, there is no default. The Downloads page shows the command, with this hub's address already in it:

   ```powershell
   .\maker-connect-agent-windows-x86_64.exe run --hub http://192.168.1.20:8460 --name "Dymo" --kind label --mode dymo-pnp --save
   ```

3. It shows a **code**. On the website: the **＋ next to "Machines"** in the sidebar, enter the code. The machine appears and reports live.
4. From then on `run` (or on Windows a double-click on the agent) is enough.

Use `localhost` only on the hub's own computer: from another computer, use the hub's network address.

| Machine | Options |
|---|---|
| A printer on Marlin, on USB | `--kind fdm --mode marlin --port COM3` (or `--port /dev/ttyACM0`); it prints files from the Files page |
| A GRBL laser on USB | `--kind laser --mode grbl --port ...` |
| A DYMO LabelManager PnP (tape) | `--kind label --mode dymo-pnp` |
| A DYMO LabelWriter 450 (labels) | `--kind label --mode labelwriter-450` |
| A DYMO scale | `--kind scale --mode dymo-scale` |
| A USB webcam | `--mode cameras --camera <index>`; only a test page so far |

The agent does not recognise machines: you say what is on the port with `--mode`. Each mode follows one reference (OctoPrint's serial layer for Marlin, LaserFoundry for GRBL, labelle for the PnP, DYMO's own driver for the 450), and each is checked against it: see [The Agent](The-Agent). A Prusa MK3 (`--mode prusa`) has no port in the current agent yet; it is planned.

**Network cameras** (RTSP, ONVIF) need no agent: add them under **Space → Cameras**, and they show live. A camera can be linked to a machine, on that machine's **Camera** tab.

`maker-connect-agent ports` lists the serial ports.

## 4. A Prusa MINI, without an agent

Its firmware speaks Prusa Connect, and the hub speaks the printer side of it. Point the MINI's Connect settings at your hub with a settings file on its USB stick: see [the printer side of Prusa Connect](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/prusa-connect-protocol.md). It shows a code on its screen; enter that with the **＋ next to "Machines"** in the sidebar.

A machine's page has the same tabs for every kind: **Overview**, its own work tab (**Control** for a printer or laser, **Label** for a label printer), and **Settings**; a printer also has Terminal, Telemetry and Bed level, a laser Terminal and Telemetry. A laser's Control has a jog pad, the origin and the loaded job to frame and start: see [Lasers](Lasers).

**Adding a machine** asks first how it connects: **a printer on Klipper** (its Moonraker connects by itself: see [Klipper](Klipper)), **a Prusa with built-in Connect** (the settings file for its USB stick, filled in, then its code), **a machine on USB** (the agent, then its code), or **a virtual one** (the picker, filtered by kind and by firmware). *Enter the code* goes straight to the code.

A printer's **Nozzle** and **Bed** tiles show the temperature, what it heats to (*target 215 °C*, *▲ heating to 60 °C*, *target off*), and a flame beside the name: filled while the heater has power, outlined while it has none, absent when the printer does not tell (a MINI over Prusa Connect). Under **Control → Heat**, besides the preheat buttons, type your own nozzle or bed temperature and press **Set** (or Enter): up to the profile's maximum, 0 switches it off.

![A printer's Control tab: the bed with the head where it is, the job with its progress, pause and stop, and moves](images/printer-control.png)

## Running a space

- **The spool loaded** in a machine (from [Materials](Materials)) is on its card and its Overview: `S-0007 · Galaxy Black · 412 g left`.
- **A finished print on the bed**: the printer shows *Cooling* until its bed is at 30 °C, then *Take the print*; the next job waits until someone presses **Print taken**.
- **Out of use**: under **Settings → In use**, with why ("nozzle clogged, waiting for a part"). It takes no jobs; commands still reach it, to mend it.
- **Speed and flow**: under **Control**, a percentage each (`M220`, `M221`).

## Keeping it up to date

**About** (the menu at your name) says which release the hub is, what it runs on, and whether a newer one is out; who runs the server updates it there. Agents are updated from the hub. Both check every release against Maker Connect's signature and go back by themselves if a new build does not work: see [Updates](Updates).

## Next

- Choose the machine's **profile** under its Settings: see [Machine Profiles](Machine-Profiles).
- For a label printer, say which **tape** (or, for the LabelWriter 450, which roll) is loaded: see [Label Printers](Label-Printers).
- For a laser: the jog pad, the origin, loading, framing and starting a job: see [Lasers](Lasers).
- Keep track of filament and tapes: see [Materials](Materials).
