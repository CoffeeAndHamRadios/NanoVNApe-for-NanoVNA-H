# NanoVNApe for NanoVNA H V0.1.3

NanoVNApe is a more user-friendly interface for the NanoVNA, added on top of DiSlord's NanoVNA-D firmware. This is the build for the **NanoVNA-H** (2.8", 320 × 240).

The H boots into a touch-friendly home screen. Each common job (antenna check, cable test, insertion loss, impedance, calibration) is a guided task.

**How it differs from NanoVNApe for the H4.** The H's chip has room for about 96 KB of code; stock NanoVNA-D already uses almost all of it. To fit NanoVNApe, this build has **no Expert mode** (no stock menus or trace screen) and **no SD card saving**, and it drops a few small stock features (section 11). Every NanoVNApe measurement is here, redrawn for the smaller screen. USB commands work from V0.1.3 on, so NanoVNApe Companion and NanoVNA-Saver can be used with it. In V0.1 to V0.1.2 a bug froze the H when either one connected or measured (section 18).

| | |
|---|---|
| Version | V0.1.3 |
| Firmware file | `NanoVNApe for NanoVNA H V0.1.3.bin` |
| Source patch | `NanoVNApe for NanoVNA H V0.1.3.patch` |
| This manual | `NanoVNApe for NanoVNA H V0.1.3 README.md` |
| Release notes | `NanoVNApe for NanoVNA H Release Notes.md` |
| Computer screen | `NanoVNApe Companion for NanoVNA H and H4 V0.7.3.html` (section 13) |
| Based on | DiSlord NanoVNA-D, commit `794c04b` (9 Jul 2026), firmware 1.2.52 |
| Hardware | NanoVNA-H only (STM32F072, 320×240). Never flash it onto an H4: use NanoVNApe for NanoVNA H4. |
| License | GPL version 3 or later, the same as NanoVNA-D |

---

## Contents

