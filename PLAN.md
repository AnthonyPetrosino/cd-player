# CD Player / Ripper → Sonos — Project Plan

Living plan for the homelab CD player. Folder: `~/homelab/player`.

## Current status (read this first)

Last updated 2026-12-27.

- **Done:** Proxmox VE installed on the Beelink U59: wired Ethernet, static IP **192.168.1.98**, web UI responds.
- **In progress, unconfirmed:** joining the U59 to the existing cluster (main node `proxmox` at 192.168.1.99). Check with `pvecm status` on `proxmox`: it should list 3 nodes and say "Quorate: Yes". If the join failed, the usual causes are a Proxmox version mismatch or the cluster not being quorate (run `pvecm expected 1` on `proxmox`, then retry).
- **Next steps:**
  1. Confirm the cluster join, then sort out quorum (see "Cluster & quorum").
  2. Set up SSH access from the Mac (see "Access from the Mac").
  3. Check the two old laptops' drives (see "Choosing the drive"); buy the drive and/or the 13-pin adapter.
  4. Meanwhile start the software that doesn't need the drive: Phase 3 → Phase 4 (see "Build order").

## Network & access

| Name | Role | Address | Notes |
|---|---|---|---|
| `proxmox` | Main Proxmox node (Dell Optiplex) | 192.168.1.99 | Web UI `https://192.168.1.99:8006`. Manage the whole cluster from here. |
| U59 | Proxmox node (Beelink U59), ripper host | 192.168.1.98 | Web UI `https://192.168.1.98:8006` |
| laptop | Proxmox node, **offline** | — | Remove from the cluster if it isn't coming back. |
| ripper | Debian 13 VM on the U59 | TBD | |
| library | LXC on `proxmox` (Samba + HTTP) | TBD | |
| brain | LXC on `proxmox` (API + Mosquitto) | TBD | |
| Router / gateway | | 192.168.1.1 | LAN is 192.168.1.0/24. Reserve static IPs in the router or keep them outside its DHCP range. |

### Cluster & quorum
- Cluster today: `proxmox` (online) + laptop (offline) + U59 (joining). With the U59 in, 2 of 3 votes are online → quorate.
- Plan (not yet done):
  1. If the laptop is gone for good: `pvecm delnode <laptop-name>` on `proxmox`. Don't boot the laptop on the network again without reinstalling it.
  2. Give `proxmox` 2 votes: edit `/etc/pve/corosync.conf`, set `quorum_votes: 2` on its node entry, and bump `config_version` by 1. Then `proxmox` stays quorate on its own; if it's down, VMs already running on the U59 keep running, but nothing can be started/stopped/changed there.
  3. Alternative if you ever want automatic failover (HA): a QDevice (vote-only third member, e.g. on a Pi) instead of the extra vote.

### Access from the Mac (for Claude Code)
Claude runs one-off commands from the Mac over SSH (e.g. `ssh ripper 'whipper drive analyze'`). It can't answer password or passphrase prompts, so:
- [ ] SSH key on the Mac: `ssh-keygen -t ed25519` (none in `~/.ssh` as of 2026-12-27). If it has a passphrase: `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`.
- [ ] `ssh-copy-id root@192.168.1.98` and `ssh-copy-id root@192.168.1.99`.
- [ ] Once the ripper VM exists: `ssh-copy-id <user>@<ripper-ip>`, plus passwordless sudo (`echo "<user> ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/<user>`) or use root.
- [ ] Short names in `~/.ssh/config`:
  ```
  Host proxmox
    HostName 192.168.1.99
    User root
  Host u59
    HostName 192.168.1.98
    User root
  Host ripper
    HostName <ripper-ip>
    User <user>
  ```
- [ ] Test: `ssh proxmox hostname` and `ssh u59 hostname` print a name without prompting.

## Goal

A vertical, see-through CD player. Put a disc in and close the door:

- **Already ripped** → it plays on Sonos within ~5–8 s, and the disc can be removed.
- **New disc** → it rips track by track, starts playing on Sonos as soon as track 1 is done (~1.5–2.5 min with whipper), and is fully archived as tagged FLAC by the end.
- **Play-only (long-press play)** → same as a new disc, but the finished rip is never moved into the library; it's deleted when the disc is removed.

Bit-perfect audio end to end: secure rip, AccurateRip verification, lossless FLAC, served unchanged to Sonos.

## Architecture

