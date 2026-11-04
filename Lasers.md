Lasers on GRBL (an Ortur Laser Master, most diode lasers) are driven through the agent with [LaserFoundry](https://github.com/Stitchwright/laserfoundry)'s device crate: the same code moves the cloud's virtual lasers, so everything here can be tried without one.

![A laser's Control tab: the work area with the head, the jog pad, the step and speed, the origin buttons](images/laser-control.png)

## Setting one up

1. Plug the laser into the computer with the agent (USB), and switch it on.
2. Run the agent with `--kind laser --port <its serial port>` (`maker-connect-agent ports` lists them; see [Getting Started](Getting-Started)). GRBL is recognised by its greeting.
3. Add it with its code, and choose its profile under **Settings** if it was not recognised: the profile gives the work area.

Or try one first: **＋** next to "Machines", **A virtual one**, *Ortur Laser Master 2 Pro S2*. It runs on LaserFoundry's simulated GRBL.

## The Control tab

**Work area**: the head where the laser says it is, live, on the work area of its profile.

**Move**, the jog pad:

- Eight directions round **⌂ Home** (`$H`). Up is the back of the machine (Y+), right is X+.
- **The step**: 0.1, 1, 10 or 50 mm a press. **The speed**: slow (600 mm/min), medium, normal, fast (6000).
- **The arrow keys** move it too, once the pad has been clicked; **Home** homes. A move goes when the one before it has been sent, so holding a key does not pile them up.
- Every move is GRBL's own jog (`$J=`): the laser stays off, and GRBL checks it against the travel.

**Origin**: where a job starts from.

- Move the head to the corner of what you work on, then **Set origin here** (`G92 X0 Y0`): that point is X0 Y0 for the jobs after it.
- **Go to origin** brings the head back to it, with the laser off.
- GRBL forgets the origin when it restarts: after switching it off, an alarm, or **Stop** (a stop is a soft reset). Set it again then.

**Machine**: **Unlock** after an alarm (`$X`), **Laser off** (`M5`).

Commands are sent one at a time; each shows below how it went, and the **Terminal** tab shows every line and GRBL's answers.

## Jobs

1. Make the G-code in your laser software ([LaserFoundry](https://github.com/Stitchwright/laserfoundry), LightBurn, LaserGRBL…), for GRBL, in mm. [examples/laser](https://github.com/CuriousTimo/Maker-Connect/tree/main/examples/laser) has two to start with.
2. Drop it on the **Files** page. The cloud reads where its moves go and how much power it asks.
3. **Frame** runs its outline with the laser off: see where it will burn.
4. **Print** it on the laser. Before it starts, the cloud checks the controller's settings (read with `$$` when it connects): laser mode on (`$32=1`), the file inside the travel (`$130`–`$132`), and warns when its power does not fit full power (`$30`).
5. While it runs: progress and time left, **Pause** (feed hold), **Resume**, **Stop** (a soft reset: the laser off at once).
6. A job that stopped half-way says where it can **start again**: a few lines before where it stopped, with the head brought there with the beam off first.

## Safety

A laser can start a fire and hurt eyes. Frame a job and start at low power; wear the glasses that go with it; stay with it while it runs. The jog pad keeps the beam off, but it moves a real head: home first, and keep hands out of the work area.

## Without a profile, and its watts

A GRBL controller keeps its settings itself: `$130` and `$131` are its travel, `$30` full power, `$32` laser mode. A laser without a profile takes its **work area from its controller**, so its Control draws it and files are checked against it; `$I`'s build info gives its name where the maker put one in, and a profile whose name matches is chosen by itself.

The controller does not know the **module's watts** (S1000 is full power, whether 5 W or 20 W): set them under **Settings → Laser module**. Empty uses the profile's.

Profiles by hand, from the makers' published specs (values marked `# check` until confirmed on a machine): Ortur Laser Master 2 Pro S2 and Laser Master 3, Creality Falcon2 22W, Sculpfun S30 Pro and S30 Pro Max, Atomstack X20 Pro and S20 Pro, Longer Ray5 10W and 20W, Two Trees TS2. There is no open list of lasers as there is of printers: LightBurn's is its own, and FluidNC's configs describe boards.

## Not yet

Tried against LaserFoundry's simulated GRBL, not yet on a real laser: the Ortur is the first. The origin is not yet drawn on the work area, and the position shown is the machine's, not the job's.
