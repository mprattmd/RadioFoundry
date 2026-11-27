<!-- Draft for https://github.com/radiofoundry/radiofoundry/issues/new?template=feature_request.yml — not part of the repo -->

# Title

APRS: a KISS packet mode for any AX.25 frame on the current channel (Winlink, BBS, connected mode)

---

## What you want to do

Use the radio as a 1200 baud KISS TNC for general packet, not only APRS: Winlink through PAT, a packet BBS or node,
keyboard-to-keyboard, Linux `kissattach` / `ax25d`, BPQ. The host software runs AX.25 connected mode; the radio only
has to move frames between the host and the air on the channel I'm tuned to.

## How you do it today

Tools > APRS > KISS on USB gives a KISS port (USB serial, UDP 3334, TCP 8001), but it is APRS only by design
(`docs/spec/aprs.md` 3 and 9):

- Frames from the host must be UI frames (`aprs_host_frame`); connected mode needs I, S and U frames.
- Host frames are rate limited to a burst of 3, then one per 10 s. A connected session sends frames back to back.
- Everything is sent on the APRS frequency: the radio leaves the channel, sends and comes back.
- TXDELAY, PERSIST and SLOTTIME are accepted and ignored.
- Receive runs only on the APRS frequency and passes only UI / no-layer-3 frames to the host.

So today I need a separate hardware TNC or a sound card modem and a second radio for packet, even though RadioFoundry
already has the modem, HDLC and KISS code.

Reading the code, a few more things stand in the way besides the rules above:

1. `ax25_decode` (`core/aprs/ax25.c`) needs a PID byte after the control field. S and U frames (SABM, UA, RR, RNR,
   REJ, DISC, DM) have none, so they fail decode in both directions.
2. `HDLC_FRAME_MIN` is 18 bytes (two addresses, control, PID, FCS). An S or U frame without digipeaters is 17, so the
   HDLC decoder drops it before AX.25 sees it.
3. A transmission is one pre-built tone buffer (`TONES_BYTES` 512, about 3.4 s) and the queue holds 2 frames
   (`QUEUE_LEN`): about one 256 byte I frame per keyup.
4. The host output ring (`OUT_RING` 512) holds one full I frame after escaping; two back to back overflow it.
5. The receive path is off while a job is in LISTEN (`radio_sm.c`, `r.fm_rx`), because the job has tuned to the APRS
   frequency. On the same frequency, the frame that keeps the channel busy is often the ack we're waiting for.
6. CSMA persistence, slot time and keyup are constants in `radio_sm.c`.

## How it could work

A KISS mode setting next to KISS on USB: **APRS** (today's behavior, the default) or **Packet**. In packet mode:

**Transmit**
- Any well formed AX.25 frame from the host (I, S, U, UI). The radio stays a plain KISS TNC: the host does LAPB,
  windowing and retries.
- The source must still be our callsign (any SSID): station identification as today.
- Sent on the current channel's transmit frequency and bandwidth, FM. The amateur-band check stays: a channel outside
  144-148 / 222-225 / 420-450 / 902-928 MHz, or not in a band the board transmits in, is "not amateur" and nothing is
  keyed.
- KISS TXDELAY, PERSIST, SLOTTIME and TXTAIL are honored (p-persistent CSMA as in the KISS paper), with sane bounds.
  FULLDUPLEX is ignored.
- The 3 / 10 s limiter is replaced by a duty-cycle cap (for example, keyed time per minute) plus the radio's TX
  timeout.
- Our PTT still wins: a packet transmission is aborted and retried, as APRS jobs are today. All the existing
  `aprs_can_start` conditions stay.

**Receive**
- Decode on the current channel when it is FM (on boards that can sample receive audio, as today), and keep decoding
  through CSMA LISTEN since the frequency doesn't change.
- Pass every frame with a good FCS to the host as KISS DATA. Non-UI frames skip the station list, messages, iGate and
  digipeater.

**APRS while in packet mode**
- Automatic beacons, iGate TX and the digipeater pause (they would pull the radio off the packet channel mid-session);
  the APRS page says why. Switching back to APRS mode restores them.

**Code changes I'd expect**
- `ax25_decode`: the PID only for I and UI frames; `HDLC_FRAME_MIN` lowered to two addresses, control and FCS. APRS
  mode still drops non-UI frames where it does today.
- The job carries its frequency, bandwidth, TXDELAY, persistence and slot time instead of `radio_sm.c` constants.
- Packet mode behind a `CONFIG_` switch (`docs/build-config.md`), with a larger queue, tone buffer and output ring
  only when it is built. Feature matrix updated with the size.
- Spec first: a "Packet mode" subsection in `docs/spec/aprs.md` 9, then host tests in `aprsTest` / `aprsRadioTest`
  (an I frame accepted and keyed on the channel frequency, S/U frames through decode and HDLC both ways, the UI-only
  rule still enforced in APRS mode, TXDELAY / PERSIST / SLOTTIME, the not-amateur block, PTT abort, an I frame
  received reaching the host, beacons paused), user doc in `docs/user/13-aprs.md`, and an optional HIL case.

**Out of scope here (later issues if wanted)**
- Streaming the HDLC encoder through `hal_afsk` so a transmission isn't limited by one buffer. It touches every
  board's tone path. Until then, packet mode documents a PACLEN of 128 so MAXFRAME 2 fits one keyup.
- FX.25, from the public FX.25 specification.
- 9600 baud G3RUH (needs a flat audio path; `aprs.md` lists it as not planned).
- AX.25 connected mode in the firmware itself (a standalone TNC with a command interpreter). Hosts already do it
  well, and the flash and RAM cost is real on the smaller radios.

**Questions for maintainers**
1. A KISS mode setting (APRS / Packet) under the existing KISS on USB row, or a separate Tools entry?
2. Keep the "source is our callsign" check in packet mode? It blocks host-side digipeating (BPQ as a digi), which I'm
   fine leaving out.
3. Repeater channels: allow packet mode on a channel with a TX offset or subtone, or only simplex with no tone?
4. The duty-cycle cap: is a keyed-time-per-minute limit acceptable, and is there a preferred number?
5. Overlap with #498 / #255 (listening on the APRS frequency while on a voice channel, by time share): packet mode
   changes the same receive and retune decision. I'd build on that work rather than beside it. Is #255 heading
   upstream soon, so this rebases onto it?

I'd like to do the work and open the PR (spec, code, host tests, docs) once the design is agreed.

## Standard or protocol

- AX.25 Link Access Protocol for Amateur Packet Radio, version 2.2 (TAPR, 1998): frame formats (I, S, U; which carry
  a PID), address field, FCS.
- The KISS TNC protocol (Chepponis and Karn, 1987): DATA, TXDELAY, P, SLOTTIME, TXTAIL, FULLDUPLEX, the
  p-persistent CSMA algorithm.
- Bell 202 AFSK at 1200 baud, as APRS already uses.

All written from the public specs and RadioFoundry's own `core/aprs` code (`docs/CLEANROOM.md`).

## Who needs it

Amateur. Also public safety, events, search and rescue (Winlink is common in ARES / RACES and EmComm).

## Radios

Every radio with an AFSK transmit path (`board.afsk->tx_start`). Receive needs a board that can sample FM receive
audio, as APRS receive does today ([feature-matrix.md](docs/feature-matrix.md), `APRS_RX`).
