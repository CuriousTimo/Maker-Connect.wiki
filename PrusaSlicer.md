**Keep the software you know.** PrusaSlicer sends a sliced file to a printer on your hub as if the hub were OctoPrint: no plugin, nothing to install, only a *physical printer* in PrusaSlicer. The hub answers as **OctoPrint 1.11.8** does, checked row by row against OctoPrint's own code; every place where it differs is in the [audit](https://github.com/CuriousTimo/Maker-Connect/blob/main/docs/audits/octoprint-upload.md).

## Tried

| | Status |
|---|---|
| **Upload**: the file goes to the hub's Files | **Tried** on a Prusa MINI (Buddy 8.0.2) |
| **Upload and print**: the file goes onto the printer's USB stick and the print starts | **Tried** on a Prusa MINI (Buddy 8.0.2) |
| `.bgcode` (binary G-code) | **Tried** on a Prusa MINI, which takes it as it is, and on an AtomX MK3 on the agent (Marlin 2.1.2.10, PrusaSlicer 2.9.7), which gets it converted to plain G-code, byte for byte as Prusa's libbgcode converts it, and printed (each test print stopped before the end) |
| A busy printer: the job goes into its queue | **Tried** on the hub's OctoPrint route with an AtomX MK3, not from PrusaSlicer itself. A queued file can still fail when it starts within seconds of a stop ([#301](https://github.com/CuriousTimo/Maker-Connect/issues/301)) |
| **Open printer URL** | Opens the printer's page on the hub |

## Setting it up, once per printer

1. **An API token.** On the hub, an admin makes one under **Space → API tokens**. It works with the member role: it may upload and print, as a member may.
2. **The printer's id.** Open the printer's page on the hub; the id is the last part of its address, `/machines/<id>`.
3. **In PrusaSlicer**, add a *physical printer* to the printer profile you slice with:
   - **Host type**: OctoPrint.
   - **Hostname, IP or URL**: `http://<hub>/octoprint/<id>/`, for example `http://hub.local:8460/octoprint/<id>/`.
   - **API Key**: the token from step 1.

Each printer is its own physical printer in PrusaSlicer, with its own address. Only a 3D printer answers there; any other machine's id is "not found", as an unknown one.

## Sending a file

After slicing, send it to the physical printer:

- **Upload**: the file lands in the hub's **Files**. Nothing starts.
- **Upload and print**: the hub puts it on the printer and starts it, as the **Print** button on the Files page does. When the printer is busy, the job waits in its queue (see [Getting Started](Getting-Started)).

How the job goes is on the hub's pages; PrusaSlicer shows only the upload.

## A name already on the printer's USB stick

For a Prusa printer on its own Connect, tried on a Prusa MINI:

- **From PrusaSlicer**, a file with the same name **replaces** the one on the stick without asking, as an upload to OctoPrint overwrites.
- **From the hub's own pages**, sending a file whose name is already on the stick asks first: *"… is on the stick already. Replace it?"*, as Prusa Connect Local does.
- **A file the printer still has open** (its print preview, a print, the end-of-print screen) is not deleted or replaced. The hub says what to close on the printer, in Prusa Connect's words.
- **The print preview** that the printer opens after a download is closed by the hub itself, when the printer is idle or ready and nothing else waits for it.