```
[Slim CD drive + 13-pin USB adapter]  (printed vertical enclosure, clear acrylic door + door microswitch)
        │ USB 3
[Beelink U59 (Celeron N5105) — Proxmox node, 192.168.1.98]
   └─ VM "ripper" (Debian 13, USB drive passed through)
        - door closes → udev → disc ID → brain lookup → whipper rip → staging
        - subscribes to player/cmd (eject/abort)
        │ network (SMB/NFS mount + HTTP API + MQTT)
[Dell Optiplex "proxmox" — main Proxmox node, 192.168.1.99]
   ├─ LXC "library" — Samba (library/ only, for Sonos) + HTTP static server (library/ and staging/)
   └─ LXC "brain"   — controller service (SQLite disc index, SoCo Sonos control, API) + Mosquitto
        │ MQTT / Wi-Fi
[ESP32-S3 (PSRAM) front panel]  — play/pause, skip, eject (long-press play = play-only), album art display
        │
[Sonos speakers]  — always plays HTTP URLs queued by the brain; Sonos Music Library is for browsing in the app
```

Roles: **Beelink = reads discs**, **Optiplex = stores and decides**, **ESP32 = buttons + screen**, **Sonos = plays**.

## Hardware (bill of materials)

| Item | Notes | Status |
|---|---|---|
| Beelink U59 | Celeron N5105 (4C/4T, VT-d), 16 GB RAM. Ripper host. Small fan, quiet at idle, ramps briefly during rips. | ✅ have, Proxmox installed |
| Dell Optiplex (`proxmox`) | Main Proxmox node. Library + brain. | ✅ have |
| Ethernet for Beelink | Wired, not Wi-Fi. | ✅ connected |
| Slim SATA laptop CD/DVD drive ×2 (12.7 mm preferred, 9.5 mm OK) | **Tray-load, SATA.** One for the practice teardown, one for the build. **Check the two old laptops first** (see "Choosing the drive"); otherwise used Panasonic UJ8E2 or LG GT80N/GT50N (~$10–20 each on eBay) or a new LG GTC2N (~$32). Used intact (tray and all) during software dev; torn down only in Phase 7. All of these also burn CD/DVD. | ⬜ check laptops / buy |
| **13-pin (7+6) slimline SATA** → USB 3.0 adapter | Must say **13-pin / 7+6** and laptop optical drive. Some "13-pin" listings are really 16-pin (7+9) micro-SATA and won't fit. ~$10–15, e.g. EnLabs U32SLSATA76 (Newegg). Usually has the USB cable built in. Y-cable versions are hard to find; most are single-plug bus-powered (see power note in Gotchas). | ⬜ buy |
| Door microswitch | Small lever microswitch; replaces the drive's "tray closed" sensor so closing the door triggers a disc read. | ⬜ buy (Phase 7) |
| Short USB 3.0 cable / powered USB hub | Only if the adapter's built-in cable is too short, or if the drive browns out on a single USB port. | ⬜ only if needed |
| Laser-cut clear acrylic panel | Front door/window. Printed PETG is too cloudy. (Ponoko / SendCutSend / makerspace) | ⬜ buy (Phase 7) |
| ESP32-S3 dev board **with PSRAM** | Needed to decode album-art JPEGs. | ⬜ check/buy |
| Small SPI display (~240×240, round or square) | Album art + track info. | ⬜ buy |
| Tactile buttons (play/pause, skip, eject) | Wired to ESP32 GPIO. | ⬜ buy |
| Jumper wires / perfboard, USB cable for ESP32 | ESP32 is powered from a Beelink USB port. | ⬜ check |
| Filament | Printed on Bambu A1 Combo (multi-color via AMS for front details). | ✅ have |

Dropped from the plan: Raspberry Pi (replaced by the Beelink), Fosi Merak (no disc-ID access, untagged WAV rips, Sonos only over a line-in wire).

## Choosing the drive

The model barely matters for rip quality: whipper's test+copy pass and the AccurateRip check give a verified, bit-perfect rip on any decent drive. What matters is that the drive works physically in the vertical design.

