The agent is the small program next to a machine. It drives the machine (USB serial, USB HID), reports to the cloud every few seconds, and carries out what comes back: commands, jobs, pause, resume, stop. It always starts the conversation, over HTTPS, so it works behind any router or firewall.

## Commands

```text
maker-connect-agent run [--config <file>] [--save] [--cloud <address>] [--name <name>]
                        [--kind fdm|laser|label] [--port <serial port> [--baud 115200]
                        [--firmware auto|marlin|grbl]] [--state <file>]
maker-connect-agent --version                  which agent this is: version, build, date
maker-connect-agent ports                      list the serial ports
maker-connect-agent send <port> <file.gcode>   stream a file to a printer directly
```

| Option | What |
|---|---|
| `--cloud` | The cloud's address: `http://192.168.1.20:8460` |
| `--name` | The machine's name, as the website shows it |
| `--kind` | `fdm` (a 3D printer, the default), `laser`, `label` |
| `--port`, `--baud` | The serial port of a printer or laser (`COM3`, `/dev/ttyACM0`, `/dev/cu.usbmodem...`) |
| `--firmware` | `auto` (GRBL if it greets as GRBL, else Marlin), `marlin`, `grbl` |
| `--state` | Where it keeps its credentials (default: `maker-connect-agent.json` beside its config) |
| `--config` | A config file elsewhere than the default places |
| `--save` | Write the options given into the config file |

## The config file

`maker-connect-agent.toml`, looked for in the current folder, then beside the agent itself:

```toml
cloud = "http://192.168.1.20:8460"
name = "Dymo"
kind = "label"
# port = "COM3"
# baud = 115200
# firmware = "auto"
```

- `run --save` with options writes it; afterwards `run` alone reads it.
- Options on the command line win over the file.
- A misspelled setting is refused with its name, rather than ignored.
- **On Windows**, a double-click on the agent runs it from the config file beside it; on an error its window stays open until Enter, so the reason can be read.

Keep the agent, its config and `maker-connect-agent.json` together: the JSON file is its pairing. Delete it to pair the machine anew.

## Printing

A file sent to a Marlin printer (or a Prusa on 8-bit firmware) is fetched from the cloud and streamed by the agent, one line at a time: each numbered and checksummed, acknowledged before the next, sent again when the printer asks. Meanwhile:

- the printer reports its temperatures by itself (`M155 S2`); the page shows them, with how far the file is and the time left;
- **Pause** stops sending between two lines (the heaters stay on); **Resume** goes on;
- **Stop** sends no more of the file, then turns the heaters, the fan and the motors off;
- commands (moves, heating) wait until the print ends.

A GRBL laser's job is streamed the same way, by GRBL's own character counting. A label printer prints a label in one go.

## What it tells the cloud

![A machine's Settings: name, profile, and the Connection card](images/settings.png)


Besides the machine's state, the agent tells about itself: its version, the system (`windows`, `macos`, `linux` and the processor), the computer's name and its address towards the cloud. The cloud adds the address the reports come from. All of it is on the machine's **Settings → Connection** card.

## Which agent is this?

Every build knows the git commit it was built from and when: `maker-connect-agent 0.1.0 (build ef48b24, 2026-11-04 13:19 UTC)`, with `-dirty` when it was built from files that differed from that commit. It says so with `--version`, as its first line when it runs, and to the cloud.

- The **Downloads** page names the build it offers.
- A machine's **Settings → Connection** card names the build its agent runs, and says **Update** when a newer build is on the Downloads page. To update: download it, put it in place of the old one (same folder, so its config and pairing stay), start it again.

## Platforms

| System | Build | Notes |
|---|---|---|
| Windows 10/11, x64 | `maker-connect-agent-windows-x86_64.exe` | Unsigned: SmartScreen asks once (More info → Run anyway) |
| macOS, Apple silicon | `maker-connect-agent-macos-aarch64` | `chmod +x` it; Gatekeeper may ask in System Settings → Privacy & Security |
| Linux ARM 32-bit: Raspberry Pi Zero W, Pi 1 | `maker-connect-agent-linux-armv6` | Raspberry Pi OS 32-bit (Buster and later); a Zero **2** W takes the ARM64 one |
| Linux ARM64: Orange Pi Zero3, Raspberry Pi 4 and 5 | `maker-connect-agent-linux-aarch64` | A 64-bit OS (Armbian, Debian 11+, Ubuntu 20.04+, Raspberry Pi OS 64-bit) |
| Linux x86-64: a PC, a NAS, a mini PC | `maker-connect-agent-linux-x86_64` | Same versions |

### On Linux (an Orange Pi, a Raspberry Pi)

```sh
chmod +x maker-connect-agent-linux-aarch64
sudo usermod -aG dialout $USER        # serial ports (printers, lasers); log in again after
./maker-connect-agent-linux-aarch64 run --cloud http://192.168.1.20:8460 --name "Ender" --port /dev/ttyUSB0 --save
```

### On an MK3S's own Raspberry Pi

An Original Prusa MK3S (Einsy board) has an RPi port: a Raspberry Pi Zero W sits on it and talks to the printer over the Pi's serial UART, as PrusaLink and OctoPrint do. The agent can take their place:

1. **On the printer**: *Settings → RPi port → On*.
2. **On the Pi** (Raspberry Pi OS): `sudo raspi-config` → *Interface Options → Serial Port*: login shell over serial **No**, serial port hardware **Yes**. In `/boot/config.txt` (or `/boot/firmware/config.txt`) add `dtoverlay=disable-bt`, so `/dev/serial0` is the Pi's full UART and not the mini one; reboot.
3. Stop PrusaLink or OctoPrint if they run there: only one program can have the port.
4. Run the 32-bit ARM agent on it:

   ```sh
   ./maker-connect-agent-linux-armv6 run --cloud http://192.168.1.20:8460 --name "MK3S" --port /dev/serial0 --baud 115200 --firmware marlin --save
   ```

The printer is recognised as an MK3S from what it says (`M862.2 Q`). A Zero W is slow, but the agent is small: it streams a print a line at a time and waits for each `ok`.

For a DYMO label printer the agent needs to read and write its HID device, once:

```sh
echo 'KERNEL=="hidraw*", ATTRS{idVendor}=="0922", MODE="0666"' | sudo tee /etc/udev/rules.d/99-dymo.rules
sudo udevadm control --reload && sudo udevadm trigger
```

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

It builds for the computer it runs on, and for Windows x64 and Linux (ARM64 and x86-64, glibc 2.31 and later) too when [cargo-zigbuild](https://github.com/rust-cross/cargo-zigbuild) is installed (`cargo install cargo-zigbuild`, and Zig: `pip install ziglang`): no Windows machine or MinGW needed. CI (on a beta tag, or started by hand) builds it for Linux, macOS and Windows too, kept as artifacts of the run.

The cloud's **Downloads** page gives every file named `maker-connect-agent-<os>-<arch>[.exe]` a card with its system's icon and the command to start it against that cloud.
