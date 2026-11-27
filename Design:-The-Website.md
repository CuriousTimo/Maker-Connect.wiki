**Status:** design (2026-11-06). How the website should grow as machines become a fleet, kept
logical and clean. Compared, side by side, with:
- [print-farm-manager](https://github.com/joeltelling/print-farm-manager)'s dashboard and fleet
  pages (MIT)
- Prusa Connect Farm's printer list and printer page
- Prusa Connect's queue

Ideas only. The work this serves is on [Print Farm](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Print-Farm).

## Principles

1. **Colour means "look here".** A calm screen when nothing needs anyone.
   - Idle is grey, not a bright pill.
   - Printing is the accent colour.
   - Only what needs a person stands out: waiting for someone in green with its button,
     attention in amber, an error in red.
   - Today an idle machine has the loudest badge on the page. It should be the quietest.
2. **What needs a person comes first:** on the home page, at the top of the machine list,
   and in the page's title. Everything else can wait to be looked for.
3. **The action sits where the question is.** "Was this print good?" is answered on the
   machine's card, with *Set Ready* and *Bad print*, not on another page.
4. **Show the time, not only the time left:** "45 min left · done 16:35". People plan the
   evening by the clock.
5. **Say what is wrong, not that everything is fine.**
   - Hide the connection and "seen 0 s ago" while all is well.
   - Show them when the machine is offline or late.
   - The same goes for warnings: one banner when something needs doing, nothing otherwise.
6. **One word for one thing, one colour for one state, everywhere.** The same states and
   colours on cards, chips, filters, the sidebar dots and the wall screen, from one list
   in the code.
7. **What we keep:**
   - the sidebar with the machines in it (Farm has none)
   - ⌘K to go anywhere
   - live updates without reloading
   - the dark and light themes following the system
   - one look, from shared styles and tokens: not inline colours per page (print-farm-manager
     copies hex values into every page)

## Navigation

Grouped by what someone comes to do. In the sidebar, top to bottom:

| Group | Pages | Now |
|---|---|---|
| — | **Now** (the home page: what runs, what waits for someone, what ends next) | new; today the home page is the machine list |
| Work | **Machines**, **Queue** (projects and parts; the timeline), **Jobs** (every job that ran) | Machines exists; Queue comes with the farm; Jobs with [#71](https://github.com/CuriousTimo/Maker-Connect/issues/71) |
| Stock | **Files**, **Materials** | as now |
| — | the machines, live: each with its state; a printing one's row fills with its progress, as its cell on Now | the progress was a number only |
| Bottom | the user menu: spaces, **Space** (members, access, tokens, audit), sign out | Space moves down here |

**Downloads** leaves the main list: the agent is fetched when a machine is added (the add
dialog links to it), and from the Space page. It is setup, not daily work.

## Now: the home page

From print-farm-manager's dashboard, made calmer:

- **Four numbers on top:** printing, free, **waiting for someone**, parts or jobs done
  today. Large, with tabular numerals.
- **Needs someone:** every machine waiting for a person, most urgent first:
  1. waiting for a sign-off
  2. error
  3. stopped
  4. paused
  5. offline

  Then the longest waiting. Each row has its reason, how long, and its button. When empty,
  "All clear".
- **The fleet at a glance:** every machine as a small coloured cell, a row per model or
  group, with a count per state at the end of the row and the legend once below.
- **Ends next:** the running jobs, sorted by when they end ("done 16:35").
- **Active projects:**
  - each part as a bar in three parts: done (green), on a bed now (accent), still to do
    (dark)
  - "134 +14 / 200"
  - a *done* mark on finished parts
- **Wall screen:** a button makes the page full-screen with a clock, for a TV in the room.
  The same page, nothing hidden that matters.

## Machines: the list

The list as it is, with what a fleet needs:

- **Filter chips with their counts:** All · Printing · Free · Waiting for someone · Error ·
  Offline. Next to them a search on name, model, group and label. Each chip has the colour
  of its state.
- **Group by** model, group, or kind (as now), chosen once and kept.
- **Cards or a table.**
  - Cards for a few machines, as now.
  - A table for many, with columns: picture, name, state, model, loaded material (a
    swatch), progress, ends, labels.
  - With checkboxes, for *Set Ready*, *pause* or *out of use* on many at once.
- **A card that is printing:**
  - the file name
  - a progress bar
  - "45 min left · done 16:35"
  - the loaded spool, as on the Materials board
- **A card waiting for someone:**
  - a green edge
  - "Good: 4 / 4" (fewer when some parts failed)
  - *Set Ready* and *Bad print*
- **A card with a question:** "the upload failed, but the printer shows the job done: did
  the print succeed?", with both answers. The system asks rather than guesses.
- **One banner per kind of trouble** above the list: "2 machines could not take their file:
  look at each", or "3 machines wait for someone: Select all".
- **Labels on machines** as small chips (`MK4-BL`, `Room 2`), added on the machine's page.
- **Less noise:**
  - The connection and "last seen" columns show only when something is off.
  - The model under the name only when the name does not already say it. Today "Virtual
    Original Prusa i3 MK3S/+" is cut off, with the same model again below it.

## A machine's page

From Farm's printer page: one look that answers "how is it doing, and what can I do", before
any tab.

- **The head:**
  - the picture, the name, the state
  - the model
  - labels, with "Add label"
  - "Compatible jobs: 25 / 25"
  - one main action on the right: *Set Ready* when it waits, *Pause* while it prints,
    *Take out of use* otherwise
- **Fewer tabs, by purpose:**

  | Tab | What | Now |
  |---|---|---|
  | **Overview** | statistics, live values, material, its job | |
  | **Control** | moving, heating, the jog pad, the terminal below it | Control and Terminal together |
  | **Files** | the files on the machine, per storage | a Prusa's USB stick; a Marlin printer's agent storage and SD card |
  | **Data** | temperatures over time, the bed mesh | Telemetry and Bed level together |
  | **Settings** | as now | |

- **On Overview:**
  - **Statistics:** success rate, filament used, hours printing, failures with their
    reasons.
  - **Live values:** nozzle, bed, speed, Z, nozzle size, sheet. These are the tiles there
    are now. A value the machine does not tell is left out, not shown as "–"; a field to
    set it starts empty, never at a guessed 100 %.
  - **Material:**
    - the loaded spool with its material and temperatures
    - *Change* and *Unload*, which heat and run the firmware's own load or unload
    - while it prints, both are off and *Filament change* takes their place: the loaded
      spool belongs to the job ([Consumables and Stock](https://github.com/CuriousTimo/Maker-Connect/wiki/Design:-Consumables-and-Stock),
      "While a machine prints")
    - the spool chosen from Materials
  - **Job history** replaces "Latest commands", which move to Control:
    - the picture and file name
    - the time it took, or a bar while it runs
    - the filament, the state
    - the project or order, with a link
    - pause or stop on the running one
- **On Files:**
  - **A choice of storage**, when the printer has more than one: a Marlin printer's agent
    storage and its SD card. The first keeps its name ("agent's storage", "USB stick"),
    another is named by its mountpoint ("SD Card"). The
    storages are the ones the printer names: in its INFO (`storages`), and added or taken
    away as the SDK says a medium came or went (MEDIUM_INSERTED, MEDIUM_EJECTED). A card
    taken out goes from the choice; the folder shown goes back to the first storage.
  - **A read-only storage** (the SD card, as PrusaLink attaches it) lists its files and
    prints them. It has no *Send here*, *New folder* or *Delete*; the hub refuses those
    there too.
  - **From this computer…**, beside *A file from Files…*, in a storage that can be written: a
    file from the browser straight into the folder that is open, as Prusa Connect Local does
    (`sends.svelte.ts`, `incoming.go`). It does not go into the space's Files:
    - the browser uploads it to the hub as a temporary copy that no list shows
      (`.pcl-incoming/<time>-<id>/` at Prusa): a row "Uploading to the hub" with a bar for the
      bytes sent and a *Cancel* (Prusa: "Uploading to the server", "Cancel");
    - then the hub sends it to the printer the way *Send here* does, with that transfer's bar;
    - sent, already there, or stopped by someone: the copy goes at once;
    - failed at the printer: the hub keeps the copy an hour (Prusa's `incomingKeep`), then the
      sweep takes it (every 10 minutes, and at start). There is no *Send again* on it, as at
      Prusa: to try again, the file is uploaded again.

## Queue

From Prusa Connect's queue and print-farm-manager's schedule:

- **A timeline per machine:**
  - a line for now
  - a block per job, as long as it takes
  - scrolled with the time, then left alone once someone scrolls
- **Below it, the jobs in order:**
  - the picture
  - the file
  - the machine type, the time, the material, the layer height
  - when it ends, its size
  - move, duplicate, remove
- **On a part: why it does not go out**, in words ("nothing with PETG loaded").

## Jobs

Every job of the space that ran, on every machine: prints, labels and burns ([#71](https://github.com/CuriousTimo/Maker-Connect/issues/71)). From Prusa Connect's Jobs screen (`reference/prusa-connect` `2e8c62b`, `packages/svelte/src/shell/jobs/jobs-screen.svelte`), read from `GET /api/v1/jobs` (Connect's list with our additions: `docs/design/api.md`, "The jobs list").

- **Its columns**, as Connect's (`jobs-screen.svelte:87-95`): the file (it links to the file in Files; a label's is its name only, its picture is gone), the machine (it links to its page), the state, when it started, how long it took (empty while it runs), the progress (a bar while it runs). Ours beside them: who started it, and what kind (print, label, burn).
- **Filters**: the machine, the person, the kind, how it ended (done, stopped, failed), and when it ended (from, to). Unlike Connect's screen, which reads the newest pages and filters them in the browser ("Showing the newest … prints", `frontend/src/locales/en.json:31`), each filter goes to the hub, so an older job is found too. A filter change starts at the newest again.
- **Newest first**, 50 at a time; **Older** shows the next 50 (the answer's `cursor`).
- **Empty**: "No jobs yet." With filters: "No jobs match these filters", and a button to clear them.
- **Only reads.** Nothing is started, stopped or printed again from here: that stays on the machine's page (a laser's burn is never started from a list).
- **Who sees what**: a job only on a machine the person may view.

## Smaller

- **The space in the sidebar:** Farm shows the active organisation at the bottom-left
  ("Active organization: Farma"). Ours shows the space under the name and in the user
  menu. Keep it so, and show the organisation's name when it differs from the space's.
- **A theme switch** in the user menu (system, light, dark), as Farm has. The system's stays
  the default.
- **Languages** (Farm: English, and more): later, with the Roadmap's languages.
- **Empty pages with one next step.** Files does this well ("Drop G-code here, or upload
  it"). The same for Queue, Materials and Machines.

## Not taken

- **A big coloured button on every row of a list** (Farm's green "Farm ▾" on each printer):
  it makes every row shout. Actions go in the card, or in a menu that shows on hover.
- **Nested menus in the sidebar** for things used once a month. Management goes behind the
  user menu.
- **Inline colours per page** (print-farm-manager): our styles stay shared.

## Order

| Step | What |
|---|---|
| 1 | The principles on what is there: quiet idle, one state list for colours, time with clock, less noise in the list, Downloads out of the main list, Space to the bottom |
| 2 | Machines: filter chips with counts, search, group by, banners; the card waiting for someone (with the farm's Set Ready) |
| 3 | A machine's page: the head, fewer tabs, statistics, job history, the material card |
| 4 | Now (the home page) and the wall screen |
| 5 | Queue and its timeline (with the farm's dispatcher) |
| 6 | Jobs: every job of the space, with its filters ([#71](https://github.com/CuriousTimo/Maker-Connect/issues/71)) |
