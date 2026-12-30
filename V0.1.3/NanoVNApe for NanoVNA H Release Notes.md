# NanoVNApe for NanoVNA H: Release Notes

NanoVNApe is a more user-friendly interface for the NanoVNA, added on top of DiSlord's NanoVNA-D firmware (commit `794c04b`, firmware 1.2.52). These notes cover the NanoVNA-H (2.8", 320 × 240) builds. The full manual is the README of each release.

---

## V0.1.3 (30 December 2026)

### Fixed: the H froze when a PC program used it over USB

- **What happened:** connecting NanoVNApe Companion froze the H at once, and the Companion kept showing "No reply to capture, trying again". Sweeping from NanoVNA-Saver froze it too. Only a power cycle brought it back. Without a PC program, the H worked normally.
- **Affected:** H V0.1, V0.1.1 and V0.1.2. The H4 never had this problem.
- **Cause:** the H build leaves out the serial console to save space. The startup code used without it didn't set up the queue that USB commands wait in, so the first command that needed it crashed the firmware.
- **Fix:** the queue is now set up at startup. Nothing else changes on the H: screens, measurements and saved calibrations stay as in V0.1.2.

Thanks to the user who reported it with clear steps.

### Also

- The README now says which PC programs were checked. NanoVNA-App hasn't been tested with this firmware.

### Testing

- On a simulated H, V0.1 and V0.1.2 crash on the Companion's first screen request and on NanoVNA-Saver's first sweep. V0.1.3 passes both, plus live updates, taps, reading sweep data and screenshots.

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H V0.1.3.bin` | `ef2f16385f3bd25e010b6e54f579c058143528052b0201587f39dd7536904ac2` |
| `NanoVNApe for NanoVNA H V0.1.3.patch` | Applies to NanoVNA-D commit `794c04b` (the patch from NanoVNApe V0.7.3 for the H4, plus this fix) |
| `NanoVNApe for NanoVNA H V0.1.3 README.md` | Full manual |
| `NanoVNApe Companion for NanoVNA H and H4 V0.7.3.html` | Same page, renumbered with the H4 release |

Size: 95,120 B of 98,304 B code (V0.1.2: 95,116 B), about 3.1 KB free. RAM unchanged.

---

## V0.1.2 (30 December 2026)

### New: |Z| and its angle

- **R + jX screen:** |Z| and its phase angle at the marker, at the bottom right of the plot (for example "|Z| 54.0Ω  16°").
- **Smith view:** the same, beside the Z label in the marker panel.
- |Z| = √(R² + X²); the angle = atan(X / R), positive for inductive and negative for capacitive. R and X stay the main readout, since for antennas they (and SWR) say more than |Z| alone.

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H V0.1.2.bin` | `82d7a309aacfe1868f3f9c71f1e1f979b9bfd2102b72254fcb6054c9cc836ad1` |
| `NanoVNApe for NanoVNA H V0.1.2.patch` | Applies to NanoVNA-D commit `794c04b` (the same patch as NanoVNApe V0.7.2 for the H4) |
| `NanoVNApe for NanoVNA H V0.1.2 README.md` | Full manual |
| `NanoVNApe Companion for NanoVNA H and H4 V0.7.2.html` | Same page, renumbered with the H4 release |

Size: 95,116 B of 98,304 B code (V0.1.1: 94,812 B), about 3.1 KB free. RAM unchanged.

---

## V0.1.1 (29 December 2026)

### Changed: which calibration a band uses

Same rule as NanoVNApe for SAA-2N V0.5.1 and NanoVNApe V0.7.1 for the H4.

- **The rule** (the first that covers the band wins):
  1. The calibration in use, if it isn't saved in a slot, such as one just made in the wizard.
  2. The slot you loaded by hand with **Load** in Saved cals.
  3. The narrowest saved slot. On a tie, the slot in use wins, then the lowest slot number.
