The agent is the small program next to a machine. It drives the machine (USB serial, USB HID), reports to the hub every few seconds, and carries out what comes back: commands, jobs, pause, resume, stop. It always starts the conversation, over HTTPS, so it works behind any router or firewall.

## Commands

```text
maker-connect-agent run [--config <file>] [--save] [--hub <address>] [--name <name>]
                        --kind <kind> --mode <mode> [--port <serial port> [--baud 115200]]
                        [--camera <index>] [--state <file>]
maker-connect-agent --version                  which agent this is: version, build, date
maker-connect-agent ports                      list the serial ports
maker-connect-agent send <port> <file.gcode>   stream a file to a printer directly
```

| Option | What |
|---|---|
| `--hub` | The hub's address: `http://192.168.1.20:8460` (`--cloud`, its name before 0.2.0-beta.2, still works) |
| `--name` | The machine's name, as the website shows it |
| `--kind` | What the machine is. Required, no default: `fdm` (a 3D printer), `laser`, `cnc`, `cutter`, `label`, `paper`, `scale` or `other` |
| `--mode` | What is on the port, so which reference the agent runs. Required, no default: `prusa`, `marlin`, `grbl`, `dymo-pnp`, `labelwriter-450`, `dymo-scale` or `cameras` (see below) |
| `--camera` | With `--mode cameras`: which USB camera, by its index |
| `--port`, `--baud` | The serial port of a printer or laser (`COM3`, `/dev/ttyACM0`, `/dev/cu.usbmodem...`) |
| `--state` | Where it keeps its credentials (default: `maker-connect-agent.json` beside its config) |
| `--config` | A config file elsewhere than the default places |
| `--save` | Write the options given into the config file |

## The config file

`maker-connect-agent.toml`, looked for in the current folder, then beside the agent itself:

```toml
hub = "http://192.168.1.20:8460"
name = "Dymo"
kind = "label"
mode = "dymo-pnp"
# port = "COM3"
# baud = 115200
```

- `run --save` with options writes it; afterwards `run` alone reads it.
- Options on the command line win over the file.
- A misspelled setting is refused with its name, rather than ignored.
- **On Windows**, a double-click on the agent runs it from the config file beside it; on an error its window stays open until Enter, so the reason can be read.

Keep the agent, its config and `maker-connect-agent.json` together: the JSON file is its pairing. Delete it to pair the machine anew.

## Modes

The agent does not recognise machines. You say what is on the port, and it runs the port of one reference for it:

| Mode | For | The reference it follows |
|---|---|---|
| `marlin` | 3D printers on Marlin (Linux and macOS; not yet Windows: the agent refuses it there) | OctoPrint 1.11.8's serial layer |
| `grbl` | GRBL lasers | LaserFoundry v0.5.0 |
| `dymo-pnp` | DYMO LabelManager PnP (tape) | labelle |
| `labelwriter-450` | DYMO LabelWriter 450 (labels) | DYMO's CUPS driver 1.4.0, with DYMO Connect's catalogue |
| `dymo-scale` | DYMO scale | usbscale |
| `cameras` | A USB webcam | nokhwa; only a test page so far |
| `prusa` | Prusa MK3 (PrusaLink) | No port in the current agent yet: it is planned |

Each port is proved against its reference by an audit: see [docs/audits](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/README.md).

## Printing

A file sent to a Marlin printer is fetched from the hub and streamed by the agent, one line at a time: each numbered and checksummed, acknowledged before the next, sent again when the printer asks. Meanwhile:

- the printer reports its temperatures by itself (`M155 S2`); the page shows them, with how far the file is and the time left;
- **Pause** stops sending between two lines (the heaters stay on); **Resume** goes on;
- **Stop** sends no more of the file, then turns the heaters, the fan and the motors off;
- commands (moves, heating) wait until the print ends.

## Commands that take a while

The agent sends a command's lines one at a time and waits for each `ok`. Homing an MK3S takes about a minute, measuring its bed longer, `M109` as long as heating does. Meanwhile the agent reports the machine **busy** every 2 seconds, with the temperatures it had, so the hub keeps it online (it counts a machine offline after 10 seconds of silence). The hub gives a busy machine no next command and no job: they wait until it is idle again.

## Heaters

Every report reads the printer's `M105` answer (`ok T:24.5 /0.0 B:23.1 /0.0 @:0 B@:0`): each heater's temperature, what it heats to after the `/` (0: off), and whether it has power now (`@:` for the nozzle, `B@:` for the bed, above 0: on). The page shows the last as a flame. Close to its target a heater switches on and off by itself to hold it, so the flame does too.

A GRBL laser's job is streamed the same way, by GRBL's own character counting, but it only starts when a person at the laser presses Start burn: see [Lasers](Lasers). A label printer prints a label in one go.

## What it tells the hub