1. [Flashing and rollback](#1-flashing-and-rollback)
2. [Home screen](#2-home-screen)
3. [Status bar](#3-status-bar)
4. [Choosing a band or range](#4-choosing-a-band-or-range)
5. [Antenna](#5-antenna)
6. [Cable: loss, length and faults](#6-cable-loss-length-and-faults)
7. [Insertion loss](#7-insertion-loss)
8. [R + jX](#8-r--jx)
9. [Calibration](#9-calibration)
10. [Saved calibrations](#10-saved-calibrations)
11. [What's not on the H build](#11-whats-not-on-the-h-build)
12. [Jog switch](#12-jog-switch)
13. [NanoVNApe Companion: the screen on a computer](#13-nanovnape-companion-the-screen-on-a-computer)
14. [Building from source](#14-building-from-source)
15. [How it works](#15-how-it-works)
16. [Known limits](#16-known-limits)
17. [Hardware test checklist](#17-hardware-test-checklist)
18. [Build history](#18-build-history)

---

## 1. Flashing and rollback

1. Hold the jog switch in while turning the H on. The screen stays dark: that means it's in DFU mode. Or, once NanoVNApe is installed: **Settings → DFU**.
2. From a computer with `dfu-util` installed (for example `brew install dfu-util` on a Mac), run:

   ```
   dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D "NanoVNApe for NanoVNA H V0.1.3.bin"
   ```

3. The H restarts into the NanoVNApe home screen.

The file name contains spaces, so keep the quotes around it in the command. To confirm what's installed: **Settings → Version** shows the line "NanoVNApe V0.1.3 by TheSmokinApe".

**Rollback.** Flash DiSlord's release `.bin` for the NanoVNA-H the same way. That brings back Expert mode, the SD card and the stock features this build leaves out.

**Saved calibrations survive flashing in both directions.** They live in a separate flash area. Slot names (section 10) are ignored by the stock firmware.

**Check the board before flashing.** This file is for the NanoVNA-H (STM32F072, 2.8" screen). Never flash it onto an H4, and never flash an H4 file onto an H.

### Synthesizer chip

One build works with all of them. Depending on the production batch, an H has a Si5351, an MS5351 or an SWC5351 synthesizer generating the test signal. NanoVNA-D handles that with a setting rather than a separate build: on the H, the Si5351 setting uses the frequency plan DiSlord labels for the H version 3.3 boards, and MS5351 the one labelled for version 3.6.

- **Where:** **Settings** on the home screen (section 2): tap Si5351, MS5351 or SWC5351. It applies and saves at once.
- **Flashing keeps it:** the setting lives in the firmware's settings memory, which flashing doesn't erase.
- **Not sure which chip you have?** The board markings or the seller's listing usually say. If readings over parts of the range look noisy or jumpy, the setting may not match the chip; try another, and recalibrate after any change.

---

## 2. Home screen

Six tiles in two columns:

| Tile | Opens |
|---|---|
| **Antenna** | SWR, dip frequency, 2:1 bandwidth and impedance, plus a Smith chart (section 5) |
| **Cable** | Cable loss, length and distance to fault (section 6) |
| **Calibrate** | The step-by-step calibration wizard and the saved calibrations (sections 9 and 10) |
| **Ins. loss** | Loss through a device between CH0 and CH1 (section 7) |
| **R + jX** | Resistance and reactance against frequency, and S11 phase (section 8) |
| **Settings** | Synthesizer chip, coax type, theme and tools (below) |

The H's pixels are almost exactly the size of the H4's (about 0.18 mm), so buttons are the same size under your finger: about 40 to 44 px. The screen just holds less, so labels are shorter than on the H4 and some values use fewer digits. A tile or button highlights while it's pressed and acts when you release it.

---

### Settings

| Setting | Choices | Notes |
|---|---|---|
| **Synthesizer chip** | Si5351, MS5351, SWC5351 | The firmware's own chip setting (section 1). Tapping one applies it and saves it immediately. The note underneath turns amber after a change: recalibrate, because existing calibrations were made with the old setting. |
| **Coax for cable tests** | The coax list from section 6, or a custom VF | Opens the same coax picker as the Cable screens. The choice is saved when you leave the picker, not on every − or + tap. |
| **Theme** | Dark or Light | The button beside the coax row shows the current theme; tap it to switch. It changes every screen at once and is saved straight away. Light is easier to read in bright light or sunlight. |

**Tools.** The stock tools that live in Expert's CONFIG menu on other builds:

| Button | Does |
|---|---|
| **Touch cal** | The stock touchscreen calibration: tap the targets as they appear. Use it if taps land in the wrong place. |
| **Touch test** | The stock touch test: draw on the screen to check alignment. Press the jog switch to finish. |
| **Version** | The stock version screen, including "NanoVNApe V0.1.3 by TheSmokinApe". Tap or press to close. |
| **DFU** | Restarts in firmware update mode for flashing (section 1). Switch off and on to leave it. |

Each tool comes back to Settings when it finishes.

**Where they're stored.** The chip setting is part of the firmware's normal saved configuration. The coax type and theme are kept in spare bytes at the end of the same flash page, which stock firmware never reads. If stock firmware saves the configuration, they go back to their defaults: RG-8X and Dark.

---

## 3. Status bar

Every NanoVNApe screen has the same strip across the top.

- **Left: calibration state.**

  | Dot | Text | Meaning |
  |---|---|---|
  | Green | "CAL slot N" | Slot N is in use and covers the sweep exactly |
  | Amber | "CAL slot N" | The calibration covers the sweep, but its points are interpolated to fit |
  | Green or amber | "CAL not saved" | A calibration is in use but isn't stored in a slot |
  | Red | "NO CAL" | Correction is off |
  | (none) | "CAL in progress" | The wizard is running |

- **Middle:** the current sweep range.
- **Right:** battery voltage. It refreshes when the screen redraws (after each sweep on the measurement screens).

---

## 4. Choosing a band or range

Antenna, Calibrate, Ins. loss and R + jX all start from the **band grid**.

**All HF** is the full-width row at the top. It sweeps 1.8 to 30 MHz in one go, at 101 points. See section 5 for what the Antenna screen shows for it.

**The 15 bands**, below it:

| | | | |
|---|---|---|---|
| 160 m | 80 m | 60 m | 40 m |
| 30 m | 20 m | 17 m | 15 m |
| 12 m | 10 m | 6 m | 2 m |
| 1.25 m | 70 cm | 23 cm | **Custom** |

Each cell shows the band name and its range in MHz. The Calibrate grid's title is just **Calibrate**, with **Saved** at the top right.

The band edges are US allocations; 60 m covers the channel block from 5.330 to 5.405 MHz.

**Sweep.** Picking a band sweeps the band plus a margin of one sixth of the band's width on each side. If the calibration doesn't extend that far, the margins are trimmed to stay inside the calibrated range. All HF has fixed edges, 1.8 and 30 MHz, with no margins.

**All HF and point count.** The H sweeps at most 101 points, so All HF uses 101 points (282 kHz steps). That is coarse: the 60 m and 30 m bands are narrower than one step, and a sharp dip can fall between points. Use All HF to see which bands an antenna works on, then tap a band to measure it properly.

**Green dot.** A band (or All HF) with a green dot already has a saved calibration that covers it. On the Ins. loss grid, the dot only appears when that calibration includes THRU.

**Custom** ("range" in the cell) works the same on every grid. It opens the number keypad for **START**, then **STOP**, then carries on in NanoVNApe. Type the number and finish it with the unit key: **M** for MHz (3.5 then M is 3.5 MHz), **k** for kHz, **G** for GHz, **x1** for Hz. Cancelling either keypad goes back to the grid. If STOP is below START the two are swapped; equal values go back to the grid.

| Grid | After STOP |
|---|---|
| Calibrate | The calibration wizard runs over exactly that range, then you save it to a slot like any band |
| Antenna | The Antenna SWR screen, swept over exactly that range (no margins) |
| Ins. loss, R + jX | Those screens, swept over exactly that range |

A custom range picks its calibration the same way a band does (below), and with none you get the usual prompt. The range is shown in the status bar and on the prompt; screens that name a band say "Range" or "Custom" instead.

**Picking a calibration automatically.** When you pick a band, a custom range, All HF or Cable, the first of these that covers it wins:

1. **The calibration in use, if it isn't saved in a slot:** for example one you've just made in the wizard. It beats every slot, even a narrower one. A wizard calibration you've just saved is also used for the measurement that opens straight afterwards; after that it's an ordinary slot.
2. **The slot you loaded by hand** with **Load** in Saved cals (section 10).
3. **The saved slot with the narrowest range.** On a tie, the slot already in use wins, then the lowest slot number.

Being in use doesn't keep a saved slot on its own. So a wide calibration that got loaded along the way (All HF, or the cable range) no longer blocks a narrower one: pick 40 m after All HF and your 40 m calibration is used, if you have one.

**THRU.** Cable and Ins. loss follow the same order, but only calibrations with THRU count. A hand-loaded slot without THRU is skipped for them, and comes back for Antenna and R + jX.

**The hand-loaded slot** stays chosen until you load another slot, finish the wizard (even if you then tap Don't save), save over or delete that slot. Picking a band it doesn't cover, or using Cable, doesn't clear it: it's used again on the next band it covers. It isn't kept through power-off, and nothing on screen marks it.

**No calibration covers the band.** You get a prompt with two choices:

- **Calibrate**, which runs the wizard for that band.
- **Measure anyway**, which turns correction off and shows NO CAL. It deliberately does not stretch a calibration made for another band. Insertion loss has no "Measure anyway" option, because it can't work without a THRU calibration.

---

## 5. Antenna

Connect the antenna (or its feedline) to **CH0** and pick a band. The calibration needs OPEN, SHORT and LOAD; THRU isn't needed.

### SWR view

**Readout tiles**

| Tile | Meaning |
|---|---|
| **SWR min** | The lowest SWR in the sweep |
| **Dip at, MHz** | Where that lowest SWR falls |
| **2:1 BW, kHz** | The bandwidth over which SWR is 2:1 or better. A ">" prefix means it runs off the edge of the sweep; "none" means SWR never gets down to 2:1. |
| **Z at dip, ohm** | Impedance at the dip, as R ± jX. Decimals are dropped when the value would otherwise need the small font. |

**Plot**

- The band itself is shaded. The margins on either side are not.
- A dashed line marks SWR 2:1. A cyan bar spans the 2:1 bandwidth; its ends are where the SWR curve crosses 2:1.
- A triangle marks the dip.
- The scale tops out at 3, 6 or 11, depending on the minimum SWR.

**Marker.** The screen opens with the marker on the dip, and it follows the dip on every sweep. Press **◀** or **▶** to move it yourself: each press moves one point (1% of the sweep when there are more than 100 points), and the marker then stays where you put it.

- The plot shows it as a dotted line with a ring on the SWR curve and its frequency at the top.
- **SWR min** and **Dip at** stay as the summary of the band, and the triangle still marks the dip.
- The other two tiles change to **SWR, marker** (in cyan) and **Z marker, ohm**.
- **Dip at** shows a small "tap": tap the tile to put the marker back on the dip and have it follow the dip again. With the jog switch, the tile is the last item in the focus order.
- **Smith** opens on the same marker. Moving the marker on the Smith chart also moves it here, and Smith's **Dip** button turns following back on.
- Picking a band again starts with the marker on the dip.

**Buttons:** Back (to the band grid), **◀**, **▶**, **Smith**, **Hold/Run** (pauses or resumes the sweep). No Save: the H build has no SD card support (section 11).

The tile says "Dip" ("Dip at" on the H4), not "Resonant", on purpose. Through a feedline, the lowest-SWR point and the X = 0 point are generally not the same frequency. Use R + jX (section 8) to find X = 0.

### Smith view

- **Chart:** resistance circles at 0.2, 0.5, 1, 2 and 5, the matching reactance arcs, and a dashed cyan circle marking SWR 2:1.
- **Marker panel:** frequency, Z (with |Z| and its angle on the label line, for example "|Z| 54.0Ω 16°"), the equivalent series L or C ("Reactance: resistive" when |X| is under 0.5 ohm), SWR, return loss, and reflection coefficient as magnitude and angle.
- **Buttons:** Back, **SWR**, marker left and right (solid triangles), **Dip** (puts the marker back on the dip).
- **SWR** returns to the screen you came from: a band's SWR view, or the All HF screen. From a band, the marker is shared with the SWR view (see above).
- **Marker steps:** one point per tap, or 1% of the sweep when there are more than 100 points.

**Reflection coefficient (Γ)** is the reflected wave divided by the incident wave. Its magnitude runs from 0 (a perfect 50 ohm match, at the centre of the chart) to 1 (total reflection, at the outer edge). The angle gives the position around the chart.

- SWR = (1 + |Γ|) / (1 − |Γ|)
- Return loss = −20·log₁₀|Γ|
- The 2:1 circle is |Γ| = 1/3.

---

### All HF view

Pick **All HF** on the Antenna grid. It needs a calibration covering 1.8 to 30 MHz; if there isn't one, the prompt offers **Calibrate**, which runs the wizard over that range at 101 points.

- **Plot:** SWR from 1.8 to 30 MHz on a fixed 1 to 4 scale. Each HF ham band is shaded, so you can see which dips land inside a band. A dashed line marks 2:1.
- **Band table:** ten cells, one for each HF band from 160 m to 10 m. Each shows the lowest SWR inside that band. (The H4 also shows the frequency; there's no room on the H. Tap the band to see it.)
  - The SWR is **green** at 2:1 or better, **amber** up to 3:1, and **red** above.
  - 60 m and 30 m are narrower than one 282 kHz step, so they may contain no sweep point at all. Each band also checks the point nearest its centre, so it always gets a reading.
- **Tap a band cell** to zoom in: the normal Antenna screen (SWR and Smith views) opens for that band, at your usual point count. If no calibration covers that band on its own, the All HF calibration is used if it's still loaded, and the status bar dot turns amber because its points are interpolated.
- **Smith** shows the whole 1.8 to 30 MHz sweep on the Smith chart (the same Smith view as section 5). The marker starts on the lowest SWR across all of HF, and the marker buttons step one point (about 280 kHz) at a time. On a multiband antenna the trace makes a loop for each resonance; each loop's closest approach to the centre is that resonance's best match. **SWR** comes back to the All HF screen.
- **Buttons:** Back (to the band grid), **Smith**, Hold/Run.

All HF works on the Ins. loss and R + jX grids too: you get those screens across 1.8 to 30 MHz at 101 points.

---

## 6. Cable: loss, length and faults

### Calibration for cable tests

- The cable tests use a fixed sweep: **2 to 202 MHz with 101 points** (2 MHz steps; the H sweeps 101 points at most). Your previous point count is restored when you leave the Cable screens.
- They need a saved calibration over that range that includes **THRU**.
  - If there isn't one, you get a prompt and **Calibrate** runs the wizard with that range and point count. THRU can't be skipped.
  - Have a short barrel or jumper ready.

### Coax type

Tap the **Coax** tile on either cable screen, or the coax row in Settings, to choose the cable. The choice is remembered across power cycles. The velocity factor (VF) sets how delay converts to length.

| Type | VF | | Type | VF |
|---|---|---|---|---|
| RG-58 | 0.66 | | LMR-240 | 0.84 |
| RG-8X | 0.78 | | LMR-400 | 0.85 |
| RG-213 | 0.66 | | Belden 9913 | 0.84 |
| RG-174 | 0.66 | | LDF4-50 (1/2" Heliax) | 0.88 |
| RG-316 | 0.70 | | **Custom** | 0.50 to 0.99, set with − and + |

### Loss and length (cable from CH0 to CH1)

**Readouts**

| Readout | Meaning |
|---|---|
| **Length** | In metres (large), plus feet when they fit: delay × speed of light × VF |
| **Delay, ns** | Taken from the slope of the measured phase across the whole sweep |
| **Loss, dB** | At 3.5, 14, 28, 50 and 146 MHz (the cells read "3.5M dB" and so on), plus a loss plot across the sweep with faint guide lines at those five frequencies. With 2 MHz steps each figure is the nearest sweep point. |

**Warnings**

- "No signal on CH1" appears when most points show more than 40 dB loss.
- The length reads **"too long"** when the phase changes too fast between points to measure reliably. With 2 MHz steps that happens beyond about 250 ns of delay: roughly 49 m of solid-PE coax (VF 0.66), 58 m at VF 0.78. Longer cables need the H4, or a PC program at more points.

**Buttons:** Back, Hold/Run, **Faults**.

The length is only as accurate as the VF. Real cable often differs from the nominal figure by a few percent; use the custom VF to match a cable whose length you've measured. Loss figures include mismatch loss.

### Faults (cable on CH0 only)

Leave the far end open or shorted to see where the cable ends. Leave the antenna connected if you only want to look for faults along the line.

- **Plot:** reflection in dB (0 to −40) against distance in metres.
- **Events:** the three largest reflections above −30 dB are labelled on the plot with their distance.
  - The largest fills the tiles: distance, its type and its return loss.
  - The other two are listed under the plot.
- **Reflection types:**

  | Type | What it is |
  |---|---|
  | Open or short | A strong reflection: return loss under 10 dB |
  | High Z or low Z | A smaller bump: for example a poor connector, a crushed section or water ingress |

- **Range** steps through 10, 25 and 50 m. It stops at the longest distance this sweep can measure: about 49 m at VF 0.66, or 58 m at VF 0.78.
- **Resolution** is about 0.6 m at VF 0.66: two faults closer together than that merge into one peak.
- **Buttons:** Back (to Cable), Range, Hold/Run.
- The return loss tile reads **RL, dB**.

---

## 7. Insertion loss

Put the device under test between **CH0 and CH1**: for example a filter, attenuator, duplexer or cable. Pick a band, or Custom.

The calibration needs **THRU** over the range. If there isn't one, **Calibrate** runs the wizard with THRU required, then comes straight back to this screen.

**Readout tiles**

| Tile | Meaning |
|---|---|
| **Min, dB** | The lowest loss in the sweep |
| **At, MHz** | Where that lowest loss falls |
| **3dB, kHz** | The width where loss is within 3 dB of the minimum. A ">" prefix means it runs off the edge of the sweep. |
| **Marker, dB** | Loss at the marker |

**Plot**

- Loss in dB, with 0 at the top. The scale is set automatically between 1 and 100 dB.
- A cyan bar marks the 3 dB bandwidth.
- A dotted line with a frequency label marks the marker.

**Buttons:** Back, marker left and right, **Hold/Run**.

---

## 8. R + jX

Connect to **CH0**. The calibration needs OPEN, SHORT and LOAD; without one you can calibrate first, or measure uncorrected.

**Readout tiles (at the marker)**

| Tile | Meaning |
|---|---|
| **R** | Resistance, ohms |
| **jX** | Reactance in ohms, always with its sign |
| **Series L or C** | The equivalent inductance or capacitance. It reads "Reactance ~0" near zero. |
| **Marker** | The marker frequency, MHz |

**Plot:** R (amber) and X (cyan) on one axis that is symmetric about zero. The scale steps through ±10, 25, 50, 100, 250, 500 and 1000 ohms (shown as 1k). At the bottom right of the plot, **|Z|** and its **angle** at the marker, for example "|Z| 54.0Ω  16°".

**|Z| and angle.** |Z| = √(R² + X²) is the impedance magnitude, and the angle = atan(X / R) is its phase: positive for inductive, negative for capacitive, 0 when purely resistive. Handy for chokes, transformers and data sheets that quote |Z|. For antennas, R and X (and SWR) say more: 50 + j0, 30 + j40 and 0 + j50 ohm all have |Z| = 50 ohm, but their SWR on a 50 ohm line is 1.0, 3.0 and infinite.

**X = 0** moves the marker to the next frequency where the reactance crosses zero, and wraps back to the start of the sweep after the last one. That is the true resonance at the calibration plane.

**Buttons:** Back, marker left and right, **Phase**, **X = 0**.

### Phase view

**Phase** switches the same screen to S11 phase; the button then reads **R + jX** and switches back. The view you pick stays chosen until you switch it, also when you change band.

| Tile | Meaning |
|---|---|
| **Phase** | Phase of the reflection coefficient, -180 to +180 degrees, in whole degrees |
| **Refl** | Size of the reflection coefficient, 0 to 1 |
| **Looks** | What the load looks like at the marker: **open** (within 20 degrees of 0), **short** (within 20 degrees of ±180), **inductive** (above 0), **capacitive** (below 0), or **matched** when the reflection coefficient is under 0.1 and the phase means little |
| **Marker** | The marker frequency, MHz |

**Plot:** phase from +180 (top) to -180 (bottom), with a solid line at 0 and dashed lines at ±90. The top half is inductive and the bottom half capacitive. Where the phase passes ±180 it wraps from the bottom edge to the top edge; the trace just breaks there, with no vertical line.

**0/180** moves the marker to the next point where the phase crosses 0 (looks open) or wraps at ±180 (looks short). These are the same frequencies as X = 0, because the reactance changes sign exactly where the phase does, so both buttons use the same search.

**Use: cutting a stub or phasing line.** With the far end open, a quarter-wave line looks like a short at the input, so the phase wraps through ±180 at the frequency it's cut for; a half-wave line looks open, 0 degrees. Trim until **0/180** lands where you want it.

---

## 9. Calibration

### Starting the wizard

- From the **Calibrate** tile, pick a band, **All HF** (1.8 to 30 MHz at 101 points), or **Custom** to type in a START and STOP frequency.
- Any prompt that offers **Calibrate** also starts it, already set up for that task.

### Steps

1. **OPEN** on CH0
2. **SHORT** on CH0
3. **LOAD** on CH0
4. **THRU**: CH0 joined to CH1 with a short barrel

Each step shows a connection sketch and one instruction.

- **Measure** shows "Measuring..." while it runs, then moves to the next step.
- **Back** goes back one step so you can redo it.
- **Skip** appears on THRU for antenna and R + jX work. It's hidden when THRU is required (Cable and Ins. loss).
- **Cancel (X)** leaves the wizard. If you had already measured something, it reloads the slot that was in use before you started.

The wizard measures with the same firmware routines as the stock CALIBRATE menu, so the results are identical.

### Save screen

- It shows the band, range, number of points and which standards were measured.
- **Choosing a slot:** step through slots with the arrows.
  - The default is a slot that already holds this exact range; failing that, the first empty slot; failing that, slot 0.
  - Each slot is labelled **slot is empty**, **updates ...** (same range) or **replaces ...** in red (different range).
  - Updating a named slot keeps its name.
- **Save** stores the calibration and goes straight to the measurement it was made for.
- **Don't save** keeps the calibration in use without storing it; the status bar shows "CAL not saved".

---

## 10. Saved calibrations

On the Calibrate band grid, tap **Saved** (top right).

### The list

- One cell per slot, 0 to 4: the H has five slots.
- Each cell shows the name (or "Slot N"), then the range, point count, and "THRU" if the calibration includes it.
- The slot in use has a green border and dot. The cell after the last slot shows what's in use now.

### Slot screen

- **Load:** makes this slot the calibration in use, and the one NanoVNApe picks for every band it covers, ahead of narrower slots (section 9).
- **Save current:** stores the calibration in use here.
  - Over a different range, you're asked to confirm first, and the name is cleared.
  - Over the same range, the name is kept.
- **Rename:** opens the text keypad, up to 18 characters.
- **Delete:** asks first, then erases just this slot. If it was the slot in use, that calibration stays loaded and shows as "not saved". If a slot you loaded by hand also covers the band, that one is used instead.
- Buttons that don't apply are greyed out. On an empty slot, only Save current works.

### Names and compatibility

- Names are stored in spare bytes at the end of each slot (32 of the 1,892 that are free on the H). The stock firmware never reads them, so slots stay interchangeable with stock NanoVNA-D.
- A slot saved from stock firmware loses its name.
- Renaming rewrites the slot's last 2 KB flash page. If power is lost during those few milliseconds, that slot shows as empty; the other slots are unaffected.

---

## 11. What's not on the H build

The H has room for about 96 KB of code. Stock NanoVNA-D uses 94.7 KB of it and NanoVNApe needs about 40 KB on this chip, so these had to go:

| Left out | Saves | Instead |
|---|---|---|
| **Expert mode**: the stock menus and trace screen (traces, markers, formats, display settings, the stock CALIBRATE menu) | about 17 KB | NanoVNApe's screens for measuring; NanoVNA-Saver on a PC for anything else |
| **SD card**: S1P and S2P saving, screenshots, the file browser, loading files | about 9.5 KB | Save S1P, S2P and screenshots from NanoVNApe Companion (section 13), or use NanoVNA-Saver |
| **The stock MEASURE menu**: LC matching, S21, cable and resonance measurements | 7.7 KB | NanoVNApe's Ins. loss, Cable and R + jX screens |
| Trace smoothing, the serial console, grid values, flipping the display, RLE screenshots | about 2.5 KB | |

**What stays:**

- **The USB commands**, except those of the features left out above. What was checked with V0.1.3, on a simulated H:
  - **NanoVNApe Companion:** connecting, live screen, taps, and the sweep data commands behind Save S1P and S2P.
  - **NanoVNA-Saver** (its own code for talking to the NanoVNA): detecting the H, sweeping and reading S11 and S21, and screenshots.
  - **NanoVNA-App:** not tested.
- **Touch calibration, touch test, the version screen and DFU**, now under **Settings** (section 2).
- **The sweep engine, calibration maths and synthesizer settings**, unchanged from NanoVNA-D.

To get any of the stock features back, flash DiSlord's NanoVNA-D for the H (section 1). Your saved calibrations carry over.

---

## 12. Jog switch

- **Up/down** moves a highlight between the buttons and tiles on the current screen.
- **Press** acts on the highlighted item.

It works on every NanoVNApe screen. Buttons that don't apply are skipped.

---

## 13. NanoVNApe Companion: the screen on a computer

`NanoVNApe Companion for NanoVNA H and H4 V0.7.3.html` shows the screen live on a computer over USB, in Chrome or Edge. Click the picture to tap the screen. It works on both the H and the H4, and tells them apart by the size of the screen it receives (320 × 240 for the H).

- Open the file from your disk in Chrome or Edge on a Mac, Windows, Linux or ChromeOS computer. Nothing to install. Safari, Firefox and iPhone or iPad aren't supported.
- Close NanoVNA-Saver first: only one program can use the USB port at a time.
- Click **Connect** and pick the NanoVNA. The whole screen loads, then follows the H live.
- **Save PNG** saves a 320 × 240 screenshot. On the H this is the way to keep a picture of a result, since there's no SD card.
- **Save S1P** and **Save S2P** save the sweep the H is showing as a Touchstone file, with its calibration applied: S1P holds S11; S2P holds S11 and S21 (S12 and S22 are written as 0, as the NanoVNA's own S2P files do). S21 means something only with a THRU calibration, so use S2P on the Cable and Ins. loss screens. The file name is "NanoVNApe sweep" plus the date and time. Keys: **P** for S1P, **T** for S2P.
- While saving, the page pauses live updates for about a second, reads the sweep with the stock commands `frequencies`, `data 0` and `data 1`, then fetches the whole screen again. It waits for the sweep in progress to finish first, so the file always holds one whole sweep.
- The jog switch has no remote command: click the on-screen buttons instead.

The Companion needs firmware V0.1.3 or later on the H: V0.1 to V0.1.2 freeze when it connects. V0.1.3 was checked with it on a simulated H: the picture matches the screen exactly on connecting and after taps, and the sweep data commands answer in full.

---

## 14. Building from source

```
git clone https://github.com/DiSlord/NanoVNA-D.git
cd NanoVNA-D
git checkout 794c04b
git apply "NanoVNApe for NanoVNA H V0.1.3.patch"
make
```

The default target is the NanoVNA-H (F072); the result is `build/H.bin`. The tools are `arm-none-eabi-gcc` (13.2.1 was used) and `make`.

The same patch also builds the H4 (`export TARGET=F303; make`, giving `build/H4.bin`). That is NanoVNApe V0.7.3 for the H4; the V0.1.3 fix applies only to the H. For an H4, use the H4 release files.

### Files the patch changes

| File | Change |
|---|---|
| `simple_ui.c` | New: all NanoVNApe screens, with layouts for 480 × 320 (H4) and 320 × 240 (H) |
| `ui.c` | NanoVNApe mode and keypad hooks. On the H build, NanoVNApe replaces the stock menu and trace-screen handlers. |
| `plot.c` | Hands each finished sweep to NanoVNApe. On the H build, no stock trace drawing. |
| `main.c` | Starts NanoVNApe at power-on; version line; sets up the USB command queue when the serial console is left out (the V0.1.3 fix) |
| `si5351.c`, `si5351.h` | The ZeeTK synthesizer setting, used on the H4 |
| `nanovna.h` | NanoVNApe switches. On the H build, turns off Expert mode, the SD card and the features in section 11. |
| `data_storage.c` | After `config_save()`, writes NanoVNApe's settings back into the spare end of the config page |

### Size

| | Stock 1.2.52 for the H | NanoVNApe for NanoVNA H V0.1.3 |
|---|---|---|
| Code (96 KB available) | 94,748 B | 95,120 B (about 3.1 KB left) |
| RAM, data + bss (16 KB) | 16,576 B | 16,576 B (unchanged) |

---

## 15. How it works

**One source, two screens.** The screens are written once. A layout switch picks positions and sizes for 480 × 320 (H4) or 320 × 240 (H), and shorter labels on the H. The H uses the firmware's 6 × 10 font (the H4 uses 7 × 11).

**No Expert on the H.** NanoVNApe's handlers replace the stock screen handlers, and the stock trace drawing is skipped, so the linker leaves out the stock menus and trace screen. The stock tools NanoVNApe still offers (touch calibration and test, version, DFU) are called directly from Settings.

**Drawing**

- NanoVNApe takes over the whole screen. The sweep keeps running in the background.
- The plots are drawn in vertical strips through the firmware's existing 4 KB drawing buffer, so there's no frame buffer, no flicker and no extra RAM.
- Sweep updates repaint only the values and the plots, not the frames around them.

**Smith grid.** Each pixel's distance to every grid circle is worked out on the fly using a property of the Smith chart, with no square roots.

**Cable delay.** A least-squares fit of the phase slope across the whole sweep.

**Fault location**

- A lowpass time-domain transform of the S11 data. On the H the sweep runs in 2 MHz steps starting at 2 MHz, so the readings line up in time.
- The reading at 0 Hz is extrapolated from the first two points, and the data is tapered smoothly to zero at the top frequency.
- Peaks are located more precisely than one plot column by fitting a curve across the top of each peak, then labelled open or short (or high Z or low Z) by the sign of the reflection.
- Small bumps within 1.5 m of a much larger reflection, more than 20 dB weaker, are ignored: the processing itself creates those beside every big peak.

**Calibration.** The wizard calls the firmware's own routines for measuring each standard, finishing the calibration and saving it.

---

## 16. Known limits

**H build**

- No Expert mode and no SD card (section 11).
- 101 points at most: All HF has 282 kHz steps, and cable length and fault location reach about 49 m at VF 0.66 (58 m at VF 0.78).
- Five calibration slots: the H's flash holds five.
- The All HF cells show the best SWR but not its frequency; tap the band for that.
- Phase is shown in whole degrees.

**Tested on a real H.** It was also checked on the PC simulator at 320 × 240 with the H's font: the layout, every button reachable by touch and by the jog switch, nothing drawn off screen, and the measurements.

**Settings and stock firmware**

- The coax type and theme go back to their defaults (RG-8X, Dark) if stock NanoVNA-D firmware saves its configuration.

**Display**

- The battery reading only refreshes when the screen redraws.

**Markers**

- They step one tap at a time, with no hold-to-repeat.

**Bands and ranges**

- The band presets are US allocations only.
- The cable tests use a fixed 2 to 202 MHz range, and All HF a fixed 1.8 to 30 MHz range.

**Calibration**

- The wizard doesn't offer isolation.
- When every slot is full and none matches, the save screen defaults to slot 0. The red "replaces" label is the safeguard.
- Calibrating, saving or recalling over USB (from a PC program) doesn't clear the hand-loaded slot; only NanoVNApe's own buttons do.
- Nothing on screen shows which slot is the hand-loaded one.

---

## 17. Hardware test checklist

**Basics**

1. Flash, and check the home screen shows six tiles. **Settings → Version** shows "NanoVNApe V0.1.3 by TheSmokinApe".
2. **Settings → Touch cal**: complete it and check taps land where you press. **Touch test** draws where you drag.
3. Pick the synthesizer chip your H has (section 1). Power-cycle and check it's kept.
4. Every button and tile responds to a tap and to the jog switch, and nothing is cut off at the screen edges.

**Calibration and antenna**

5. Calibrate 40 m (OPEN, SHORT, LOAD) and save to slot 0. Power-cycle: 40 m shows a green dot.
6. Antenna on 40 m with a 50 ohm load: SWR near 1.0.
7. With an antenna: the dip, 2:1 bandwidth and Z make sense; ◀ ▶ move the marker; tapping **Dip** returns it to the dip.
8. **Smith** shows the same marker. **SWR** returns.
9. All HF: calibrate it, then compare the band cells with the individual bands; tap a cell to zoom in.

**Cable**

10. Calibrate the cable range (THRU required). With a known cable from CH0 to CH1, the length matches within a few percent once the VF is right.
11. **Faults** with the far end open shows a peak at the cable's length.

**Insertion loss and R + jX**

12. Ins. loss through a known attenuator reads its value.
13. R + jX on a 50 ohm load reads about 50 + j0. **Phase** and **0/180** work on an open stub.

**Slots and settings**

14. Saved cals: name a slot, load it, delete one (it asks first).
14a. Calibration choice: save an All HF calibration and a 40 m one. Run All HF, go back and pick 40 m: the status bar shows the 40 m slot. Then **Load** the All HF slot by hand and pick 40 m: All HF stays in use.
14b. R + jX and Smith view: |Z| and the angle match √(R² + X²) and atan(X / R) for the R and jX shown.
15. **Theme → Light**, power-cycle: still Light.
16. **Settings → DFU**: the H enters DFU, and flashing works from there.

**Companion**

17. Connect in Chrome: the page shows a 320 × 240 screen and follows the H live. Clicks tap the screen. Save PNG, Save S1P and Save S2P work.
17a. NanoVNA-Saver: connect and run a sweep. The H keeps responding to taps afterwards.

**General**

18. Note any screen that feels slow, especially Smith and Faults.

---

## 18. Build history

| Version | What changed |
|---|---|
| H V0.1 | First NanoVNApe for the NanoVNA-H, built from NanoVNApe V0.6 for the H4. Every screen laid out for 320 × 240. No Expert mode and no SD card, to fit the H's 96 KB; touch calibration, touch test, version and DFU moved into Settings. All HF and the cable tests use 101 points (cable sweep 2 to 202 MHz). Five slots. NanoVNApe Companion detects the H's screen size. |
| H V0.1.1 | Calibration choice, same rule as NanoVNApe for SAA-2N and NanoVNApe V0.7.1 for the H4: an unsaved calibration in use wins, then a slot loaded by hand, then the narrowest saved slot. A wide calibration loaded along the way (All HF, cable) no longer blocks a narrower one, and a hand-loaded slot beats one whose slot was deleted. |
| H V0.1.2 | \|Z\| and its phase angle at the marker: on the R + jX plot (bottom right) and beside Z in the Smith view's marker panel. |
| **H V0.1.3** | Fixes a freeze over USB: NanoVNApe Companion, and NanoVNA-Saver when sweeping, no longer lock up the H. |

The H4 history (CP1 to V0.6) is in the H4 README and release notes.
