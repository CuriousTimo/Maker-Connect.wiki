Maker Connect updates itself: the hub from its **About** page, the agents from the hub. Every update is checked before it is used. If a new build does not work, the old one comes back by itself.

## Updating the hub

![About: the release and build, the system it runs on, and Updates](images/about.png)

Only the person who runs the server (the first account, or another instance admin) can do this.

1. Open **About** from the menu at your name, top right.
2. Under **Updates** the hub says whether a newer release is out, with its notes. It also says when jobs are running. Printers on Prusa Connect and agents keep going during the update and catch up afterwards, which takes a few seconds.
3. Click **Update to …** and confirm.

What happens then:

1. The hub fetches the release for its system from GitHub and checks it against Maker Connect's release key (see below).
2. It backs up the database to `maker-connect-backups/maker-connect-<time>-before-<release>.db`.
3. It tries the new build on a **copy** of the database: open it, build the pages, take a port. A build that fails this trial is never put in place.
4. It puts the new build in place and keeps the old one as `maker-connect-hub.previous`.
5. It stops serving and starts the new build, **on trial**. The old build waits and keeps an eye on it. The new one must keep running for 20 seconds. If it stops, or does not confirm itself within 2 minutes, the old build stops it, puts the database backup back, and starts itself again.
6. The page reloads when the hub answers again. **About → Updates** says how the last update went, including why one went back.

This works on Linux (also under systemd) and macOS. On **Windows**, update by hand: stop the hub, unpack the new release over the old one, and start it again.

## Updating an agent

Owners and admins of a space can do this.

- **One machine:** its **Settings → Connection** card, **Update the agent to the newest release**.
- **Every agent of the space:** the **Downloads** page, **Update every agent in this space to the newest release**.

What happens then:

1. The hub fetches the newest agent release's list of files from GitHub, checks it, and tells the agents in its answers to their reports.
2. An agent waits until **nothing runs** on its machine: no job, not busy, not paused. A machine that only waits for someone (a label printer without its cassette) or is not connected may update.
3. It fetches its build **through the hub**, so it needs no internet of its own, and checks it **itself** against the release key. A hub that was broken into cannot give an agent a build of its own, or an older one under a new version number.
4. It tries the new build once (`--version`), puts it in place, and keeps the old one as `maker-connect-agent.previous`.
5. It starts the new build on trial and waits. The new one must reach the hub within 3 minutes. If it stops, or does not reach the hub in time, the old agent stops it, puts itself back, and goes on.
6. The Connection card says how it went: "Updated from … to …: it works", or why it went back.

Agents from before **0.2.0-beta.2** cannot update themselves. Install agent 0.2.0-beta.3 or newer once by hand (Downloads); from then on it updates from the hub.

## Signed releases

Every release has a `SHA256SUMS` file with the checksum of each file, and a `SHA256SUMS.sig`. That is an Ed25519 signature over the release's tag and that list, made with Maker Connect's release key. The public half of the key is built into the hub and the agent. Both refuse a release when:

- its signature does not hold (another key, or a list that was changed);
- a file's checksum is not on the list (a file that was changed);
- the tag does not match (an old release passed off as a new one);
- its version is not newer than the one running (agents).

The private half of the key is kept by whoever makes the releases, and is never in the repository. Releases are made with `scripts/build-release.sh hub <version>` and `scripts/build-release.sh agent <version>`; both sign. See [crates/update](https://github.com/CuriousTimo/Maker-Connect/tree/main/crates/update).

## Releases

The hub and the agent are released separately on [GitHub](https://github.com/CuriousTimo/Maker-Connect/releases), each with its own version:

- `hub-v…`: the hub for every system, as an archive with SpoolmanDB.
- `agent-v…`: the agent for every system.

The hub's **Downloads** page offers the newest agent release. Agent files you put in the `maker-connect-downloads/` folder yourself take precedence, for a hub without internet.

> Before 0.2.0-beta.2 the hub was called **the cloud** (`maker-connect-cloud`). It is the same program; the name changed because it runs on your own network, not in someone's cloud. The agent still reads `--cloud` and `cloud =` in its config file.