![A machine's Settings: name, profile, and the Connection card](images/settings.png)


Besides the machine's state, the agent tells about itself: its version, the system (`windows`, `macos`, `linux` and the processor), the computer's name and its address towards the hub. The hub adds the address the reports come from. All of it is on the machine's **Settings → Connection** card.

## Which agent is this?

Every build knows its release and the git commit it was built from, and when: `maker-connect-agent v0.2.0-beta.2 (build ef48b24, 2026-11-06 13:19 UTC)`, with `-dirty` when it was built from files that differed from that commit. It says so with `--version`, as its first line when it runs, and to the hub.

- The **Downloads** page names the build it offers.
- A machine's **Settings → Connection** card names the build its agent runs, how its last update went, and has **Update the agent to the newest release**. The agent updates once its machine is idle, checks the release itself, and goes back by itself if the new one does not reach the hub: see [Updates](Updates).
- By hand (an agent from before 0.2.0-beta.2, or no hub update wanted): download it, put it in place of the old one (same folder, so its config and pairing stay), start it again.

## Platforms

| System | Build | Notes |
|---|---|---|
| Windows 10/11, x64 | `maker-connect-agent-windows-x86_64.exe` | Unsigned: SmartScreen asks once (More info → Run anyway) |
| macOS, Apple silicon | `maker-connect-agent-macos-aarch64` | `chmod +x` it; Gatekeeper may ask in System Settings → Privacy & Security |
| Linux ARM 32-bit: any Raspberry Pi on a 32-bit OS (Zero W, Zero 2 W, Pi 1 to 3), Orange Pi PC | `maker-connect-agent-linux-armv6` | Raspberry Pi OS 32-bit (Buster and later), Armbian 32-bit. **Tried** on a Pi Zero 2 W (Prusa's PrusaLink image) and an Orange Pi PC (Armbian, Debian 11) |
| Linux ARM64: Orange Pi Zero3, Raspberry Pi 4 and 5 | `maker-connect-agent-linux-aarch64` | A 64-bit OS (Armbian, Debian 11+, Ubuntu 20.04+, Raspberry Pi OS 64-bit) |

**Which one?** It goes by the system, not the board: `uname -m` says it. `armv6l` or `armv7l`: the ARM 32-bit build; `aarch64`: the ARM64 one. A Zero 2 W has a 64-bit processor, but Prusa's PrusaLink image on it is 32-bit (`armv7l`), so it takes `linux-armv6`.
| Linux x86-64: a PC, a NAS, a mini PC | `maker-connect-agent-linux-x86_64` | Same versions |

### On Linux (an Orange Pi, a Raspberry Pi)

```sh
chmod +x maker-connect-agent-linux-aarch64
sudo usermod -aG dialout $USER        # serial ports (printers, lasers); log in again after
./maker-connect-agent-linux-aarch64 run --hub http://192.168.1.20:8460 --name "Ender" --kind fdm --mode marlin --port /dev/ttyUSB0 --save
```

### On an MK3S's own Raspberry Pi

An Original Prusa MK3S (Einsy board) has an RPi port: a Raspberry Pi Zero W or Zero 2 W sits on it and talks to the printer over the Pi's serial UART, as PrusaLink and OctoPrint do. An earlier agent took their place: it was **tried** on an MK3S with a Zero 2 W (home, moves, heating, the terminal and the bed mesh worked; printing a file was still to try). The current agent has no port for the MK3 yet (`--mode prusa`): it is planned, as a port of PrusaLink.

**A Pi with Prusa's PrusaLink image** is set up already (the printer's RPi port on, `/dev/serial0` the full UART): log in, `prusalink stop`, and go to step 4. `prusalink stop` holds until the Pi starts again; then PrusaLink takes the port back.

**A Pi of your own:**

1. **On the printer**: *Settings → RPi port → On*.
2. **On the Pi** (Raspberry Pi OS): `sudo raspi-config` → *Interface Options → Serial Port*: login shell over serial **No**, serial port hardware **Yes**. In `/boot/config.txt` (or `/boot/firmware/config.txt`) add `dtoverlay=disable-bt`, so `/dev/serial0` is the Pi's full UART and not the mini one; reboot.
3. Stop PrusaLink or OctoPrint if they run there: only one program can have the port.
4. Run the 32-bit ARM agent on it, once the MK3 port is there (`--kind fdm --mode prusa --port /dev/serial0 --baud 115200`).

A Zero W is slow, but the agent is small.

For a DYMO LabelManager PnP the agent needs to read and write its HID device, once:

```sh
echo 'KERNEL=="hidraw*", ATTRS{idVendor}=="0922", MODE="0666"' | sudo tee /etc/udev/rules.d/99-dymo.rules
sudo udevadm control --reload && sudo udevadm trigger
```

The LabelWriter 450 needs a udev rule too, one that gives the user access to its USB device.

To start it with the board, a systemd service (in the folder where it keeps its `maker-connect-agent.toml`):

```ini
# /etc/systemd/system/maker-connect-agent.service
[Unit]
Description=Maker Connect agent
After=network-online.target
Wants=network-online.target

[Service]
User=orangepi
WorkingDirectory=/home/orangepi/maker-connect
ExecStart=/home/orangepi/maker-connect/maker-connect-agent-linux-aarch64 run
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

`sudo systemctl enable --now maker-connect-agent`; its log: `journalctl -u maker-connect-agent -f`.

## Building it

```sh
scripts/build-downloads.sh            # into maker-connect-downloads/, for the Downloads page
```

It builds for the computer it runs on, and for Windows x64 and Linux (ARM 32-bit for glibc 2.28 and later; ARM64 and x86-64 for glibc 2.31 and later) too when [cargo-zigbuild](https://github.com/rust-cross/cargo-zigbuild) is installed (`cargo install cargo-zigbuild`, and Zig: `pip install ziglang` or `brew install zig`): no Windows machine or MinGW needed.

Cross-building needs the other systems' Rust standard library, which comes with [rustup](https://rustup.rs). Homebrew's `rust` has only the Mac's: on a Mac with it, `brew install rustup`, then `rustup toolchain install stable --target arm-unknown-linux-gnueabihf aarch64-unknown-linux-gnu x86_64-unknown-linux-gnu x86_64-pc-windows-gnu` and put rustup first for the build:

```sh
PATH="$(brew --prefix rustup)/bin:$HOME/.cargo/bin:$PATH" scripts/build-downloads.sh
``` CI (on a beta tag, or started by hand) builds it for Linux, macOS and Windows too, kept as artifacts of the run.

The hub's **Downloads** page gives every file named `maker-connect-agent-<os>-<arch>[.exe]` a card with its system's icon and the command to start it against that hub.
