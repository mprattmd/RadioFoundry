# On-air test: KISS packet mode → Winlink (handoff §8), 2026-11-27

PAT 0.x (agwpe) → tncd 2.1.0 (AX.25 connected mode) → KISS over USB → MD-UV390 (RadioFoundry, KISS mode Packet)
→ RF 145.050 FM, VFO, no tone → WC4EOC-8 (CMS via WC4EOC).

Source branch: feat/aprs-kiss-packet-mode (firmware built on the Mac at 8db23535). Position lines and the B2F login challenge are left out of these copies.

## Result: PASS
- 18:06:23 connect → 18:06:28 connected (AX.25) → 18:06:31 `CMS via WC4EOC >`
- B2F: `FC EM 2C6WLT5HW7O4 225 195 0`, `FS Y`, "Remote accepted 2C6WLT5HW7O4", 352 B sent, `FF` / `FQ`
- 18:06:46 normal disconnect. tncd: no warnings, errors, retries or timeouts.

## Radio counters after the session (aprs section)
| counter | value |
|---|---|
| packet / pk_block / block | 1 / ok / packet |
| host_in (KISS frames from host) | 11 |
| rf_sent (keyups) | 7 |
| rf_failed / rf_busy / duty_holds | 0 / 0 / 0 |
| rx_frames (decoded, to host) / host_out | 12 / 12 |
| host_dropped / rx_bad / rx_fcs_errors | 0 / 0 / 0 |
| rx_aborts | 5 |
| rx_hdlc_frames | 1 (does not match rx_frames=12: check what this counter counts) |

host_in 11 > rf_sent 7: several frames went out in one keyup (expected with the queue).

## Still to add
- photo of the APRS page in packet mode
- (firmware: 8db23535, built on the Mac)