**Requirements**
- **Tray-load.** On slim tray drives the spindle hub, laser and its rail all ride on the tray, which is what gets stripped out and stood up. **Slot-load drives can't work** (no exposed hub). Almost every MacBook with a disc drive is slot-load.
- **SATA with the 13-pin (7+6) slimline connector.** Laptops from ~2008 on are almost always SATA. Laptops from ~2007 and earlier often have **IDE/PATA** (a long 50-pin connector): needs a rarer adapter and has an older laser; skip it.
- **12.7 mm** preferred (sturdier mechanism, bigger hub). 9.5 mm OK. Avoid 7 mm ultra-slim.
- **Test before tearing down.** Rip a CD in the laptop if it boots, otherwise over the adapter on the Beelink. A weak old laser means slow, retry-heavy rips.

**Option A — the two old laptops (try first).** One screw on the bottom (disc icon) usually releases the drive; the model number is on its label. If both pass the checks: worse one = teardown practice, better one = the player. Only the adapter needs buying.

**Option B — buy** (if the laptop drives fail the checks)
| Drive | Price | Why |
|---|---|---|
| Panasonic UJ8E2 (used) | ~$10–20, eBay | 12.7 mm tray, SATA, very common laptop pull, well known in AccurateRip. Burns CD/DVD. |
| LG (HL-DT-ST) GT80N / GT50N (used) | ~$10–20, eBay | Same format. 8x DVD / 24x CD write, M-DISC support (good for archiving the FLAC library). Discontinued, used only. |
| LG GTC2N (new) | ~$32 (CDW); Newegg ~$54 is overpriced | Current version of the GT80N: 12.7 mm, SATA, slim tray, M-DISC. New laser, no condition guesswork. |

Pick: two used UJ8E2/GT80N, or one GTC2N to skip eBay.

**Skip**: slot-load (e.g. Panasonic UJ265, UJ8C5; they show up in the same searches, so check for "tray" + "12.7mm"), slim Blu-ray (e.g. UJ260: costs more, rips CDs no better), 7 mm ultra-slim, IDE drives, full-size 5.25" drives.

After swapping to a different drive later: redo USB passthrough ID (or pass through by port), re-run `whipper drive analyze` + `whipper offset find`, re-check media-change events.

## Build order / dev setup

The enclosure design is still open, and **none of the software depends on it**. Build the software first with the **final drive, intact**: a tray close produces the same media-change event the door switch will later, so the whole insert → ID → rip → play → eject flow can be built and tested unchanged. The only software ↔ enclosure coupling is the tray-closed signal and the `player/door` MQTT topic.

| Phase | Needs the drive? |
|---|---|
| 1: Beelink host | No (mostly done) |
| 2: Ripper VM | VM can be built without it; passthrough + rip tests need it (intact) |
| 3: Library LXC, Samba, HTTP | No |
| 4: Brain (API, SoCo, MQTT) | No — test with any FLAC album you already have |
| 5: Disc insert workflow | Yes (intact) |
| 6: ESP32 panel | No — breadboard + loose display |
| 7: Enclosure | Last, once everything works |

Suggested order: **1 → 3 → 4 → 2 → 5 → 6 → 7**. Start with Sonos playing HTTP URLs from the brain: that's where the tricky behavior is (DIDL metadata, queue handling).

## Build phases

