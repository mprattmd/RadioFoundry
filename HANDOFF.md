# HANDOFF — RadioFoundry KISS "packet mode" contribution

Written 2026-11-27 from a Claude chat session. Pick up in VS Code (Claude Code or by hand).
Upstream: https://github.com/radiofoundry/radiofoundry (MIT). Reviewed at commit `f5f086d` (main, 2026-11-27).
Goal: upstream a PR that makes RadioFoundry's KISS TNC usable for general packet (PAT/Winlink, BBS,
AX.25 connected mode), not only APRS.

> This file is NOT part of the PR. Step 1 below adds it to `.git/info/exclude` so it never gets committed.

---

## 1. Set up the repo in this folder (fork → clone → upstream remote)

This folder already contains this file, so `git clone` into it would fail. Do it in place:

```bash
cd ~/ClaudeProjects/radiofoundry
gh repo fork radiofoundry/radiofoundry --clone=false      # creates github.com/mprattmd/radiofoundry
git init -b main
git remote add origin   https://github.com/mprattmd/radiofoundry.git
git remote add upstream https://github.com/radiofoundry/radiofoundry.git
git fetch upstream
git checkout -B main upstream/main
git submodule update --init --recursive                    # third_party/ has submodules
echo "HANDOFF.md" >> .git/info/exclude
git switch -c feat/aprs-kiss-packet-mode
```

Build/test (read `docs/dev/building.md` + `docs/dev/testing.md` first):

```bash
make -C tests/host            # host tests, incl. aprsTest and aprsRadioTest
JOBS=8 tools/ci.sh            # what every PR must pass; must end "all checks passed"
```

C-SKY (`hrc7000`) boards need `csky-elf-gcc` (`tools/build-csky-toolchain.sh`); ci.sh skips them if missing — fine on a Mac.

---

## 2. Findings from the review