- **What changes:** being in use no longer keeps a saved slot. A wide calibration that got loaded along the way (All HF, or the cable range) used to block a narrower one; now picking 40 m after All HF switches to your 40 m calibration.
- **THRU:** Cable and Ins. loss use the same order, counting only calibrations with THRU. A hand-loaded slot without THRU is skipped for them and comes back for Antenna and R + jX.
- **The hand-loaded slot** is cleared by loading another slot, finishing the wizard, saving over or deleting that slot. It's kept in memory only, so power-off clears it too.
- **Deleting the slot in use:** its calibration keeps running as unsaved, but a hand-loaded slot that covers the band now beats it.

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H V0.1.1.bin` | `6f8da1e36e4e0eb7d560a5f48df09f8badddd1f941aa1699627f5389ce1bc440` |
| `NanoVNApe for NanoVNA H V0.1.1.patch` | Applies to NanoVNA-D commit `794c04b` (the same patch as NanoVNApe V0.7.1 for the H4) |
| `NanoVNApe for NanoVNA H V0.1.1 README.md` | Full manual (calibration choice in section 9) |
| `NanoVNApe Companion for NanoVNA H and H4 V0.7.1.html` | Same page, renumbered with the H4 release |

Size: 94,812 B of 98,304 B code (V0.1: 94,672 B), about 3.4 KB free. RAM unchanged.

---

## NanoVNApe Companion V0.7 (18 December 2026)

- The Companion now carries a version number, matching the H4 releases: `NanoVNApe Companion for NanoVNA H and H4 V0.7.html`. V0.7 shows in its title, footer and the first line of saved S1P/S2P files.
- It works the same on the H as before. No firmware change: V0.1's bin is the same.

---

## NanoVNApe Companion update (with V0.1)

- **Save S1P** and **Save S2P** buttons: save the sweep the NanoVNA is showing as a Touchstone file, calibration applied. Works on the H and the H4 (any NanoVNA-D firmware). Takes the place of the H's missing SD card for sweeps.
- No firmware change: V0.1's bin is the same.

---

## V0.1

**Files:** `NanoVNApe for NanoVNA H V0.1.bin`, `.patch`, `README.md`, plus `NanoVNApe Companion for NanoVNA H and H4 V0.7.html`
**SHA-256 (bin):** `be387eec0c6e3dfbdc7648cca9af1ddb859de70e26b5852235fd5374da72e311`
**Size:** 94,672 B of 98,304 B code (about 3.6 KB free); RAM 16,576 B, the same as stock.

First NanoVNApe for the NanoVNA-H, built from NanoVNApe V0.6 for the H4.

**What's in it**

- Every NanoVNApe task: Antenna (SWR, Smith, movable marker, All HF), Cable (loss, length, faults), Insertion loss, R + jX with S11 phase, the calibration wizard, five named calibration slots, and Settings with the light theme.
- Every screen laid out again for 320 × 240 with the H's 6 × 10 font. Buttons keep the same physical size as on the H4.
- Settings gains **Tools**: Touch cal, Touch test, Version and DFU.

**What's different from the H4**

- **No Expert mode** and **no SD card saving**, so it fits the H's 96 KB. The stock MEASURE menu, trace smoothing, serial console, grid values, display flip and RLE screenshots are also left out. Flash stock NanoVNA-D for the H to get them back.
- All HF uses 101 points (282 kHz steps). The cable tests sweep 2 to 202 MHz at 101 points, so length and fault location reach about 49 m at VF 0.66 (58 m at VF 0.78).
- Five slots instead of seven. All HF band cells show the best SWR without its frequency. Phase is in whole degrees.

**Also**

- NanoVNApe Companion now detects the screen size and works with both the H and the H4.
- One small fix shared with the H4 source: the settings flash write now reads its data byte by byte (it could read uninitialized data on the H's compiler). It will be in the next H4 release; V0.6 for the H4 is unaffected in practice.

**Testing**

- 129 checks on the PC simulator at 320 × 240: layout, every button reachable by touch and jog, nothing drawn off screen, sweeps, cable length and fault distances.
- Built from a fresh clone with the patch; matches the released bin apart from the build time.
- **Tested on a real NanoVNA-H.**