### Phase 1 — Beelink host
- [x] Install Proxmox VE on the U59 (boot menu: **F7**; BIOS: **Del**).
- [x] Wired Ethernet; static IP 192.168.1.98 (set in `/etc/network/interfaces` and `/etc/hosts`).
- [ ] Switch to the No-Subscription repo and update; match the Proxmox version on `proxmox`.
- [ ] Join the cluster and confirm quorum (see "Current status").
- [ ] Quorum setup: remove the laptop if gone, give `proxmox` 2 votes (see "Cluster & quorum").
- [ ] Reserve 192.168.1.98 in the router (or confirm it's outside the DHCP range).
- [ ] Note its fan noise; it will sit near the player.

### Phase 2 — Ripper VM
- [ ] Debian 13 VM on the U59 from the **netinst ISO** (2 vCPU, 2 GB RAM, ~32 GB disk). Software selection: only **SSH server** + **standard system utilities**.
- [ ] USB passthrough of the CD adapter by **vendor:product ID** (survives replugging), with `usb3=1`. VM, not LXC: optical drives need `/dev/sr0` **and** `/dev/sg*`.
- [ ] Use the drive **intact** (normal tray) for all of Phases 2–5; tray close stands in for the door switch.
- [ ] Check spin-up on a single USB 3 port (no clicking/disconnects in `dmesg`); add a powered hub only if needed.
- [ ] Confirm the VM sees the drive: `lsblk`, `cd-drive`, `cdparanoia -vsQ`.
- [ ] Install: `sudo apt install whipper python3-libdiscid flac eject sg3-utils cdparanoia`
- [ ] Run `whipper drive analyze` and `whipper offset find` once (cache defeat + read offset).
- [ ] Test a full manual rip of a known disc; check the AccurateRip result.
- [ ] **Verify whipper's per-track output**: does each track's final `.flac` appear as soon as that track finishes, or only at the end? Play-while-ripping depends on this. If only at the end, watch whipper's working files or revisit the fast path (Phase 5).
- [ ] Configure whipper's file template to produce `Artist/Album (Year)/NN - Title.flac` with embedded cover art (`--cover-art embed`).
- [ ] Confirm media-change udev events arrive inside the VM when the tray closes (re-check with the door switch in Phase 7).

### Phase 3 — Library storage on `proxmox`
- [ ] LXC "library" with two folders on a **host bind mount**:
  - `/srv/music/library` — finished, tagged albums. **The only folder shared to Sonos.**
  - `/srv/music/staging` — all in-progress and play-only rips. Not indexed by Sonos.
- [ ] Samba share for `library/` only. **Check Sonos's SMB requirements** (S2 supports SMB2/3; S1 needs SMB1) and match.
- [ ] Add the share to Sonos: Settings → Music Library.
- [ ] Mount `staging/` (and `library/` if the ripper moves files) from the ripper VM (NFS or SMB).
- [ ] Static HTTP server (nginx or Caddy) exposing `library/` and `staging/` read-only, for queuing tracks by URL.
- [ ] Backups: exclude the music bind mount from vzdump (`backup=0`) and back the library up separately (restic/rsync to another disk or offsite).

### Phase 4 — Brain service (`proxmox`)
- [ ] Small Python service (FastAPI + SoCo + paho-mqtt) in LXC "brain", with Mosquitto in the same LXC.
- [ ] SQLite disc index (schema below).
- [ ] API endpoints the ripper and ESP32 call (below).
- [ ] Sonos control via **SoCo**: choose the target speaker/group, clear queue, queue **HTTP URLs for every play** (library and staging alike), play, pause, next.
- [ ] Queue tracks **with DIDL metadata** (title, artist, album, album-art URL), not bare `add_uri_to_queue`, or the Sonos app shows filenames.
- [ ] Get metadata from the FLAC tags written by whipper (or from the DB); no separate MusicBrainz tagging step in the brain.
- [ ] On rip complete (not play-only): record in DB, move the album folder `staging/ → library/`, trigger Sonos re-index (`music_library.start_library_update()`). The re-index is only for browsing in the Sonos app; playback doesn't depend on it.
- [ ] Pre-resize album art to the ESP32 display size (e.g. 240×240 JPEG) and serve it.
- [ ] Subscribe to Sonos events (SoCo events) so now-playing state is pushed to MQTT even when playback is controlled from the Sonos app.

### Phase 5 — Disc insert workflow (ripper VM)
- [ ] Tray closes (door closes, after Phase 7) → drive reads the disc → udev media change (`ID_CDROM_MEDIA_CD==1`) → start a systemd unit (no long jobs in udev).
- [ ] Workflow:
  1. Read disc ID with `python-discid` (~1 s).
  2. `GET /discs/{disc_id}` on the brain.
  3. **Known + complete** → brain plays the album from `library/` → ripper does nothing more.
  4. **New** → `POST /discs/{disc_id}`; whipper rips into `staging/`. As each track finishes, `POST /rip/track` → brain starts playback on track 1 and appends the rest.
  5. **Finished** → `POST /discs/{disc_id}/complete` → brain promotes to `library/` unless the disc is flagged play-only.
  6. **Known but `ripping`/`aborted`/`failed`** (re-inserted after an interrupted rip) → behavior TBD (see Open questions).
- [ ] whipper needs `--unknown` for discs with no MusicBrainz match; fall back to "Unknown Artist / disc ID" naming.
- [ ] Ripper subscribes to `player/cmd`: on `eject`, or when the tray/door opens mid-rip, kill whipper, report `aborted` to the brain, leave the staging folder for cleanup.
- [ ] Ripping speed: whipper reads each track twice (test + copy), so effective speed is half the drive speed. At 8x a 4-min track takes ~60 s, well ahead of real time.
- [ ] Fast path (later, only if ~2 min to first sound is annoying): `cd-paranoia` per track to stream immediately, then whipper for the archive. Costs a second full read of the disc.
- [ ] Spin the drive down (`eject -x` / `sg_start --stop`) once a known disc starts playing or a rip finishes.

### Phase 6 — ESP32 front panel
- [ ] ESP32-S3 + PSRAM, firmware in ESPHome or Arduino + LVGL.
- [ ] Buttons → MQTT `player/cmd`: play/pause, next, eject; **long-press play = play-only** (valid any time before the current rip finishes).
- [ ] Subscribe to `player/state`; fetch pre-resized album art from the brain and only decode/draw it.
- [ ] This may share code with the existing ESP32 Sonos-controller project.

### Phase 7 — Enclosure
- [ ] Tear down the slim drive: remove the bezel and top cover, pull out the tray mechanism, keep the flex/ribbon cable to the drive board.
- [ ] **Door switch**: find the drive's "tray closed" sensor and wire a microswitch on the acrylic door in its place. Door open = tray open, door closed = tray closed → drive reads the disc. Do *not* permanently hold the sensor closed; then the drive never notices a new disc.
- [ ] Mount the mechanism vertically, **label side facing out** (the laser is underneath).
- [ ] Clear acrylic front door (hinged or magnetic), dust-sealed edges, actuating the door switch.
- [ ] Disc goes on by snapping it onto the spindle hub by hand; check the hub grips reliably when vertical.
- [ ] Screw mounts, not press-fits (drives vibrate). Strain relief for the ribbon cable and door switch wiring. Ventilation.
- [ ] Rear compartment for the drive board + USB adapter; Beelink sits behind/beside the stand.

### Phase 8 — Polish
- [ ] Error handling: unreadable disc, no MusicBrainz match, multiple MusicBrainz releases for one disc ID, drive disconnect, door opened mid-rip.
- [ ] Staging cleanup: delete play-only and aborted rips on eject; sweep stale staging folders on a timer.
- [ ] Logs/metrics in your usual homelab stack.
- [ ] Backups verified (restore test).

## Interfaces

### SQLite (brain) — `discs`
| column | type | notes |
|---|---|---|
| disc_id | TEXT PK | MusicBrainz disc ID |
| status | TEXT | `ripping` / `complete` / `aborted` / `failed` |
| play_only | BOOL | if true, never promoted to `library/` |
| path | TEXT | album folder (staging or library) |
| mb_release_id | TEXT | which release was chosen when the disc ID matched several |
| artist, album, year | TEXT | from whipper's tags |
| track_count | INT | |
| tracks_done | INT | for resuming / reporting progress |
| accuraterip_ok | BOOL | |
| ripped_at | TEXT | ISO time |

### Brain HTTP API (draft)
- `GET  /discs/{disc_id}` → 200 with album info + status, or 404
- `POST /discs/{disc_id}` → register new rip (`play_only: bool`)
- `POST /rip/track` → `{disc_id, track: n, path}`; track 1 starts playback, later tracks are appended
- `POST /discs/{disc_id}/complete` → record AccurateRip result, promote to `library/` unless play-only, re-index Sonos
- `POST /discs/{disc_id}/aborted` → mark aborted; staging cleanup
- `POST /eject` → stop playback if it's this disc; clean up play-only/aborted staging

### MQTT topics (draft)
- `player/cmd` — `play_pause`, `next`, `prev`, `eject`, `play_only` (consumed by brain **and** ripper)
- `player/state` — JSON: `{state, artist, album, track, title, art_url, source: "library"|"ripping"}`
- `player/ripper` — JSON: `{disc_id, status, track_done, track_total}`
- `player/door` — `open` / `closed` (from the ripper, so the panel can react)

## Expected timings
- Known disc: ~5–8 s (spin-up + TOC read dominates).
- New disc (whipper only): ~1.5–2.5 min to first sound (MusicBrainz + AccurateRip lookup, then test+copy of track 1). Then gapless as the ripper stays ahead.
- New disc (fast path, if added later): ~30–60 s.

## Gotchas to remember
- Drive power: try a **single USB 3 port first** (900 mA; plenty of slim drives run fine on that). If the drive clicks, disconnects or won't spin up, add a powered USB hub or an adapter with an extra power lead. Either way the player stays on **one wall outlet** (the Beelink, plus a hub's adapter if needed).
- Adapter: laptop optical drives use the **13-pin (7+6) slimline SATA** connector, not 22-pin (2.5" HDD) or 16-pin (micro-SATA). Buy one sold for CD/DVD drives; some cheap USB-SATA bridges don't handle optical drives.
- Slot-load drives (incl. almost every MacBook drive) and IDE drives (pre-~2008 laptops) won't work.
- The drive only re-reads a disc on a tray close event → the door switch must stand in for the tray sensor.
- Sonos should never see in-progress files: only `library/` is shared to Sonos; rips land in `staging/`.
- Full-size 5.25" drives keep the disc clamp in the top cover, so they can't run open. **Slim drives only.**
- Exposed disc at high RPM: noisy and wobbly; spin down when not ripping.
- Proxmox quorum: a cluster needs a majority of votes online to start/stop/change VMs, and to join a new node.
- The Proxmox installer falls back to 192.168.100.2 if it gets no DHCP lease (e.g. cable unplugged during install). Fix in `/etc/network/interfaces` + `/etc/hosts`.

## Open questions
- [ ] **Old laptop drives**: models / drive labels? Tray-load, SATA 13-pin, 12.7 or 9.5 mm, and do they still rip cleanly? Decides Option A vs B in "Choosing the drive".
- [ ] **Is the laptop Proxmox node coming back?** Decides whether to `delnode` it.
- [ ] **Enclosure look**: undecided; deliberately deferred until the software works.
- [ ] **Sonos S1 or S2?** Decides the Samba SMB version.
- [ ] **Default Sonos target**: which speaker/group? Fixed, or changeable from the panel?
- [ ] **Re-inserting an interrupted rip** (`ripping`/`aborted`/`failed`): resume from `tracks_done`, restart from scratch, or play what exists then rip the rest?
- [ ] **Multiple MusicBrainz releases for one disc ID**: auto-pick (first / most common / your country) and fix later, or ask on the panel?
- [ ] ESPHome vs Arduino/LVGL for the panel? (Probably whatever the existing ESP32 Sonos controller uses.)
- [ ] IPs for the ripper VM, library LXC and brain LXC.

## Decision log
- 2026-12-27: Check the two old laptops' drives first; buy only if they fail (not tray-load, IDE, or weak laser). (Supersedes the 2026-12-15 "buy the final drive now".)
- 2026-12: U59 joins the existing Proxmox cluster; `proxmox` (Optiplex, 192.168.1.99) is the main node. Plan: remove the laptop node if gone, give `proxmox` 2 votes.
- 2026-12: U59 static IP 192.168.1.98.
- 2026-12-15: Develop software with the final drive intact; tear down in Phase 7. Build order 3 → 4 → 2 → 5 → 6 → 7.
- 2026-12-15: Drive shortlist: used Panasonic UJ8E2 / LG GT80N-GT50N, or new LG GTC2N. Burning is a free bonus, not a requirement. No Blu-ray, slot-load, or 7 mm.
- 2026-12-15: Adapter = 13-pin (7+6) slimline SATA → USB 3.0. Single USB plug first; powered hub only if the drive browns out. (Supersedes the 2026-12-13 "both Y-cable plugs" plan.)
- 2026-12-13: Door microswitch replaces the drive's tray-closed sensor; closing the door triggers the disc read.
- 2026-12-13: whipper only for v1 (~2 min to first sound); cd-paranoia fast path deferred.
- 2026-12-13: whipper does naming, tagging and cover art; the brain records, promotes and re-indexes.
- 2026-12-13: All rips go to `staging/`; play-only = never promoted. Only `library/` is shared to Sonos.
- 2026-12-13: Sonos always plays HTTP URLs (with DIDL metadata), for both known and new discs. Sonos Music Library is for browsing only.
- 2026-12-13: Ripper subscribes to `player/cmd` for eject/abort.
- 2026-12-13: Brain and Mosquitto share one LXC.
- 2026-12-13: Music library on a host bind mount, excluded from vzdump, backed up separately.
- 2026-12-13: Beelink is a U59 (Celeron N5105, 16 GB). One wall outlet total.
- 2026-12-13: Ripper VM runs Debian 13 (netinst, minimal) over Ubuntu, to match Proxmox and stay lean.
- 2026-12-13: Replaced the planned Pi with a spare Beelink (SSD instead of SD card, faster, free).
- 2026-12-13: Library lives on the main Proxmox node with Samba (coworker's approach), not on the ripper host.
- 2026-12-13: Buttons and display live on the ESP32; the player itself has no screen.
- 2026-12-11: Vertical, see-through design using a stripped slim laptop drive.