### RadioFoundry already has a KISS TNC — but it is APRS-only by design
- Framing: `core/aprs/kiss.c` / `kiss.h` (77 lines). TCP 8001: `core/net/kiss_tcp.c`. Host link: `core/hostlink/`.
- Transports: USB serial, UDP 3334, TCP 8001 (USB network mode). Enabled via Tools > APRS > "KISS on USB" (`aprs set kiss 1`).
- Spec: `docs/spec/aprs.md` §3 (restrictions) and §9 (host port: KISS TNC).
- Restrictions that block general packet use:
  | Restriction | Where |
  |---|---|
  | Host frames must be **UI** (`f.control == AX25_CONTROL_UI`) | `core/aprs/aprs_ax25.c` ~L1304 `aprs_host_frame()` |
  | Source must be our callsign (any SSID) | same function, ~L1309 |
  | Rate limit: burst 3, then 1 per 10 s | `HOST_BURST` / `HOST_REFILL_MS`, aprs_ax25.c L26-27, refill ~L573 |
  | TX goes out on the **APRS frequency** (radio leaves the channel, sends, returns) | AFSK job path in aprs_ax25.c (`queue_raw(K_HOST, …)`) |
  | TXDELAY / PERSIST / SLOTTIME accepted and **ignored** (engine's own CSMA) | aprs.md §9 |
  | Port 0 only; info field max 256 bytes (`AX25_INFO_MAX`) | `core/aprs/ax25.h` |
  | RX decode only when tuned **exactly** to the APRS frequency, FM, and only on radios that can sample RX audio | aprs.md "Receiving", §5 |
  | RX → host also filtered to UI/no-L3 PID | aprs_ax25.c ~L847 |
  | 9600 baud (G3RUH) "not planned" — needs flat audio path | aprs.md §"Future, not done" |

### HTCommander code cannot be ported in
- `htcommander/cross/HTCommander.Core/hamlib/` (~12.6k lines C#) is a port of **Dire Wolf (GPLv2)** —
  file names mirror Dire Wolf's C files (`HdlcRec2`, `Fx25Rec`, `Demod9600`, `MultiModem`, `Ax25Pad2`, `GenTone`)
  and it contains WB2OSZ strings, despite Apache-2.0 headers.
- RadioFoundry `docs/CLEANROOM.md` bans GPL code (and `tools/license_grep.sh` checks for markers).
- Also: C#/.NET host app vs. C on Cortex-M/C-SKY MCUs; HTCommander is a *client* of the UV-PRO's built-in TNC, not TNC firmware; target radios have no Bluetooth.
- **Clean-room rule for this work:** write from public specs (AX.25 2.2 TAPR 1998, KISS Chepponis/Karn 1987,
  FX.25 spec by Stensat) and RadioFoundry's own `core/aprs` code — not from memory of the HTCommander/Dire Wolf modem code.

---

## 3. The proposed change (PR #1 — keep it one topic)

**"Packet mode"** — a KISS mode for general AX.25 on the current FM channel.

1. New setting (e.g. `aprs set kiss_mode packet` / a row under the KISS row; follow `docs/build-config.md` "Adding a feature" if it needs a CONFIG switch, then `docs/feature-matrix.md`).
2. In packet mode:
   - Accept **any** AX.25 frame type from the host (I, S, U — not just UI). The host (PAT, Dire Wolf, Linux `kissattach`/ax25d, BPQ) does LAPB/connected mode; the TNC stays dumb, per KISS.
   - Transmit on the **current channel frequency** (must still pass the amateur-band check — keep the "not amateur" block).
   - Honor **TXDELAY, PERSIST, SLOTTIME, TXTAIL** (p-persistent CSMA per KISS spec); keep "our PTT always wins".
   - Replace the 3-burst/10 s limiter with a sane duty-cycle/queue limit (connected mode needs back-to-back frames).
   - Keep station-ID check (source = our call) — reviewers will likely want it; I-frames still carry the source call.
   - RX: decode on the current FM channel, pass **all** valid-FCS frames to the host as KISS DATA (not just UI).
   - Leave beacons / iGate / digipeater behaviour unchanged (APRS mode stays default).
3. Spec first: add a prose subsection to `docs/spec/aprs.md` §9 (e.g. "9.2 Packet mode") before code.
4. Host tests in `tests/host/aprsRadioTest.c` (+ `aprsTest.c` for pure parts): I-frame accepted & keyed on the
   channel freq; UI-only rule still enforced in APRS mode; TXDELAY honored; PERSIST/SLOTTIME behaviour; non-amateur
   freq blocked; PTT aborts; RX of an I-frame reaches the host.
5. User doc: `docs/user/13-aprs.md` (KISS on USB row + a short "Packet / Winlink" section).
6. Optional HIL test in `tests/hil/test_aprs.py` (skips without a radio).

Watch-outs to check in code before designing:
- How the AFSK TX job retunes to the APRS freq and restores the channel (aprs_ax25.c job/queue code) — packet mode must skip the retune.
- RX gate "tuned freq == APRS freq" — find where it's enforced and add the packet-mode case.
- Flash size: check `make` size output for the smallest images (DM-1801 Pro, MD-380); feature-matrix lists NET_KISS ≈ 776 B.
- Hostlink TNC mode times out after 30 s idle (`HOSTLINK_TNC`) — OK for packet but verify for long Winlink pauses.

### Later PRs (separate topics)
- **PR #2: FX.25** FEC on TX/RX (interop with Dire Wolf) — from the public FX.25 spec, fresh Reed-Solomon.
- **PR #3:** RX on any FM channel in APRS mode too (if not covered by #1).
- 9600 G3RUH: hardware-limited; skip unless maintainers want it.

---

## 4. Process (from `docs/dev/contributing.md`)

1. **Open a feature issue first** using `.github/ISSUE_TEMPLATE/feature_request.yml`
   (https://github.com/radiofoundry/radiofoundry/issues/new/choose). Get maintainer buy-in on the design before coding.
2. Branch name: `<type>/<area>-<desc>` → `feat/aprs-kiss-packet-mode`.
3. PR requirements: host tests for every code change (name them in the PR), `JOBS=8 tools/ci.sh` all green,
   one topic, fill `.github/PULL_REQUEST_TEMPLATE.md`.
4. PR title = squash commit subject: `APRS: a KISS packet mode for any frame type on the current channel`
5. Every new file needs an SPDX header (`// SPDX-License-Identifier: MIT`); `reuse lint` must pass.
6. No CLA; you keep copyright; code is MIT; credited to "The RadioFoundry Authors" + CONTRIBUTORS.
7. Keep current: `git fetch upstream && git rebase upstream/main && git push --force-with-lease`
8. Open PR: `git push -u origin feat/aprs-kiss-packet-mode && gh pr create --repo radiofoundry/radiofoundry --base main`

Also read `AGENTS.md` / `CLAUDE.md` in the repo root — they apply to Claude Code sessions working in this tree.

---

## 5. Hardware for on-air testing

Need a supported radio: DM-32UV, MD-UV380/RT3S, DM-1701/RT84, DM-1801 Pro, MD-9600/RT90 (APRS RX needs a board
that samples RX audio — see `docs/user/23-radios.md`). Update: an MD-UV390 (5 W) and a DM-32UV are now on hand; see section 7.
Test stack on the computer: Dire Wolf/Graywolf not needed — use `kissattach` or PAT's KISS transport against
`/dev/tty.usbmodem*` or TCP 8001 (USB network mode), and `tools/aprs_gate.py` for the existing APRS path.

---

## 6. Next steps checklist

- [x] Fork + remotes: origin = mprattmd/RadioFoundry, upstream = RadioFoundry/RadioFoundry
- [x] `make -C tests/host` passes on a clean tree
- [x] Read `core/aprs/aprs_ax25.c` TX job + RX gate; confirm the watch-outs
- [x] File the feature issue: https://github.com/RadioFoundry/RadioFoundry/issues/1199 (2026-11-27)
- [x] Write `docs/spec/aprs.md` §9.2 Packet mode (commit 199bb035 on `feat/aprs-kiss-packet-mode`, pushed to the fork; no PR yet)
- [x] Implement + host tests (quick CI green; see section 7)
- [x] On-air test, section 8: Winlink message sent through WC4EOC-8 (2026-11-27, PASS, see 8.9)
- [ ] `JOBS=8 tools/ci.sh` → "all checks passed"
- [x] PR with template filled: draft https://github.com/RadioFoundry/RadioFoundry/pull/1212 (2026-11-27; quick CI green at 8db23535, MD-UV380 maximal 180 B free). Update posted on #1199

---

## 7. State at end of session (2026-11-27)

### On GitHub
| What | Where | State |
|---|---|---|
| Fork | https://github.com/mprattmd/RadioFoundry | `main` = upstream `f5f086d` |
| Packet mode issue | https://github.com/RadioFoundry/RadioFoundry/issues/1199 | Open, no maintainer reply yet. 5 design questions asked |
| Mailmap PR | https://github.com/RadioFoundry/RadioFoundry/pull/1200 (`docs/mailmap-ke4axw`) | Open: "Mark Pratt KE4AXW" in `.mailmap` |
| Channel number PR | https://github.com/RadioFoundry/RadioFoundry/pull/1207 (`feat/ui-home-channel-number`, commit 486fcd66) | Open. Settings > Display > Channel number (on by default). `ci.sh --quick` passed + 8 extra builds. Not yet tried on a radio |
| Packet mode | `feat/aprs-kiss-packet-mode` on the fork: 199bb035 spec, 36565310 AX.25 every frame type, 3a0b0827 engine, 376ce03c radio core (CSMA, DCD, no retune), 8db23535 buffers, KISS mode row, "packet on <freq>", docs | Host-tested, quick CI green. **On-air test passed 2026-11-27** (8.9). No PR yet: hold until #1199 is answered |
| These notes | `notes/handoff` branch on the fork (orphan, notes only; never PR it) | HANDOFF.md + ISSUE-kiss-packet-mode.md |

### Code gaps found for packet mode (also in #1199)
1. `ax25_decode` needs a PID byte: S/U frames (SABM, UA, RR, DISC...) fail decode both ways.
2. `HDLC_FRAME_MIN` = 18; an S/U frame with no digis is 17 bytes, dropped by the HDLC decoder.
3. One pre-built 512-byte tone buffer (`TONES_BYTES`), `QUEUE_LEN` 2: ~one 256-byte I frame per keyup.
4. `OUT_RING` 512 holds one escaped full frame.
5. RX path is off during the job's LISTEN (it retunes to the APRS freq).
6. CSMA persist/slot/keyup are constants in `radio_sm.c`.
7. Beacons/digi retune to the APRS freq; 8. RX frames go through the APRS station/iGate code.
Overlap: joshuafuller's `wip/aprs` (#498, #255 voice-channel time share) touches the same RX/retune decision and
uses `aprs_flags2` 0x80 (the last free APRS settings bit).

### Hardware
- MD-UV390, regular 5 W: runs the official RadioFoundry release (installed with the web installer; backup .zip kept).
  Image = `make BOARD=mduv380` (no POWER=). Flash a local build with the web installer's "Use my own firmware build"
  fold on the build step, or `rfoundry flash build/mduv380/rfoundry_mduv380.bin --board mduv380`.
  Pending: confirm the stock file name has no "10W" and Brightness dims the backlight (5 W vs Plus 10 W image).
- DM-32UV: supported (HR_C7000, C-SKY). Building for it needs `tools/build-csky-toolchain.sh` (~45 min).
  Best radio for packet testing (measured AFSK TX, ungated RX audio).
- Cables: have both.

### Mac set-up done here (redo on the PC)
- ARM GNU Toolchain 13.3.rel1 (the version CI pins) in `~/opt/arm-gnu-toolchain-13.3.rel1-*-arm-none-eabi/`;
  the Makefile finds it there. On Linux: `tools/install-arm-toolchain.sh`. On Windows: use WSL2 (Ubuntu) and the same
  script.
- Local-only git remote `josh` = https://github.com/joshuafuller/RadioFoundry.git (for comparing his `wip/aprs`).
- `.git/info/exclude`: `HANDOFF.md`, `ISSUE-*.md`.

### Fedora PC set-up (done 2026-11-27)
- Clone at `~/ClaudeProjects/radiofoundry` (origin = fork, upstream = RadioFoundry). Submodules + pinned ARM
  toolchain installed, but no `make`/`gcc` yet (`sudo dnf install make gcc`): firmware was built on the Mac.
- tncd 2.1.0: its RPMs are unsigned, the repo metadata is signed (key E0EB 974D ... BD11 2E47), so
  `/etc/yum.repos.d/tncd.repo` has `gpgcheck=0` + `repo_gpgcheck=1`. tncd.service disabled (the menu starts it).
- Radio Station menu (`~/radio/bin/radio`, local only, never in the repo): new radio "RadioFoundry radio (USB KISS)"
  → `radio rfoundry winlink`. Finds the radio by USB ID 1fc9:0094, renders `templates/tncd-rfoundry-usb.ini`,
  starts `radio-tncd@rfoundry-usb`, restarts Pat. `RF_SERIAL` in `~/radio/radio.conf` overrides the port.
- Pat config already AGWPE localhost:8000. Its alias `WC4EOC-8` is Telnet: use `pat connect ax25+agwpe:///WC4EOC-8`.
- No pip: `rfoundry_debug.py` needs pyserial (`sudo dnf install python3-pyserial`, or a venv).
- The radio enumerates as `usb-RadioFoundry_MD-UV380_...` (/dev/ttyACM0), here through a USB-C hub.

### Next
1. On the Mac: `JOBS=8 tools/ci.sh` all green, then the packet mode PR with the 8.9
   evidence (PR title in section 4). Add the APRS page photo and the size note (end of 8.8) to the PR.
2. Check `aprs.rx_hdlc_frames` (1) vs `aprs.rx_frames` (12) after the on-air session: same thing counted? A reviewer may ask.
3. Test PR #1207 on the MD-UV390; add photos (number on / off) to the PR.
4. Watch #1199 / #1200 / #1207 for maintainer comments.
5. When #1199 is answered: first code change = `ax25_decode` + `HDLC_FRAME_MIN` for S/U frames, with host tests that
   APRS mode still accepts only UI frames.
6. Build the C-SKY compiler and get RadioFoundry on the DM-32UV.

---

## 8. On-air test plan: Fedora / EmComm Tools (packet mode to Winlink)

Goal: a real Winlink session from PAT through the MD-UV390 in KISS packet mode.

```
PAT --AGWPE (TCP 8000)--> tncd (does AX.25 connected mode) --KISS (USB serial)--> MD-UV390 --RF 145.050--> WC4EOC-8
```

Why tncd and not kissattach: macOS has no AX.25 stack, and tncd's README says Linux kernel 7.1 removed native AX.25.
tncd works on any kernel and PAT already speaks AGWPE (it is what PAT uses with Dire Wolf). Check anyway:
`uname -r` and `modinfo ax25`.

Clean room: PAT, tncd and Dire Wolf are tools only. Never read Dire Wolf's source (GPL); running it is fine.

### 8.1 The firmware
- Build from `feat/aprs-kiss-packet-mode` at 8db23535 or later (5 W MD-UV390 = default image, no `POWER=`):
  `make BOARD=mduv380` -> `build/mduv380/rfoundry_mduv380.bin`. On Fedora x86_64 the pinned compiler comes from
  `tools/install-arm-toolchain.sh`. Or copy the .bin built on the Mac (shared drive).
- Flash: web installer in Chrome, build step -> "Use my own firmware build" -> the .bin. Bootloader: hold PTT + SK1,
  power on (screen dark), release. (Or `rfoundry flash build/mduv380/rfoundry_mduv380.bin --board mduv380`.)
- Linux serial access: your user in the `dialout` group (`sudo usermod -aG dialout $USER`, log in again).

### 8.2 The radio
1. 145.050 FM: a simplex channel (with WC4EOC-8's tone if it needs one) or the FM VFO.
2. The APRS page's first line must show KE4AXW-7 (callsign = the codeplug's radio name).
3. OK 6 8 (Tools > APRS): KISS on USB On; KISS mode (row above SSID, Up twice from the top) Packet.
   The page must say "KE4AXW-7 packet on 145.050" and "Packet mode: APRS waits." Any other reason line
   (not FM, not amateur, scanning) stops packets: fix it first.
   The same from a terminal: `python3 tools/rfoundry_debug.py aprs set kiss 1` and `... aprs set packet 1`.
4. Power: a level that reaches the gateway (packet uses the radio's current power, as PTT).

### 8.3 tncd
```bash
curl -fsSL https://tncd.dev/rpm/tncd.repo | sudo tee /etc/yum.repos.d/tncd.repo   # from tncd's README
sudo dnf install tncd
ls -l /dev/serial/by-id/          # the radio's port, radio plugged in (usually /dev/ttyACM0)
```
`/etc/tncd.ini` (or `~/tncd.ini`):
```ini
[server]
listen_host = 127.0.0.1
listen_port = 8000

[client.0]
type = serial
device = /dev/serial/by-id/<the radio's entry>    # or usb:1FC9:0094 (the radio's USB ID; Linux only)
serial_baudrate = 115200
ota_baudrate = 1200

[kiss.0]
tx_delay = 30
persistence = 63
slot_time = 10
tx_tail = 0
```
Run in a terminal with frame logging (this is also the monitor): `tncd -c /etc/tncd.ini -v`

Note: tncd holds the serial port, so the debug link (`tools/rfoundry_debug.py`) can't open it at the same time.
Read the radio's counters before and after a session, not during.

### 8.4 EmComm Tools menu item ("Packet: external KISS TNC (USB)")
Stock ETC selects modes with `et-mode`; the Fedora install may differ, so look first:
- find the mode menu script and how its packet mode starts Dire Wolf (and rigctld)
- `~/.config/pat/config.json`: expect `"ax25": {"engine": "agwpe"}` and `"agwpe": {"addr": "localhost:8000", ...}`

The new item: stop Dire Wolf (and rigctld if that mode uses it), then start tncd with the config above on port 8000,
Dire Wolf's AGWPE port, so PAT needs no change. Works for any USB KISS TNC (the TH-D75's KISS mode too). It lives on
the Fedora machine only: never part of the RadioFoundry repo or PR.

### 8.5 PAT
- `pat configure`: mycall KE4AXW, secure_login_password (Winlink), locator, ax25 engine agwpe, agwpe addr
  localhost:8000, radio_port 0.
- Compose a short message to yourself, then `pat connect ax25+agwpe:///WC4EOC-8` (or `pat http` -> Connect).

### 8.6 Expected
- tncd log: SABM to WC4EOC-8, UA back (connected), I frames / RR, DISC / UA at the end.
- Radio: red TX for each of our frames, receiving the gateway between them on 145.050 (normal receive).
- PAT: the exchange completes; the message arrives.

### 8.7 If it fails
| Symptom | Likely cause |
|---|---|
| tncd can't open the port | wrong device, not in `dialout`, or another program (web installer, debug tool) has it |
| SABM logged, radio never keys | KISS mode not Packet, or a reason line on the APRS page (callsign, not FM, scanning) |
| Radio keys, no UA | out of range, wrong frequency or tone, too little power |
| UA, then stalls / retries | receive or turnaround timing: the tncd -v log is the data needed |

### 8.8 Bring back
- the `tncd -v` log of the session (works or fails), PAT's output
- radio counters after: `python3 tools/rfoundry_debug.py --port /dev/ttyACM0 view --section aprs` -> aprs.packet, pk_block, rf_sent,
  rf_busy, rf_failed, duty_holds, host_in, host_out, host_dropped, rx_frames
- a photo of the APRS page in packet mode
These are the PR's "on the radio" evidence, and `tests/hil/features.toml` lists the planned HIL test
`test_aprs_packet_mode_on_air` to automate this later.

Size note for the PR: the MD-UV380 maximal build (every switch, es and it) keeps only 152 B of its app region with packet
mode (760 B before step 4). The shipped image has about 29.8 KB free. Say so in the PR: the maintainers decide how much
room that build keeps.

### 8.9 Result (2026-11-27): PASS
Fedora 45 (kernel 7.3.4, no AX.25 module) → Pat (agwpe) → tncd 2.1.0 → KISS over USB → MD-UV390 in KISS packet mode
→ 145.050 FM (VFO, no tone) → WC4EOC-8.
- 18:06:23 connect, 18:06:28 connected (AX.25), 18:06:31 `CMS via WC4EOC >`.
- B2F: `FC EM 2C6WLT5HW7O4 225 195 0`, `FS Y`, "Remote accepted 2C6WLT5HW7O4", `FF` / `FQ`; 18:06:46 normal disconnect.
- tncd: no warnings, retries or timeouts.
- Radio counters after: host_in 11, rf_sent 7 (several frames per keyup), rf_failed 0, rf_busy 0, duty_holds 0,
  rx_frames 12, host_out 12, host_dropped 0, rx_bad 0, rx_fcs_errors 0, rx_aborts 5, rx_hdlc_frames 1 (see 7 Next 2).
- Files: `evidence/2026-11-27-winlink-wc4eoc8/` on this branch (SUMMARY.md, tncd.log, pat-session.txt,
  radio-aprs.txt, tncd ini). Position lines and the B2F login challenge were left out.
- Flashed image: built on the Mac from 8db23535. Still to add: APRS page photo.
