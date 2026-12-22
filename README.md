# NanoVNApe-for-NanoVNA-H
USE AT YOUR OWN RISK & MAKE SURE YOU INSTALL THE CORRECT VERSION

<img width="376" height="288" alt="image" src="https://github.com/user-attachments/assets/7da37ea7-f184-4d2c-bb14-6cce6bb9fb23" />


# NanoVNApe for NanoVNA H

NanoVNApe is a touch-friendly, task-based interface for the 2.8" NanoVNA-H. It is added on top of DiSlord's NanoVNA-D firmware (1.2.52).

Instead of menus, traces and formats, the H starts on a home screen with one tile per job. Each tile walks you through that measurement and shows the results in large, labeled numbers. Every screen is laid out for the H's 320 × 240 display, and the buttons are the same size under your finger as on the H4.

## What it does

- **Antenna:** SWR plot with the dip frequency, 2:1 bandwidth and impedance. Includes a movable marker, a Smith chart, and an **All HF** view that shows the best SWR on every HF band at once.
- **Cable:** loss at common frequencies, length and delay, and distance to fault, with a built-in coax list for velocity factor.
- **Insertion loss:** loss through filters, attenuators and other two-port devices, with minimum loss and 3 dB bandwidth.
- **R + jX:** resistance, reactance, equivalent L or C, and S11 phase, with a jump to X = 0.
- **Calibrate:** a step-by-step OPEN, SHORT, LOAD and THRU wizard for any amateur band or a custom range. Calibrations save to five named slots.
- **Settings:** synthesizer chip (Si5351, MS5351 or SWC5351), coax type, Dark or Light theme, plus Tools: Touch cal, Touch test, Version and DFU.

## How it differs from the H4 version

The H's chip only has room for about 96 KB of code, and stock NanoVNA-D already uses almost all of it. To make NanoVNApe fit, this build leaves some things out:

- **No Expert mode.** The stock menus and trace screen are gone. NanoVNA-Saver on a PC covers anything NanoVNApe doesn't.
- **No SD card saving.** Use NanoVNApe Companion to save S1P and S2P files and screenshots on your computer.
- **101 points at most,** the H's limit. Cable length and fault location reach about 49 m at VF 0.66, or 58 m at VF 0.78.
- **The stock MEASURE menu and a few small stock features are removed.** These include trace smoothing and the serial console.

All USB commands still work, so NanoVNA-Saver and NanoVNApe Companion work as usual. To get the stock features back, flash DiSlord's NanoVNA-D for the H.

## Files

| File | What it's for |
|---|---|
| `NanoVNApe for NanoVNA H V0.1.bin` | The firmware. Flash this to your H. |
| `NanoVNApe for NanoVNA H V0.1 README.md` | The full manual: flashing, every screen, settings, what's left out and why, building, known limits and a hardware test checklist. |
| `NanoVNApe for NanoVNA H Release Notes.md` | What changed in each version, with file checksums. |
| `NanoVNApe Companion for NanoVNA H and H4 V0.7.html` | NanoVNApe Companion: shows the H's screen live on a computer over USB. Click to tap the screen, save screenshots, and save S1P or S2P files. This replaces the SD card on the H. Open it from your disk in Chrome or Edge; nothing to install. Also works with the H4 build. |
| `NanoVNApe for NanoVNA H V0.1.patch` | The source code, as a patch to NanoVNA-D. Only needed to build the firmware yourself. |
| `NanoVNApe for NanoVNA H V0.1.zip` | All of the above in one download. |

## Flashing

1. Put the H in DFU mode: hold the jog switch in while turning it on. The screen stays dark. Once NanoVNApe is installed, you can also use **Settings → DFU**.
2. With `dfu-util` installed, run:

   dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D "NanoVNApe for NanoVNA H V0.1.bin"

3. The H restarts into NanoVNApe.

On Windows, the H's DFU mode first needs the WinUSB driver (one time, with Zadig), or you can use STM32CubeProgrammer. To go back to stock, flash DiSlord's NanoVNA-D release for the H the same way. Saved calibrations survive flashing in both directions.

**This firmware is for the NanoVNA-H (2.8", STM32F072) only.** For the 4" NanoVNA-H4, use NanoVNApe for NanoVNA H4.

## Building from source

    git clone https://github.com/DiSlord/NanoVNA-D.git
    cd NanoVNA-D
    git checkout 794c04b
    git submodule update --init --recursive
    git apply "NanoVNApe for NanoVNA H V0.1.patch"
    make

The result is `build/H.bin`.

## License and credits

GPL version 3 or later, the same as NanoVNA-D. Built on DiSlord's NanoVNA-D, which is based on edy555's original NanoVNA.
