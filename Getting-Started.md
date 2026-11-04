From nothing to a machine on the website: the cloud first, a virtual machine to try, then a real machine through an agent.

## 1. The cloud

One program, one SQLite file, the uploaded files beside it. On the computer that will host it (a Pi, an old laptop, a NAS, your own machine to start with):

```sh
git clone https://github.com/CuriousTimo/Maker-Connect.git
cd Maker-Connect
cargo run --release -p maker-connect-cloud      # http://localhost:8460
```

Options: `--listen 0.0.0.0:8460` (the default: reachable from the network) and `--db maker-connect.db`. Beside the database it keeps `maker-connect-files/` (uploads) and `maker-connect-downloads/` (what the Downloads page offers).

> **No login yet.** Anyone who reaches the cloud can move your machines. Run it where only you can reach it.

## 2. A virtual machine

![The Add machine dialog: a code from an agent or a Prusa, or a virtual machine](images/add-machine.png)

**Add machine → A virtual one**, and pick a printer, a laser or a label printer. It is simulated in the cloud: a printer homes, heats, measures its bed and plays files (ten times faster than real); a laser runs on LaserFoundry's simulated GRBL; a label printer "prints" at a real one's pace. Drop a file on the **Files** page and print it: [examples/laser](https://github.com/CuriousTimo/Maker-Connect/tree/main/examples/laser) has two for a laser.

## 3. A real machine, through an agent

The agent runs on the computer the machine is plugged into (USB), and reports to the cloud.

![The Downloads page: the agent for macOS and Windows, its version and build, and the command to start it against this cloud](images/downloads.png)

1. On that computer, open the cloud's **Downloads** page (`http://<cloud address>:8460/downloads`) and download the agent for its system. To fill that page, run `scripts/build-downloads.sh` on the cloud's computer once (see [The Agent](The-Agent#building-it)).
2. Start it once with its options, and `--save` to keep them. The Downloads page shows the command, with this cloud's address already in it:

   ```powershell
   .\maker-connect-agent-windows-x86_64.exe run --cloud http://192.168.1.20:8460 --name "Dymo" --kind label --save
   ```

3. It shows a **code**. On the website: **Add machine**, enter the code. The machine appears and reports live.
4. From then on `run` (or on Windows a double-click on the agent) is enough.

Use `localhost` only on the cloud's own computer: from another computer, use the cloud's network address.

| Machine | Options |
|---|---|
| A printer on USB (Marlin, Prusa 8-bit) | `--port COM3` or `--port /dev/ttyACM0` |
| A GRBL laser on USB | `--kind laser --port ...` (GRBL is recognised by its greeting) |
| A DYMO LabelManager PnP | `--kind label` (found on USB by itself) |

`maker-connect-agent ports` lists the serial ports.

## 4. A Prusa MINI, without an agent

Its firmware speaks Prusa Connect, and the cloud speaks the printer side of it. Point the MINI's Connect settings at your cloud with a settings file on its USB stick: see [the printer side of Prusa Connect](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/prusa-connect-protocol.md). It shows a code on its screen; enter that under **Add machine**.

A machine's page has the same tabs for every kind: **Overview**, its own work tab (**Control** for a printer or laser, **Label** for a label printer), and **Settings**; a printer also has Terminal, Telemetry and Bed level.

![A printer's Control tab: the bed with the head where it is, the job with its progress, pause and stop, and moves](images/printer-control.png)

## Next

- Choose the machine's **profile** under its Settings if it was not recognised: see [Machine Profiles](Machine-Profiles).
- For a label printer, say which **tape** is loaded: see [Label Printers](Label-Printers).
