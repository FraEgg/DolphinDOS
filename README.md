<p align="center"><img src="assets/Multi-Speeder_Logo.png" alt="Multi-Speeder logo" width="320"></p>

# DolphinDos26

**Drive firmware, C64, C128 and VIC-20 kernal and tools for the Commodore 1541, the 1541/1571 Switchless 8x Multi-Floppy-Speeder V3 (512 KB) in the 1541 and in the 1571 of the C128DCR, and the Commodore 64 Ultimate.**

**Language:** [English](#english) · [Deutsch](#deutsch)

| | English | Deutsch |
|---|---|---|
| Multi-Speeder V3 manual | [PDF](manuals/en/DolphinDos26_Manual.pdf) | [PDF](manuals/de/DolphinDos26_Handbuch.pdf) |
| C64 Ultimate / DolphinDOS 2 hardware manual | [PDF](manuals/en/DolphinDos26UL_Manual.pdf) | [PDF](manuals/de/DolphinDos26UL_Handbuch.pdf) |
| JiffyDOS manual (JiffyDOS 6.01, new edition) | [PDF](manuals/en/JiffyDOS_Manual.pdf) | [PDF](manuals/de/JiffyDOS_Handbuch.pdf) |
| 1571 Multi-Speeder V3 manual (C128DCR: hardware, build, BOM) | [PDF](manuals/en/MultiSpeederC128DCR-1571_Manual.pdf) | [PDF](manuals/de/MultiSpeederC128DCR-1571_Handbuch.pdf) |
| 1571 Multi-Speeder V3 manual (external 1571: hardware, parallel cable, build, BOM) | [PDF](manuals/en/MultiSpeeder1571_Manual.pdf) | [PDF](manuals/de/MultiSpeeder1571_Handbuch.pdf) |
| 1541 Multi-Speeder V3 manual (1541 and 1541-II: hardware, parallel cable, build, BOM) | [PDF](manuals/en/MultiSpeeder1541_Manual.pdf) | [PDF](manuals/de/MultiSpeeder1541_Handbuch.pdf) |
| Technical notes | [docs/en](docs/en) | [docs/de](docs/de) |

**Hardware projects / Hardware-Projekte:**

| Project / Projekt | Repository |
|---|---|
| Multi-Speeder project (entry page) / Multi-Speeder-Projekt (Einstieg) | [github.com/FraEgg/Switchless-Multi-Speeder-Project](https://github.com/FraEgg/Switchless-Multi-Speeder-Project) |
| SpeedDos26 (sub-project / Unterprojekt): kernals and drive firmware for the SpeedDOS parallel cable | [github.com/FraEgg/SpeedDOS](https://github.com/FraEgg/SpeedDOS) |
| Switchless 8x Multi-Floppy-Speeder V3 for the 1541 / für die 1541 | [github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1541](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1541) |
| Switchless 8x Multi-Floppy-Speeder V3 for the C128DCR (1571) / für den C128DCR (1571) | [github.com/FraEgg/Switchless-Multi-Speeder-Commodore-C128DCR-1571](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-C128DCR-1571) |
| Switchless 8x Multi-Floppy-Speeder V3 for the external 1571 / für die externe 1571 | [github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1571](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1571) |

> **Status:** The C64 kernal, also as C64 II ROM, the DolphinDos26 and DolphinDos26DD2 firmware for the 1541 Multi-Speeder and MS-FASTCOPY run on real hardware. Reports from real hardware are very welcome.

---

# English

## What is this?

DolphinDos26 (DD26) is a further development of **DolphinDOS 3.0** by Günther Jilg and Jan Bubela. The number stands for the year 2026. It stays compatible in daily use with DolphinDOS 3.0: parallel transfer, track cache, the `@` and `X` commands, the 40-track format and the function keys work as before.

The project consists of eight parts:

| Part | What it does | Runs on |
|---|---|---|
| **DolphinDos26** | Drive firmware that uses the 512 KB RAM of the Multi-Speeder | 1541 with Switchless Multi-Speeder V3 |
| **DolphinDos26UL** | Reduced firmware with the parallel cable on VIA1 | C64 Ultimate; real 1541 with DolphinDOS 2 hardware |
| **DolphinDos26DD2** | All functions of DolphinDos26, but with the parallel cable on VIA1 like DolphinDos26UL | 1541 with Switchless Multi-Speeder V3 |
| **C64DolphinDos26** | C64 kernal that combines DolphinDOS parallel, JiffyDOS and standard serial | C64, C64 II, and C128 in C64 mode |
| **C128DolphinDos26** | C128 kernal with the same protocols, an `@` wedge and the function keys of the C64 kernal | C128 in C128 mode |
| **VIC20DolphinDos26** (new) | VIC-20 kernal with DolphinDOS parallel, JiffyDOS and standard serial, the `@` wedge and the function keys of the C64 kernal; PAL and NTSC | VIC-20 (VC20) |
| **C1571DolphinDos26** | Drive firmware for the 1571 with all DolphinDos26 functions and double-sided disks | 1571 with 1571 Multi-Speeder V3 (external 1571 and C128DCR) |
| **MS-Tools** | C64 programs for testing and copying | C64 mode, with the firmware above |

<p align="center"><img src="assets/01_startbild.png" alt="Boot screen of the DolphinDos26 kernal" width="480"></p>

## Which files do I need?

| Your hardware | Drive ROM | C64 kernal | Manual |
|---|---|---|---|
| **1541 with Switchless Multi-Speeder V3** (512 KB, 6821 PIA) | [`1541DolphinDos26.bin`](rom/1541DolphinDos26.bin?raw=true) | [`C64DolphinDos26.bin`](rom/C64DolphinDos26.bin?raw=true) | [Manual](manuals/en/DolphinDos26_Manual.pdf); [1541 manual](manuals/en/MultiSpeeder1541_Manual.pdf); hardware and EPROM template: [repository](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1541) |
| **Commodore 64 Ultimate** (emulated drive) | [`C1541_DOLPHINDOS26UL.bin`](rom/C1541_DOLPHINDOS26UL.bin?raw=true) | [`C64DolphinDos26.bin`](rom/C64DolphinDos26.bin?raw=true) | [UL manual](manuals/en/DolphinDos26UL_Manual.pdf) |
| **Real 1541 with DolphinDOS 2 hardware** (VIA1 cable, 8 KB RAM) | [`C1541_DOLPHINDOS26UL.bin`](rom/C1541_DOLPHINDOS26UL.bin?raw=true) | [`C64DolphinDos26.bin`](rom/C64DolphinDos26.bin?raw=true) | [UL manual](manuals/en/DolphinDos26UL_Manual.pdf) |
| **1541 with Switchless Multi-Speeder V3 and SpeedDOS-style cable** (512 KB, VIA1 cable) | [`C1541_DOLPHINDOS26DD2.bin`](rom/C1541_DOLPHINDOS26DD2.bin?raw=true) | [`C64DolphinDos26.bin`](rom/C64DolphinDos26.bin?raw=true) | [Manual](manuals/en/DolphinDos26_Manual.pdf), chapter 8; differences in the [firmware notes](docs/en/firmware-source-notes.md#dolphindos26dd2-multi-speeder-v3-with-speeddos-parallel-cable) |
| **C128DCR with 1571 Multi-Speeder V3** (512 KB, 6821 PIA) | [`C1571_DOLPHINDOS26.bin`](rom/C1571_DOLPHINDOS26.bin?raw=true), bank 4 | [`C128DolphinDos26-US.BIN`](rom/C128DolphinDos26-US.BIN?raw=true) or [`C128DolphinDos26-DE.BIN`](rom/C128DolphinDos26-DE.BIN?raw=true) (C128 mode), [`C64IIDolphinDos26.bin`](rom/C64IIDolphinDos26.bin?raw=true) (C64 mode) | [Manual](manuals/en/DolphinDos26_Manual.pdf), chapter 9; [1571 manual](manuals/en/MultiSpeederC128DCR-1571_Manual.pdf); [1571 notes](docs/en/c1571-firmware.md); hardware: [repository](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-C128DCR-1571) |
| **External 1571 with 1571 Multi-Speeder V3** (512 KB, 6821 PIA, parallel cable to the user port) | [`C1571_DOLPHINDOS26.bin`](rom/C1571_DOLPHINDOS26.bin?raw=true), bank 4 (EPROM template with CBM DOS 310654-05 in the hardware repository) | [`C64DolphinDos26.bin`](rom/C64DolphinDos26.bin?raw=true) or [`C64IIDolphinDos26.bin`](rom/C64IIDolphinDos26.bin?raw=true) (C64); on the C128 [`C128DolphinDos26-US.BIN`](rom/C128DolphinDos26-US.BIN?raw=true) or [`C128DolphinDos26-DE.BIN`](rom/C128DolphinDos26-DE.BIN?raw=true) plus `C64IIDolphinDos26.bin` | [1571 manual](manuals/en/MultiSpeeder1571_Manual.pdf); [1571 notes](docs/en/c1571-firmware.md); hardware: [repository](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1571) |

**C64 II (short board):** BASIC and kernal share one ROM chip. Use [`C64IIDolphinDos26.bin`](rom/C64IIDolphinDos26.bin?raw=true) (16 KB) there instead of `C64DolphinDos26.bin`. It holds the unchanged BASIC 901226-01 at offset `$0000` and the kernal at offset `$2000`.

**C128:** For C128 mode use [`C128DolphinDos26-US.BIN`](rom/C128DolphinDos26-US.BIN?raw=true) (16 KB, international and USA) or [`C128DolphinDos26-DE.BIN`](rom/C128DolphinDos26-DE.BIN?raw=true) (16 KB, with the German DIN keyboard driver: the CAPS LOCK key is the ASCII/DIN key) in place of the kernal ROM 318020 (screen editor, Z80 part and kernal). For C64 mode the C128 has the same combined BASIC/kernal ROM 251913 as the C64 II, so `C64IIDolphinDos26.bin` fits there. Both work with all drive ROMs in the table above. In the 8-bank EPROM of the C128DCR kernal switcher (U32), only the upper half of each 64 KB bank is used: the C64 mode at `$8000`–`$BFFF` (`C64IIDolphinDos26.bin`) and the C128 kernal at `$C000`–`$FFFF` (`C128DolphinDos26-DE.BIN`); `$0000`–`$7FFF` stays free. The C128 BASIC is not in U32.

**VIC20/VC20:** [`VIC20DolphinDos26PAL.bin`](rom/VIC20DolphinDos26PAL.bin?raw=true) (8 KB, PAL) replaces the kernal ROM 901486-07, [`VIC20DolphinDos26NTSC.bin`](rom/VIC20DolphinDos26NTSC.bin?raw=true) (8 KB, NTSC) the kernal ROM 901486-06. Both work with all drive ROMs in the table above, with JiffyDOS drives and with SD2IEC. A parallel cable for the C64 does not fit the VIC-20 unchanged: the wire from pin 8 of the user port must go to pin M. See the [manual](manuals/en/DolphinDos26_Manual.pdf), chapter “VIC20/VC20”, and the [VIC-20 notes](docs/en/vic20-kernal.md).

> **The drive ROMs are not interchangeable.** DolphinDos26 transfers over the PIA of the Multi-Speeder, DolphinDos26UL and DolphinDos26DD2 over VIA1. With the wrong ROM the parallel transfer hangs.

## Features

### DolphinDos26 (Multi-Speeder V3)

- Read whole disks (35 or 40 tracks) into the drive RAM and write them to any number of target disks without transferring data to the C64 (`CDR`/`CDW`).
- A RAM disk: drive 8 works directly from memory (`CDM1`/`CDM2`).
- Faster read and write routines, faster write-back of the directory track, real error messages instead of blanket errors.
- `CDW` only writes a RAM side that has been filled before (with `CDR`, MS-FASTCOPY or by formatting the RAM disk); otherwise it reports `74,DRIVE NOT READY` and leaves the disk untouched. A side that has not been filled behaves as a RAM disk like an unformatted disk.
- Validate and scratch read the directory from the track cache without returning to track 18 after every file; validate is a good 10 % faster.
- A fixed programming interface for C64 programs (MS-Addon-API).

### C64DolphinDos26 kernal

- Three protocols in one kernal: DolphinDOS parallel, JiffyDOS and standard serial. For each access it picks the fastest method the addressed device supports, without any switching.
- Shows the transfer type while loading: `LOADING DD:` for DolphinDOS parallel, `LOADING JD:` for JiffyDOS.
- Function keys for SD2IEC to change directories and disk images and to load directly from the directory.
- `@8` to `@11` (in general `@0` to `@19`) set the default device for the `@` commands and for `LOAD`/`SAVE` without a device number.
- CTRL-D changes to the next drive that is present (devices 8 to 19) and shows its number, as with JiffyDOS; F7 shows the directory.
- Also tested with S-JiffyDOS 1541 (SJD41), an extension of the JiffyDOS ROM for the 1541 by Jochen Adler that the kernal addresses like a JiffyDOS drive. Further information: [S-JIFFYDOS 1541 (funet.fi / zimmers.net)](https://bio.nic.funet.fi/pub/cbm/c64/diskutil/misc/s-jiffydos1541.html), [Commodore News: SJD41 (2013)](https://www.commodore-news.com/news/item/2755/en/mobile), [RetroTechCollection: JiffyDOS Kernal Upgrade](https://wiki.retrotechcollection.com/JiffyDOS_Kernal_Upgrade).
- Saves and loads game states of programs with their own interrupt handler completely (for example Eye of the Beholder), which the original DolphinDOS 2/3 kernal aborts.

### C128DolphinDos26 kernal

- The protocols of the C64 kernal in C128 mode: DolphinDOS parallel, JiffyDOS (also block-wise fast loading into any memory bank) and standard serial. Burst drives such as the 1571 keep the Commodore fast mode.
- `LOADING DD:` / `LOADING JD:`, and below the BASIC boot message the DolphinDos26 lines with `PAL SYSTEM` or `NTSC SYSTEM`.
- `@` wedge: `@` (status), `@command`, `@$` (directory without losing the program), `@8` to `@19` (default device, also for `LOAD`/`SAVE` without a device number); CTRL-D changes to the next drive that is present.
- Function keys as with the C64 kernal, including the SD2IEC keys on the C= level, so nothing has to be relearned when switching modes. F1 to F8 can still be changed with `KEY`.
- Contains the Commodore fixes of 318020-05 that the original Dolphin C128 kernal lacks, for example `BOOT"file"`, CAPS LOCK Q and DMA into all memory banks.
- Technical details: [docs/en/c128-kernal.md](docs/en/c128-kernal.md).

### VIC20DolphinDos26 kernal (new)

- The protocols of the C64 kernal on the VIC-20: DolphinDOS parallel (block transfer), JiffyDOS (also block-wise fast loading) and standard serial. On every access the kernal chooses the fastest method the device supports.
- `LOADING DD:` / `LOADING JD:` with the address range, and a power-on screen with `DOLPHINDOS26  VIC-20` and `PAL` or `NTSC`.
- `@` wedge as on the C64: `@` (status), `@command`, `@$` (directory without losing the program), `@8` to `@19` (default device, also for `LOAD`/`SAVE`/`VERIFY` without a device number); CTRL-D changes to the next drive that is present.
- Function keys as with the C64 kernal, including the SD2IEC keys on the C= level; `&` restores them, `&"name"` loads your own assignment, `&*` brings back a program deleted with `NEW`.
- `SYS$hex`, additional CTRL keys of the editor (delete parts of a line, tabulator, key repeat, screen print), halting the scrolling with CTRL and C=, reset keys, `VERIFY` stops at the first difference.
- The parallel cable uses VIA 1 at the user port: data on the same pins as on the C64, the acknowledge line on pin M instead of pin 8.
- Cassette and kernal RS-232 are removed. Not everything of the C64 kernal fits into the 8 KB; the differences are listed in the notes.
- Technical details: [docs/en/vic20-kernal.md](docs/en/vic20-kernal.md).

<p align="center">
<img src="assets/vic_01_startbild.png" alt="Power-on screen of the VIC-20 kernal DolphinDos26" width="400">
</p>
<p align="center"><em>VIC-20 with the DolphinDos26 kernal: power-on screen</em></p>

### C1571DolphinDos26 (1571 Multi-Speeder V3, C128DCR)

- DolphinDos26 for the internal 1571 of the C128DCR: parallel transfer, track cache, `CDR`/`CDW`, the RAM disk `CDM` and the MS-Addon-API as on the 1541, in C128 and in C64 mode.
- **Double-sided disks:** `CDRD` reads both sides into the two RAM sides, `CDWD` writes them back, `CDMD` turns both RAM sides into one double-sided RAM disk (tracks 1 to 70).
- `CDW1`, `CDW2` and `CDWD` only write what has been filled before, as on the 1541. A double-sided disk in RAM counts as a whole: `CDWD` and `CDMD` need one, and its back side alone cannot be written with `CDW2`.
- Validate and scratch read the directory from the track cache, as on the 1541; validate is about 15 % faster.
- The MS-Addon-API accepts side 3 for a double-sided disk; table and version are unchanged, so the MS-Tools keep working (C128 in C64 mode).
- Replaces bank 4 of the 1571 Multi-Speeder EPROM, switched with `4@RNROM`; in the EPROM templates, banks 1 and 2 hold the Commodore DOS, bank 3 the original DolphinDOS 3, banks 5 and 6 SpeedDos26 and banks 7 and 8 the Commodore DOS again. JiffyDOS is not part of any template; bank 7 is the recommended place for your own licensed JiffyDOS ROM.
- Technical details: [docs/en/c1571-firmware.md](docs/en/c1571-firmware.md).

#### Clock of the 1571, fast loaders and 1541 floppy code

The 1571 can run at 1 MHz like a 1541 or at 2 MHz. Like the original DolphinDOS 3, **C1571DolphinDos26 always runs at 2 MHz**, also when the C128 is in C64 mode (the Commodore ROM uses 1 MHz there). DolphinDOS needs it for its track cache; the parallel transfer uses a handshake and does not depend on the clock.

Fast loaders, copy programs and other 1541 floppy code that load their own code into the drive (`M-E`, `B-E`, `U3`–`U8`, `&`) and rely on exact timing run twice as fast at 2 MHz and may fail. For them:

| Command | Clock | Effect |
|---|---|---|
| `@X-` | 1 MHz | DolphinDOS off (no track cache, no parallel transfer); the drive behaves like a 1571 with Commodore ROM in 1541 mode. Survives a drive reset. |
| `@X+` | 2 MHz | DolphinDOS on again with all functions |
| `@I:1@RNROM` | 1 MHz | Commodore ROM 1571CR for programs that expect an unmodified drive; back with `@I:4@RNROM` |

### DolphinDos26UL

- Parallel transfer on the C64 Ultimate, which only emulates the SpeedDOS-style cable on VIA1, using the parallel routines of DolphinDOS 2.0.
- Clean cold start even if the drive RAM holds random values at power-on.
- Fixed head phase when formatting.
- No soldering and no EPROM programmer on the C64 Ultimate: drive ROM, kernal, drive RAM and cable are set in its menu.

## MS-Tools

The disk image [`ms-tools.d64`](ms-tools/ms-tools.d64?raw=true) holds all tools; `MS-15SECCOPY` is also available on its own disk [`ms-15seccopy.d64`](ms-tools/ms-15seccopy.d64?raw=true). The single programs are also in [`ms-tools/prg`](ms-tools/prg). Each one loads like a BASIC program:

```
LOAD"MS-DIAG",8
RUN
```

| Tool | Build | Purpose |
|---|---|---|
| `MS-DIAG` | 31 | Diagnostics for the Multi-Speeder: memory test of the 512 KB SRAM (64 banks, 4 patterns), parallel test (PIA or VIA1, all eight data lines), Multi-Speeder test (MS-Addon-API, switching of the ROM banks 1 to 8, CDR/CDW and RAM disk with a test disk, with speed measurement) and burn-in with 1 to 99 runs |
| `MS-STRESS` | 2 | Endurance test of the two RAM disks (`@CDM1`, `@CDM2`) and of the data transfer: writes random data with SAVE, reads them back with LOAD and compares byte by byte; counts wrong bytes and shows which data bits flipped. Needs the Multi-Speeder; overwrites both RAM disks, the disk in the drive is not touched |
| `MS-FASTCOPY` | 56 | Disk copy through the 512 KB RAM or a REU (`TRANSFER: FAST` with its own fast drive code), 35/40/auto tracks, verify on/off, `ON ERROR: STOP/SKIP` (skip faulty tracks and count them), several copies, directory view, D64 file import and export with drive list and file browser (SD2IEC subdirectories); on the 1571 also double-sided disks and D71 files |
| `MS-NIBCOPY` | 54 (BETA) | Nibble copier after the model of nibtools: reads and writes tracks bit by bit (syncs, gaps, tracks 36 to 42, half tracks, weak bits), storage in the Multi-Speeder RAM or a REU, G64 import and export with drive list and file browser; on the 1571 with index hole (same track position as the original), on the C128 at 2 MHz |
| `MS-RS232` | 3 | RS-232 driver in RAM at $9800 to $9FFF, because the kernal has no RS-232 routines |
| `MS-15SECCOPY` | 19 | New version of 15 Seconds Copy by Mike Pall: copies normally formatted disks as raw GCR over the parallel cable |

The memory test and the Multi-Speeder test of `MS-DIAG` need the Multi-Speeder; its parallel test also runs without it. `MS-FASTCOPY` works without it if there is a REU of at least 256 KB and a parallel connection (PIA or VIA1), for example with DolphinDos26UL. The raw driver [`RS232DRV-9800.prg`](ms-tools/prg/RS232DRV-9800.prg?raw=true) is included as well.

`MS-15SECCOPY` (Build 19) is a new version of **15 Seconds Copy**, written by **Mike Pall** in 1986. It copies normally formatted disks as raw GCR over the parallel cable and shows every track and sector in a grid. Minimum requirements: a REU of at least 256 KB (512 KB for 40 tracks) and a parallel cable on VIA1 or on the PIA, with a 1541 or 1571 as device 8; for BACKUP and VERIFY a 1571 with DolphinDOS is set to 1 MHz with `X-` and back to 2 MHz with `X+` afterwards, a 1571 with SpeedDos26 with `U0>M0` and `U0>M1`. The original 1541 ROM and the original kernal are enough; DolphinDos26 and the Multi-Speeder are not needed. On real hardware (C64U, 1541, REU), BACKUP and VERIFY ran over all 683 blocks without errors, on VIA1 under DolphinDOS 2.0 and on the PIA under DolphinDos26DD2, with source and target being the same disk; 35 tracks took at most 12 s reading and 18 s writing. The REU is used as a buffer, so data stored there may be overwritten.

> **MS-NIBCOPY is a BETA version** and is being developed further; functions and operation can still change. It needs the MS-RAM of the Multi-Speeder or a REU and an active parallel connection, and it has not been tested with DolphinDOS 2.

<p align="center">
<img src="assets/ms_03_diag.png" alt="MS-DIAG" width="380">
<img src="assets/ms_05_fastcopy.png" alt="MS-FASTCOPY" width="380">
<img src="assets/ms_07_nibcopy.png" alt="MS-NIBCOPY" width="380">
<img src="assets/ms_11_15seccopy.png" alt="MS-15SECCOPY" width="380">
</p>

## Performance

Measured with a C64 PAL and a 1541 with Multi-Speeder.

| Operation | Time |
|---|---|
| Load 30 KB program, parallel (DolphinDOS) | 3.7 s |
| Load 30 KB program, serial (CBM kernal) | 66 s |
| Load 30 KB program from the RAM disk | 1.2 s |
| Save 30 KB program, disk / RAM disk | 7.3 s / 1.9 s |
| Read disk (35 tracks) into RAM, `CDR1` | 22.9 s |
| Write RAM to disk with verify, `CDW1` | 26.3 s |

Program with 16,000 bytes, by protocol:

| Operation | DolphinDos26 parallel | JiffyDOS (1541) | Standard DOS |
|---|---|---|---|
| LOAD | 2.1 s | 6.7 s | 41.2 s |
| SAVE | 4.6 s | 19.1 s | 48.4 s |

C128DCR with 1571 Multi-Speeder and C1571DolphinDos26:

| Operation | Time |
|---|---|
| Load 30 KB program, parallel, C128 mode / C64 mode | 6.3 s / 5.3 s |
| Load 30 KB program from the RAM disk | 3.8 s |
| Read disk (35 tracks) into RAM, `CDR1` | 16.0 s |
| Write RAM to disk, `CDW1` | 23.3 s |
| Read / write double-sided disk, `CDRD` / `CDWD` | 40 s / 59 s |

## Installation in short

**Multi-Speeder V3:** Put `1541DolphinDos26.bin` (64 KB) into bank 8 of your 512 KB EPROM image (the last 64 KB, offset `$70000`), program a 29F040 (alternatively 27C040 or SST39SF040) and fit it. Switch with `@I:8@RNROM`. The drive then reports `73, DOLPHINDOS26 1541`. Fit `C64DolphinDos26.bin` as the C64 kernal.

**Multi-Speeder V3 with SpeedDOS-style cable:** As above, but with `C1541_DOLPHINDOS26DD2.bin` as bank 8. The drive then reports `73, DOLPHINDOS26  DD2`. At every drive reset the PIA data port and CA2 are inputs, so its lines may run 1:1 parallel to the cable.

**C64 II:** Program `C64IIDolphinDos26.bin` (16 KB) and fit it in place of the combined BASIC/kernal ROM.

**C128:** Program `C128DolphinDos26-US.BIN` or, for the German keyboard, `C128DolphinDos26-DE.BIN` (16 KB) and fit it in place of the kernal ROM 318020. For C64 mode, `C64IIDolphinDos26.bin` replaces the ROM 251913.

**VIC20/VC20:** Program `VIC20DolphinDos26PAL.bin` (PAL) or `VIC20DolphinDos26NTSC.bin` (NTSC), 8 KB each, and fit it in place of the kernal ROM 901486-07 (PAL) or 901486-06 (NTSC). The original ROM is a type 2364 with 24 pins; a 2764 or 27C64 EPROM needs an adapter socket. For the parallel cable move the wire from pin 8 of the user port to pin M.

**C128DCR with 1571 Multi-Speeder V3:** Put `C1571_DOLPHINDOS26.bin` (64 KB) at offset `$30000` of the 512 KB image of the 1571 Multi-Speeder EPROM (bank 4), program a 29F040 (alternatively 27C040 or SST39SF040) and fit it. Switch with `@I:4@RNROM`; the drive then reports `73,DOLPHINDOS26 1571`. On the C128 use `C128DolphinDos26-US.BIN` or `C128DolphinDos26-DE.BIN` and, for C64 mode, `C64IIDolphinDos26.bin`.

**External 1571 with 1571 Multi-Speeder V3:** Program the EPROM template `C1571_29F040.BIN` from the [hardware repository](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1571) (CBM DOS 310654-05, DolphinDOS 3 in bank 3, DolphinDos26 in bank 4), remove the DOS ROM of the 1571 and connect CN1 to the user port with the parallel cable. Switch with `@I:4@RNROM`. On the C64 use `C64DolphinDos26.bin` (C64 II: `C64IIDolphinDos26.bin`), on the C128 the C128 kernal as above.

**C64 Ultimate:** Copy both files to a USB stick or SD card. In the menu set for drive A: on, type 1541, device 8, 1541 ROM `C1541_DOLPHINDOS26UL.bin`, 8 KB RAM at $6000 to $7FFF, parallel cable on. Select `C64DolphinDos26.bin` as the kernal, save and cold start. `@` then shows `73,DOLPHINDOS26 C64U,00,00`.

Full steps and troubleshooting are in the manuals.

## Known limits

- The C64 kernal, also as C64 II ROM, the DolphinDos26 and DolphinDos26DD2 firmware and MS-FASTCOPY (also with REU storage and with the original DolphinDOS 2.0) run on real hardware. Whether a real SD2IEC accepts `.D64` as a plain file has not been checked. The case of a write-protected target disk with `CDW` is untested.
- The content of the 512 KB RAM survives a drive reset, but not power-off.
- Colors: the kernal uses the colors of the original C64 ROM. Border, background and text are single ROM bytes ($ECD9, $ECDA, $E535), see [Personalization](docs/en/c64-kernal.md#personalization).
- `MS-DIAG` overwrites the RAM content (memory test and Multi-Speeder test); the Multi-Speeder test also erases the disk in the drive.
- Programs with their own fast loader or copy protection sometimes only run with the original kernal and original DOS.
- DolphinDos26 uses illegal NMOS 6502 instructions like DolphinDOS, so it does not run on a WDC 65C02.
- C1571DolphinDos26 always runs at 2 MHz like the original DolphinDOS 3. Enter `@X-` before loading programs with their own fast loader, or switch to the Commodore ROM with `@I:1@RNROM`. MS-15SECCOPY sets a 1571 with DolphinDOS or SpeedDos26 to 1 MHz itself for BACKUP and VERIFY; MS-NIBCOPY detects the 1571 and loads its own drive code (1 MHz for disk access, index hole).
- The C128 kernal has no tape and no kernal RS-232 routines: OPEN to device 1 or 2 reports ILLEGAL DEVICE. Programs with their own RS-232 driver are not affected. `LOAD"name"` without a device number loads from the default device to the start of BASIC, as usual on the C128.
- The VIC-20 kernal has no tape and no kernal RS-232 routines: devices 1 and 2 report ILLEGAL DEVICE NUMBER. A parallel cable for the C64 does not fit unchanged (pin M instead of pin 8). Some functions of the C64 kernal are missing for lack of space, see [docs/en/vic20-kernal.md](docs/en/vic20-kernal.md).

## What is in this repository?

```
rom/             Drive ROMs, C64, C128 and VIC-20 kernal
manuals/en, de   Manuals as PDF
ms-tools/        ms-tools.d64, ms-15seccopy.d64 and the single programs
docs/en, de      Technical notes (firmware, kernals, MS-Tools)
assets/          Images for this page
tools/           Maintenance script for this repository
CHECKSUMS.*      MD5 and SHA-256 of all published files
```

The source code is **not** part of this repository. The manuals and technical notes mention folders such as `Builds`, `dd26`, `C64DD26`, `C128DD26`, `C1571DD26`, `VIC20DD26` and `MS-Tools`; these are the development folders. See [docs/README.md](docs/README.md).

The 512 KB EPROM templates named in the manuals are not in this repository but in the hardware repositories: `C1541_29F040.BIN` for the [1541](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1541), `C1571_29F040.BIN` for the [external 1571](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1571) and `C1571_C128DCR_29F040.BIN` for the [C128DCR](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-C128DCR-1571). The browser tool MS-ROM-Builder there assembles your own image from your own banks.

Verify your download with `sha256sum -c CHECKSUMS.sha256` or `md5sum -c CHECKSUMS.md5`.

## JiffyDOS licence: please check

The C64, the C128 and the VIC-20 kernals contain JiffyDOS transfer routines that are instruction-identical to a JiffyDOS kernal (C64: JiffyDOS sd2iec kernal, C128: JiffyDOS C128 kernal, VIC-20: JiffyDOS VIC-20 kernal). The JiffyDOS drive firmware is not included. Jim Brain of RETRO Innovations, which holds the JiffyDOS licence rights, confirmed that publishing the DolphinDos26 kernal on GitHub is fine. As he describes it, code that implements the same transfer behaviour without being an exact copy needs no licence. If the transfer code is the same, as it is here, he believes the end user would need one.

**Please check for yourself whether your use calls for an official JiffyDOS licence:** <https://www.jiffydos.com>

Details: [docs/en/c64-kernal.md](docs/en/c64-kernal.md), [docs/en/c128-kernal.md](docs/en/c128-kernal.md), [docs/en/vic20-kernal.md](docs/en/vic20-kernal.md).

## Credits

**Special thanks to Jim Brain of RETRO Innovations** for his support with the JiffyDOS implementation of the C64/C128 kernal.

**My thanks also go to Mike Pall** for his pioneering work with the original 15 Seconds Copy in 1986.

| Who | What |
|---|---|
| Günther Jilg, Jan Bubela (Dolphin Software) | DolphinDOS, the base of this project |
| Mark Fellows / Creative Micro Designs | JiffyDOS |
| Commodore | CBM DOS 1541 and 1571, C64 kernal and BASIC, C128 kernal and screen editor |
| Mike Pall | 15 Seconds Copy (1986), the basis of MS-15SECCOPY |
| Pete Rittwage, Markus Brenner | nibtools and MNIB, the model for MS-NIBCOPY |
| Magnus Lind | Exomizer, the packer of the MS-Tools |
| The VICE team | VICE, the emulator for development and tests |

## Licence, disclaimer, contact

Terms of use: [LICENSE.md](LICENSE.md). JiffyDOS is licensed today via Jim Brain, RETRO Innovations. In short: private, non-commercial use, no sale without asking the developer. This is a private hobby project, provided without any warranty and used at your own risk. Formatting and writing change disks irreversibly, so make backups first. Observe copyright when copying disks.

- Developer: Frank Eggen, <frankeggen@emden.net>
- Projects: <https://github.com/FraEgg/Switchless-Multi-Speeder-Project>
- Voluntary donation: [PayPal](https://www.paypal.com/donate/?cmd=_s-xclick&hosted_button_id=Q8HXKYARXKT4L&ssrt=1714757590172)

---

# Deutsch

## Worum geht es?

DolphinDos26 (DD26) ist eine Weiterentwicklung von **DolphinDOS 3.0** von Günther Jilg und Jan Bubela. Die Zahl steht für das Jahr 2026. In der Bedienung bleibt es kompatibel zu DolphinDOS 3.0: Parallelübertragung, Track-Cache, die `@`- und `X`-Befehle, das 40-Spur-Format und die Funktionstasten funktionieren wie gewohnt.

Das Projekt besteht aus acht Teilen:

| Teil | Aufgabe | Läuft auf |
|---|---|---|
| **DolphinDos26** | Laufwerks-Firmware, die die 512 KB RAM des Multi-Speeders nutzt | 1541 mit Switchless Multi-Speeder V3 |
| **DolphinDos26UL** | Reduzierte Firmware mit Parallelkabel am VIA1 | C64 Ultimate; echte 1541 mit DolphinDOS-2-Hardware |
| **DolphinDos26DD2** | Alle Funktionen von DolphinDos26, aber mit dem Parallelkabel am VIA1 wie DolphinDos26UL | 1541 mit Switchless Multi-Speeder V3 |
| **C64DolphinDos26** | C64-Kernal, der DolphinDOS parallel, JiffyDOS und seriell vereint | C64, C64 II und C128 im C64-Modus |
| **C128DolphinDos26** | C128-Kernal mit denselben Protokollen, `@`-Wedge und den Funktionstasten des C64-Kernals | C128 im C128-Modus |
| **VIC20DolphinDos26** (neu) | VIC-20-Kernal mit DolphinDOS parallel, JiffyDOS und seriell, `@`-Wedge und den Funktionstasten des C64-Kernals; PAL und NTSC | VIC-20 (VC20) |
| **C1571DolphinDos26** | Laufwerks-Firmware für die 1571 mit allen Funktionen von DolphinDos26 und doppelseitigen Disketten | 1571 mit 1571 Multi-Speeder V3 (externe 1571 und C128DCR) |
| **MS-Tools** | C64-Programme zum Prüfen und Kopieren | C64-Modus, mit der Firmware oben |

## Welche Dateien brauche ich?

| Deine Hardware | Laufwerks-ROM | C64-Kernal | Handbuch |
|---|---|---|---|
| **1541 mit Switchless Multi-Speeder V3** (512 KB, 6821-PIA) | [`1541DolphinDos26.bin`](rom/1541DolphinDos26.bin?raw=true) | [`C64DolphinDos26.bin`](rom/C64DolphinDos26.bin?raw=true) | [Handbuch](manuals/de/DolphinDos26_Handbuch.pdf); [1541-Handbuch](manuals/de/MultiSpeeder1541_Handbuch.pdf); Hardware und EPROM-Vorlage: [Repository](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1541) |
| **Commodore 64 Ultimate** (emuliertes Laufwerk) | [`C1541_DOLPHINDOS26UL.bin`](rom/C1541_DOLPHINDOS26UL.bin?raw=true) | [`C64DolphinDos26.bin`](rom/C64DolphinDos26.bin?raw=true) | [UL-Handbuch](manuals/de/DolphinDos26UL_Handbuch.pdf) |
| **Echte 1541 mit DolphinDOS-2-Hardware** (VIA1-Kabel, 8 KB RAM) | [`C1541_DOLPHINDOS26UL.bin`](rom/C1541_DOLPHINDOS26UL.bin?raw=true) | [`C64DolphinDos26.bin`](rom/C64DolphinDos26.bin?raw=true) | [UL-Handbuch](manuals/de/DolphinDos26UL_Handbuch.pdf) |
| **1541 mit Switchless Multi-Speeder V3 und SpeedDOS-Kabel** (512 KB, VIA1-Kabel) | [`C1541_DOLPHINDOS26DD2.bin`](rom/C1541_DOLPHINDOS26DD2.bin?raw=true) | [`C64DolphinDos26.bin`](rom/C64DolphinDos26.bin?raw=true) | [Handbuch](manuals/de/DolphinDos26_Handbuch.pdf), Kapitel 8; Unterschiede in den [Firmware-Notizen](docs/de/firmware-source-notes.md#dolphindos26dd2-multi-speeder-v3-mit-speeddos-parallelkabel) |
| **C128DCR mit 1571 Multi-Speeder V3** (512 KB, 6821-PIA) | [`C1571_DOLPHINDOS26.bin`](rom/C1571_DOLPHINDOS26.bin?raw=true), Bank 4 | [`C128DolphinDos26-US.BIN`](rom/C128DolphinDos26-US.BIN?raw=true) oder [`C128DolphinDos26-DE.BIN`](rom/C128DolphinDos26-DE.BIN?raw=true) (C128-Modus), [`C64IIDolphinDos26.bin`](rom/C64IIDolphinDos26.bin?raw=true) (C64-Modus) | [Handbuch](manuals/de/DolphinDos26_Handbuch.pdf), Kapitel 9; [1571-Handbuch](manuals/de/MultiSpeederC128DCR-1571_Handbuch.pdf); [1571-Notizen](docs/de/c1571-firmware.md); Hardware: [Repository](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-C128DCR-1571) |
| **Externe 1571 mit 1571 Multi-Speeder V3** (512 KB, 6821-PIA, Parallelkabel zum Userport) | [`C1571_DOLPHINDOS26.bin`](rom/C1571_DOLPHINDOS26.bin?raw=true), Bank 4 (EPROM-Vorlage mit CBM-DOS 310654-05 im Hardware-Repository) | [`C64DolphinDos26.bin`](rom/C64DolphinDos26.bin?raw=true) oder [`C64IIDolphinDos26.bin`](rom/C64IIDolphinDos26.bin?raw=true) (C64); am C128 [`C128DolphinDos26-US.BIN`](rom/C128DolphinDos26-US.BIN?raw=true) oder [`C128DolphinDos26-DE.BIN`](rom/C128DolphinDos26-DE.BIN?raw=true) und `C64IIDolphinDos26.bin` | [1571-Handbuch](manuals/de/MultiSpeeder1571_Handbuch.pdf); [1571-Notizen](docs/de/c1571-firmware.md); Hardware: [Repository](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1571) |

**C64 II (Kurzplatine):** BASIC und Kernal liegen in einem einzigen ROM-Baustein. Dort [`C64IIDolphinDos26.bin`](rom/C64IIDolphinDos26.bin?raw=true) (16 KB) statt `C64DolphinDos26.bin` verwenden. Die Datei enthält das unveränderte BASIC 901226-01 bei Offset `$0000` und den Kernal bei Offset `$2000`.

**C128:** Für den C128-Modus [`C128DolphinDos26-US.BIN`](rom/C128DolphinDos26-US.BIN?raw=true) (16 KB, international und USA) oder [`C128DolphinDos26-DE.BIN`](rom/C128DolphinDos26-DE.BIN?raw=true) (16 KB, mit deutschem DIN-Tastaturtreiber: die CAPS-LOCK-Taste ist die ASCII/DIN-Taste) anstelle des Kernal-ROMs 318020 verwenden (Bildschirmeditor, Z80-Teil und Kernal). Für den C64-Modus hat der C128 dasselbe kombinierte BASIC-/Kernal-ROM 251913 wie der C64 II, dort passt also `C64IIDolphinDos26.bin`. Beide arbeiten mit allen Laufwerks-ROMs der Tabelle oben. Im 8-Bank-EPROM des Kernal-Switchers (U32) im C128DCR wird je 64-KB-Bank nur die obere Hälfte genutzt: der C64-Modus bei `$8000`–`$BFFF` (`C64IIDolphinDos26.bin`) und der C128-Kernal bei `$C000`–`$FFFF` (`C128DolphinDos26-DE.BIN`); `$0000`–`$7FFF` bleibt frei. Das C128-BASIC liegt nicht in U32.

**VIC20/VC20:** [`VIC20DolphinDos26PAL.bin`](rom/VIC20DolphinDos26PAL.bin?raw=true) (8 KB, PAL) ersetzt das Kernal-ROM 901486-07, [`VIC20DolphinDos26NTSC.bin`](rom/VIC20DolphinDos26NTSC.bin?raw=true) (8 KB, NTSC) das Kernal-ROM 901486-06. Beide arbeiten mit allen Laufwerks-ROMs der Tabelle oben, mit JiffyDOS-Laufwerken und mit SD2IEC. Ein Parallelkabel für den C64 passt am VIC-20 nicht unverändert: die Ader von Pin 8 des Userports muss an Pin M liegen. Siehe [Handbuch](manuals/de/DolphinDos26_Handbuch.pdf), Kapitel „VIC20/VC20“, und die [VIC-20-Notizen](docs/de/vic20-kernal.md).

> **Die Laufwerks-ROMs sind nicht austauschbar.** DolphinDos26 überträgt über den PIA des Multi-Speeders, DolphinDos26UL und DolphinDos26DD2 über den VIA1. Mit dem falschen ROM hängt die Parallelübertragung.

## Funktionen

### DolphinDos26 (Multi-Speeder V3)

- Ganze Disketten (35 oder 40 Spuren) in das Laufwerks-RAM lesen und auf beliebig viele Zieldisketten schreiben, ohne Datenübertragung zum C64 (`CDR`/`CDW`).
- Eine RAM-Disk: Laufwerk 8 arbeitet direkt aus dem Speicher (`CDM1`/`CDM2`).
- Schnellere Lese- und Schreibroutinen, schnelleres Zurückschreiben des Directory-Tracks, echte Fehlermeldungen statt pauschaler Fehler.
- `CDW` schreibt nur eine RAM-Seite, die vorher gefüllt wurde (mit `CDR`, MS-FASTCOPY oder durch Formatieren der RAM-Disk); sonst meldet es `74,DRIVE NOT READY` und lässt die Diskette unberührt. Eine nicht gefüllte Seite verhält sich als RAM-Disk wie eine unformatierte Diskette.
- Validate und Scratch lesen das Directory aus dem Track-Cache, ohne nach jeder Datei zur Spur 18 zurückzufahren; das Validate ist gut 10 % schneller.
- Eine feste Programmierschnittstelle für C64-Programme (MS-Addon-API).

### Kernal C64DolphinDos26

- Drei Protokolle in einem Kernal: DolphinDOS parallel, JiffyDOS und seriell. Bei jedem Zugriff wählt er das schnellste Verfahren, das das angesprochene Gerät beherrscht, ohne Umschalten.
- Zeigt beim Laden die Übertragungsart an: `LOADING DD:` für DolphinDOS parallel, `LOADING JD:` für JiffyDOS.
- Funktionstasten für SD2IEC zum Wechseln von Verzeichnissen und Disk-Images und zum Laden direkt aus dem Directory.
- `@8` bis `@11` (allgemein `@0` bis `@19`) stellen das Standardgerät für die `@`-Befehle und für `LOAD`/`SAVE` ohne Gerätenummer ein.
- CTRL-D wechselt zum nächsten vorhandenen Laufwerk (Geräte 8 bis 19) und zeigt dessen Nummer an, wie bei JiffyDOS; das Directory zeigt F7.
- Auch mit S-JiffyDOS 1541 (SJD41) getestet, einer Erweiterung des JiffyDOS-ROMs für die 1541 von Jochen Adler, die der Kernal wie ein JiffyDOS-Laufwerk anspricht. Weitere Informationen: [S-JIFFYDOS 1541 (funet.fi / zimmers.net)](https://bio.nic.funet.fi/pub/cbm/c64/diskutil/misc/s-jiffydos1541.html), [Commodore News: SJD41 (2013)](https://www.commodore-news.com/news/item/2755/en/mobile), [RetroTechCollection: JiffyDOS Kernal Upgrade](https://wiki.retrotechcollection.com/JiffyDOS_Kernal_Upgrade).
- Speichert und lädt Spielstände von Programmen mit eigenem Interrupt vollständig (z. B. Eye of the Beholder), die der Original-Kernal von DolphinDOS 2/3 abbricht.

### Kernal C128DolphinDos26

- Die Protokolle des C64-Kernals im C128-Modus: DolphinDOS parallel, JiffyDOS (auch blockweises Schnellladen in jede Speicherbank) und seriell. Burst-Laufwerke wie die 1571 behalten den Commodore-Schnellmodus.
- `LOADING DD:` / `LOADING JD:` und unter der BASIC-Einschaltmeldung die DolphinDos26-Zeilen mit `PAL SYSTEM` bzw. `NTSC SYSTEM`.
- `@`-Wedge: `@` (Status), `@befehl`, `@$` (Directory ohne Programmverlust), `@8` bis `@19` (Standardgerät, auch für `LOAD`/`SAVE` ohne Gerätenummer); CTRL-D wechselt zum nächsten vorhandenen Laufwerk.
- Funktionstasten wie beim C64-Kernal, einschließlich der SD2IEC-Tasten auf der C=-Ebene, damit man beim Wechsel des Modus nicht umlernen muss. F1 bis F8 lassen sich weiter mit `KEY` ändern.
- Enthält die Commodore-Korrekturen von 318020-05, die dem Original-Dolphin-C128-Kernal fehlen, zum Beispiel `BOOT"datei"`, CAPS-LOCK-Q und DMA in alle Speicherbänke.
- Technische Einzelheiten: [docs/de/c128-kernal.md](docs/de/c128-kernal.md).

### Kernal VIC20DolphinDos26 (neu)

- Die Protokolle des C64-Kernals am VIC-20: DolphinDOS parallel (Blockübertragung), JiffyDOS (auch blockweises Schnellladen) und seriell. Der Kernal wählt bei jedem Zugriff das schnellste Verfahren, das das Gerät beherrscht.
- `LOADING DD:` / `LOADING JD:` mit dem Adressbereich und ein Einschaltbild mit `DOLPHINDOS26  VIC-20` und `PAL` bzw. `NTSC`.
- `@`-Wedge wie am C64: `@` (Status), `@befehl`, `@$` (Directory ohne Programmverlust), `@8` bis `@19` (Standardgerät, auch für `LOAD`/`SAVE`/`VERIFY` ohne Gerätenummer); CTRL-D wechselt zum nächsten vorhandenen Laufwerk.
- Funktionstasten wie beim C64-Kernal, einschließlich der SD2IEC-Tasten auf der C=-Ebene; `&` stellt sie wieder her, `&"name"` lädt eine eigene Belegung, `&*` holt ein mit `NEW` gelöschtes Programm zurück.
- `SYS$hex`, zusätzliche CTRL-Tasten des Editors (Zeilenteile löschen, Tabulator, Tastenwiederholung, Bildschirmausdruck), Scrollen anhalten mit CTRL und C=, Reset-Tasten, `VERIFY` hört beim ersten Unterschied auf.
- Das Parallelkabel nutzt die VIA 1 am Userport: Daten an denselben Pins wie am C64, die Quittungsleitung an Pin M statt Pin 8.
- Kassette und Kernal-RS-232 sind entfernt. Nicht alles aus dem C64-Kernal passt in die 8 KB; die Unterschiede stehen in den Notizen.
- Technische Einzelheiten: [docs/de/vic20-kernal.md](docs/de/vic20-kernal.md).

<p align="center">
<img src="assets/vic_01_startbild.png" alt="Einschaltbild des VIC-20-Kernals DolphinDos26" width="400">
</p>
<p align="center"><em>VIC-20 mit dem DolphinDos26-Kernal: Einschaltbild</em></p>

### C1571DolphinDos26 (1571 Multi-Speeder V3, C128DCR)

- DolphinDos26 für die interne 1571 des C128DCR: Parallelübertragung, Track-Cache, `CDR`/`CDW`, die RAM-Disk `CDM` und die MS-Addon-API wie bei der 1541, im C128- und im C64-Modus.
- **Doppelseitige Disketten:** `CDRD` liest beide Seiten in die beiden RAM-Seiten, `CDWD` schreibt sie zurück, `CDMD` macht aus beiden RAM-Seiten eine doppelseitige RAM-Disk (Spur 1 bis 70).
- `CDW1`, `CDW2` und `CDWD` schreiben nur, was vorher gefüllt wurde, wie bei der 1541. Eine doppelseitige Diskette im RAM gilt als Ganzes: `CDWD` und `CDMD` brauchen eine solche, ihre Rückseite allein lässt sich nicht mit `CDW2` schreiben.
- Validate und Scratch lesen das Directory aus dem Track-Cache, wie bei der 1541; das Validate ist etwa 15 % schneller.
- Die MS-Addon-API nimmt Seite 3 für eine doppelseitige Diskette; Tabelle und Version sind unverändert, die MS-Tools laufen weiter (C128 im C64-Modus).
- Ersetzt Bank 4 des 1571-Multi-Speeder-EPROMs, Umschalten mit `4@RNROM`; in den EPROM-Vorlagen enthalten die Bänke 1 und 2 das Commodore-DOS, Bank 3 das originale DolphinDOS 3, die Bänke 5 und 6 SpeedDos26 und die Bänke 7 und 8 wieder das Commodore-DOS. JiffyDOS ist in keiner Vorlage enthalten; für ein eigenes, lizenziertes JiffyDOS-ROM ist Bank 7 empfohlen.
- Technische Einzelheiten: [docs/de/c1571-firmware.md](docs/de/c1571-firmware.md).

#### Takt der 1571, Schnelllader und 1541-Floppycode

Die 1571 kann mit 1 MHz wie eine 1541 oder mit 2 MHz laufen. Wie das originale DolphinDOS 3 läuft **C1571DolphinDos26 immer mit 2 MHz**, auch wenn der C128 im C64-Modus arbeitet (das Commodore-ROM nimmt dort 1 MHz). DolphinDOS braucht das für seinen Track-Cache; die Parallelübertragung arbeitet mit Handshake und hängt nicht vom Takt ab.

Schnelllader, Kopierprogramme und anderer 1541-Floppycode, die eigenen Code ins Laufwerk laden (`M-E`, `B-E`, `U3`–`U8`, `&`) und auf genaues Timing angewiesen sind, laufen mit 2 MHz doppelt so schnell und können versagen. Dafür gibt es:

| Befehl | Takt | Wirkung |
|---|---|---|
| `@X-` | 1 MHz | DolphinDOS aus (kein Track-Cache, keine Parallelübertragung); das Laufwerk verhält sich wie eine 1571 mit Commodore-ROM im 1541-Modus. Übersteht einen Laufwerks-Reset. |
| `@X+` | 2 MHz | DolphinDOS wieder mit allen Funktionen |
| `@I:1@RNROM` | 1 MHz | Commodore-ROM 1571CR für Programme, die ein unverändertes Laufwerk erwarten; zurück mit `@I:4@RNROM` |

### DolphinDos26UL

- Parallelübertragung am C64 Ultimate, der nur das SpeedDOS-artige Kabel am VIA1 nachbildet, mit den Parallelroutinen von DolphinDOS 2.0.
- Sauberer Kaltstart, auch wenn das Laufwerks-RAM beim Einschalten zufällige Werte enthält.
- Korrigierte Kopfphase beim Formatieren.
- Am C64 Ultimate ohne Löten und ohne EPROM-Brenner: Laufwerks-ROM, Kernal, Laufwerks-RAM und Kabel werden im Menü eingestellt.

## MS-Tools

Das Disketten-Abbild [`ms-tools.d64`](ms-tools/ms-tools.d64?raw=true) enthält alle Tools; `MS-15SECCOPY` gibt es zusätzlich auf einer eigenen Diskette: [`ms-15seccopy.d64`](ms-tools/ms-15seccopy.d64?raw=true). Die einzelnen Programme liegen zusätzlich in [`ms-tools/prg`](ms-tools/prg). Jedes lädt wie ein BASIC-Programm:

```
LOAD"MS-DIAG",8
RUN
```

| Tool | Build | Zweck |
|---|---|---|
| `MS-DIAG` | 31 | Diagnose für den Multi-Speeder: Speichertest der 512 KB SRAM (64 Bänke, 4 Muster), Paralleltest (PIA oder VIA1, alle acht Datenleitungen), Multi-Speeder-Test (MS-Addon-API, Umschalten der ROM-Bänke 1 bis 8, CDR/CDW und RAM-Disk mit einer Testdiskette, mit Geschwindigkeitsmessung) und Burn-In mit 1 bis 99 Durchläufen |
| `MS-STRESS` | 2 | Dauertest der beiden RAM-Disks (`@CDM1`, `@CDM2`) und der Datenübertragung: schreibt Zufallsdaten mit SAVE, liest sie mit LOAD zurück und vergleicht Byte für Byte; zählt falsche Bytes und zeigt, welche Datenbits gekippt sind. Braucht den Multi-Speeder; überschreibt beide RAM-Disks, die Diskette im Laufwerk bleibt unberührt |
| `MS-FASTCOPY` | 56 | Diskettenkopie über das 512-KB-RAM oder eine REU (`TRANSFER: FAST` mit eigenem schnellen Laufwerkscode), 35/40/AUTO Spuren, Verify an/aus, `ON ERROR: STOP/SKIP` (fehlerhafte Spuren überspringen und zählen), mehrere Kopien, Directory-Anzeige, D64-Import und -Export mit Laufwerksliste und Dateibrowser (SD2IEC-Unterverzeichnisse); an der 1571 auch doppelseitige Disketten und D71-Dateien |
| `MS-NIBCOPY` | 54 (BETA) | Nibble-Kopierer nach dem Vorbild der nibtools: Spuren bitgenau lesen und schreiben (Syncs, Lücken, Spur 36 bis 42, Halbspuren, Weak Bits), Ablage im Multi-Speeder-RAM oder in einer REU, G64-Import und -Export mit Laufwerksliste und Dateibrowser; an der 1571 mit Indexloch (gleiche Spurlage wie das Original), am C128 mit 2 MHz |
| `MS-RS232` | 3 | RS-232-Treiber im RAM bei $9800 bis $9FFF, weil der Kernal keine RS-232-Routinen hat |
| `MS-15SECCOPY` | 19 | Neue Fassung von 15 Seconds Copy von Mike Pall: kopiert normal formatierte Disketten als rohes GCR über das Parallelkabel |

Speichertest und Multi-Speeder-Test von `MS-DIAG` brauchen den Multi-Speeder; der Paralleltest läuft auch ohne ihn. `MS-FASTCOPY` geht auch ohne ihn, wenn eine REU ab 256 KB und eine Parallelverbindung (PIA oder VIA1) vorhanden sind, zum Beispiel mit DolphinDos26UL. Der reine Treiber [`RS232DRV-9800.prg`](ms-tools/prg/RS232DRV-9800.prg?raw=true) liegt ebenfalls bei.

`MS-15SECCOPY` (Build 19) ist eine neue Fassung von **15 Seconds Copy**, das **Mike Pall** 1986 geschrieben hat. Es kopiert normal formatierte Disketten als rohes GCR über das Parallelkabel und zeigt jede Spur und jeden Sektor in einem Raster. Mindestanforderungen: eine REU ab 256 KB (512 KB für 40 Spuren) und ein Parallelkabel am VIA1 oder am PIA, dazu eine 1541 oder 1571 als Gerät 8; eine 1571 mit DolphinDOS stellt das Programm für BACKUP und VERIFY mit `X-` auf 1 MHz und danach mit `X+` wieder auf 2 MHz, eine 1571 mit SpeedDos26 mit `U0>M0` und `U0>M1`. Original-1541-ROM und Original-Kernal genügen; DolphinDos26 und Multi-Speeder sind nicht nötig. Auf echter Hardware (C64U, 1541, REU) liefen BACKUP und VERIFY über alle 683 Blöcke ohne Fehler, am VIA1 unter DolphinDOS 2.0 und am PIA unter DolphinDos26DD2, Quelle und Ziel waren dabei dieselbe Diskette; 35 Spuren brauchten höchstens 12 s zum Lesen und 18 s zum Schreiben. Die REU dient als Zwischenspeicher, dort abgelegte Daten können überschrieben werden.

> **MS-NIBCOPY ist eine BETA-Version** und wird weiterentwickelt; Funktionen und Bedienung können sich noch ändern. Es braucht das MS-RAM des Multi-Speeders oder eine REU und eine aktive Parallelverbindung und ist nicht mit DolphinDOS 2 getestet.

## Leistung

Gemessen mit C64 PAL und 1541 mit Multi-Speeder.

| Vorgang | Zeit |
|---|---|
| Programm 30 KB laden, parallel (DolphinDOS) | 3,7 s |
| Programm 30 KB laden, seriell (CBM-Kernal) | 66 s |
| Programm 30 KB aus der RAM-Disk laden | 1,2 s |
| Programm 30 KB speichern, Diskette / RAM-Disk | 7,3 s / 1,9 s |
| Diskette (35 Spuren) ins RAM lesen, `CDR1` | 22,9 s |
| RAM auf Diskette schreiben mit Verify, `CDW1` | 26,3 s |

Programm mit 16 000 Bytes, nach Protokoll:

| Vorgang | DolphinDos26 parallel | JiffyDOS (1541) | Standard-DOS |
|---|---|---|---|
| LOAD | 2,1 s | 6,7 s | 41,2 s |
| SAVE | 4,6 s | 19,1 s | 48,4 s |

C128DCR mit 1571 Multi-Speeder und C1571DolphinDos26:

| Vorgang | Zeit |
|---|---|
| Programm 30 KB laden, parallel, C128-Modus / C64-Modus | 6,3 s / 5,3 s |
| Programm 30 KB laden aus der RAM-Disk | 3,8 s |
| Diskette (35 Spuren) ins RAM lesen, `CDR1` | 16,0 s |
| RAM auf Diskette schreiben, `CDW1` | 23,3 s |
| Doppelseitige Diskette lesen / schreiben, `CDRD` / `CDWD` | 40 s / 59 s |

## Installation in Kürze

**Multi-Speeder V3:** `1541DolphinDos26.bin` (64 KB) in Bank 8 deines 512-KB-EPROM-Abbilds legen (die letzten 64 KB, Offset `$70000`), einen 29F040 (alternativ 27C040 oder SST39SF040) brennen und einsetzen. Umschalten mit `@I:8@RNROM`. Das Laufwerk meldet dann `73, DOLPHINDOS26 1541`. `C64DolphinDos26.bin` als C64-Kernal einsetzen.

**Multi-Speeder V3 mit SpeedDOS-Kabel:** Wie oben, aber mit `C1541_DOLPHINDOS26DD2.bin` als Bank 8. Das Laufwerk meldet dann `73, DOLPHINDOS26  DD2`. Bei jedem Laufwerks-Reset sind der Datenport des PIA und CA2 Eingänge, seine Leitungen dürfen also 1:1 parallel zum Kabel liegen.

**C64 II:** `C64IIDolphinDos26.bin` (16 KB) brennen und anstelle des kombinierten BASIC-/Kernal-ROMs einsetzen.

**C128:** `C128DolphinDos26-US.BIN` oder für die deutsche Tastatur `C128DolphinDos26-DE.BIN` (16 KB) brennen und anstelle des Kernal-ROMs 318020 einsetzen. Für den C64-Modus ersetzt `C64IIDolphinDos26.bin` das ROM 251913.

**VIC20/VC20:** `VIC20DolphinDos26PAL.bin` (PAL) oder `VIC20DolphinDos26NTSC.bin` (NTSC), je 8 KB, brennen und anstelle des Kernal-ROMs 901486-07 (PAL) bzw. 901486-06 (NTSC) einsetzen. Das Original-ROM ist ein Typ 2364 mit 24 Pins; ein EPROM 2764 oder 27C64 braucht einen Adaptersockel. Für das Parallelkabel die Ader von Pin 8 des Userports an Pin M legen.

**C128DCR mit 1571 Multi-Speeder V3:** `C1571_DOLPHINDOS26.bin` (64 KB) an Offset `$30000` des 512-KB-Abbilds des 1571-Multi-Speeder-EPROMs legen (Bank 4), einen 29F040 (alternativ 27C040 oder SST39SF040) brennen und einsetzen. Umschalten mit `@I:4@RNROM`; das Laufwerk meldet dann `73,DOLPHINDOS26 1571`. Am C128 `C128DolphinDos26-US.BIN` oder `C128DolphinDos26-DE.BIN` und für den C64-Modus `C64IIDolphinDos26.bin` verwenden.

**Externe 1571 mit 1571 Multi-Speeder V3:** Die EPROM-Vorlage `C1571_29F040.BIN` aus dem [Hardware-Repository](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1571) brennen (CBM-DOS 310654-05, DolphinDOS 3 in Bank 3, DolphinDos26 in Bank 4), das DOS-ROM der 1571 entfernen und CN1 mit dem Parallelkabel an den Userport anschließen. Umschalten mit `@I:4@RNROM`. Am C64 `C64DolphinDos26.bin` (C64 II: `C64IIDolphinDos26.bin`), am C128 den C128-Kernal wie oben verwenden.

**C64 Ultimate:** Beide Dateien auf einen USB-Stick oder eine SD-Karte kopieren. Im Menü für Laufwerk A einstellen: ein, Typ 1541, Gerät 8, 1541-ROM `C1541_DOLPHINDOS26UL.bin`, 8 KB RAM bei $6000 bis $7FFF, Parallelkabel ein. `C64DolphinDos26.bin` als Kernal wählen, speichern und kalt starten. `@` zeigt dann `73,DOLPHINDOS26 C64U,00,00`.

Alle Schritte und die Fehlersuche stehen in den Handbüchern.

## Bekannte Einschränkungen

- Der C64-Kernal, auch als C64-II-ROM, die Firmware DolphinDos26 und DolphinDos26DD2 und MS-FASTCOPY (auch mit der REU als Speicher und mit dem Original-DolphinDOS 2.0) laufen auf echter Hardware. Ob ein echtes SD2IEC `.D64` als einfache Datei annimmt, ist nicht geprüft. Der Fall einer schreibgeschützten Zieldiskette bei `CDW` ist ungetestet.
- Der Inhalt des 512-KB-RAMs übersteht einen Reset des Laufwerks, aber nicht das Ausschalten.
- Farben: Der Kernal hat die Farben des Original-C64-ROMs. Rahmen, Hintergrund und Text sind einzelne ROM-Bytes ($ECD9, $ECDA, $E535), siehe [Personalisierung](docs/de/c64-kernal.md#personalisierung).
- `MS-DIAG` überschreibt den RAM-Inhalt (Speichertest und Multi-Speeder-Test); der Multi-Speeder-Test löscht außerdem die Diskette im Laufwerk.
- Programme mit eigenem Schnelllader oder Kopierschutz laufen mitunter nur mit Original-Kernal und Original-DOS.
- DolphinDos26 verwendet wie DolphinDOS illegale NMOS-6502-Befehle und läuft daher nicht auf einer WDC 65C02.
- C1571DolphinDos26 läuft wie das originale DolphinDOS 3 immer mit 2 MHz. Vor dem Laden von Programmen mit eigenem Schnelllader `@X-` eingeben oder mit `@I:1@RNROM` auf das Commodore-ROM umschalten. MS-15SECCOPY stellt eine 1571 mit DolphinDOS oder SpeedDos26 für BACKUP und VERIFY selbst auf 1 MHz; MS-NIBCOPY erkennt die 1571 und lädt einen eigenen Laufwerkscode (1 MHz für den Diskettenzugriff, Indexloch).
- Der C128-Kernal hat keine Kassetten- und keine Kernal-RS-232-Routinen: OPEN auf Gerät 1 oder 2 meldet ILLEGAL DEVICE. Programme mit eigenem RS-232-Treiber sind nicht betroffen. `LOAD"name"` ohne Gerätenummer lädt vom Standardgerät an den BASIC-Anfang, wie beim C128 üblich.
- Der VIC-20-Kernal hat keine Kassetten- und keine Kernal-RS-232-Routinen: Gerät 1 und 2 melden ILLEGAL DEVICE NUMBER. Ein Parallelkabel für den C64 passt nicht unverändert (Pin M statt Pin 8). Einige Funktionen des C64-Kernals fehlen aus Platzgründen, siehe [docs/de/vic20-kernal.md](docs/de/vic20-kernal.md).

## Was liegt in diesem Repository?

```
rom/             Laufwerks-ROMs, C64-, C128- und VIC-20-Kernal
manuals/en, de   Handbücher als PDF
ms-tools/        ms-tools.d64, ms-15seccopy.d64 und die einzelnen Programme
docs/en, de      Technische Notizen (Firmware, Kernals, MS-Tools)
assets/          Bilder für diese Seite
tools/           Pflegeskript für dieses Repository
CHECKSUMS.*      MD5 und SHA-256 aller veröffentlichten Dateien
```

Der Quelltext ist **nicht** Teil dieses Repositorys. Handbücher und technische Notizen nennen Ordner wie `Builds`, `dd26`, `C64DD26`, `C128DD26`, `C1571DD26`, `VIC20DD26` und `MS-Tools`; das sind die Entwicklungsordner. Siehe [docs/README.md](docs/README.md).

Die in den Handbüchern genannten 512-KB-EPROM-Vorlagen liegen nicht in diesem Repository, sondern in den Hardware-Repositorys: `C1541_29F040.BIN` für die [1541](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1541), `C1571_29F040.BIN` für die [externe 1571](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-1571) und `C1571_C128DCR_29F040.BIN` für den [C128DCR](https://github.com/FraEgg/Switchless-Multi-Speeder-Commodore-C128DCR-1571). Mit dem Browser-Tool MS-ROM-Builder dort lässt sich ein eigenes Abbild aus eigenen Bänken zusammenstellen.

Download prüfen mit `sha256sum -c CHECKSUMS.sha256` oder `md5sum -c CHECKSUMS.md5`.

## JiffyDOS-Lizenz: bitte prüfen

Der C64-, der C128- und der VIC-20-Kernal enthalten JiffyDOS-Übertragungsroutinen, die befehlsgleich aus einem JiffyDOS-Kernal stammen (C64: JiffyDOS-sd2iec-Kernal, C128: JiffyDOS-C128-Kernal, VIC-20: JiffyDOS-VIC-20-Kernal). Die JiffyDOS-Firmware für das Laufwerk ist nicht enthalten. Jim Brain von RETRO Innovations, das die JiffyDOS-Lizenzrechte hält, hat die Veröffentlichung des DolphinDos26-Kernals auf GitHub erlaubt. Nach seiner Beschreibung ist für Code, der dasselbe Übertragungsverhalten umsetzt, aber keine genaue Kopie ist, keine Lizenz nötig. Ist der Übertragungscode gleich, wie hier, wäre nach seiner Einschätzung beim Endnutzer eine Lizenz erforderlich.

**Bitte prüfe selbst, ob du wegen der Nutzung eine offizielle JiffyDOS-Lizenz erwerben solltest:** <https://www.jiffydos.com>

Einzelheiten: [docs/de/c64-kernal.md](docs/de/c64-kernal.md), [docs/de/c128-kernal.md](docs/de/c128-kernal.md), [docs/de/vic20-kernal.md](docs/de/vic20-kernal.md).

## Dank

**Besonderer Dank gilt Jim Brain von RETRO Innovations** für die Unterstützung bei der JiffyDOS-Implementierung des C64/C128-Kernals.

**Mein Dank gilt auch Mike Pall** für seine Pionierarbeit mit dem originalen 15 Seconds Copy im Jahr 1986.

| Wer | Was |
|---|---|
| Günther Jilg, Jan Bubela (Dolphin Software) | DolphinDOS, die Grundlage dieses Projekts |
| Mark Fellows / Creative Micro Designs | JiffyDOS |
| Commodore | CBM-DOS 1541 und 1571, C64-Kernal und BASIC, C128-Kernal und Bildschirmeditor |
| Mike Pall | 15 Seconds Copy (1986), die Grundlage von MS-15SECCOPY |
| Pete Rittwage, Markus Brenner | nibtools und MNIB, das Vorbild für MS-NIBCOPY |
| Magnus Lind | Exomizer, der Packer der MS-Tools |
| Das VICE-Team | VICE, der Emulator für Entwicklung und Tests |

## Lizenz, Haftung, Kontakt

Nutzungsbedingungen: [LICENSE.md](LICENSE.md). JiffyDOS wird heute über Jim Brain, RETRO Innovations, lizenziert. Kurz: privater, nicht kommerzieller Gebrauch, kein Verkauf ohne Rücksprache mit dem Entwickler. Dies ist ein privates Hobbyprojekt, ohne jede Gewährleistung und auf eigene Gefahr. Formatieren und Schreiben verändern Disketten unwiderruflich, daher vorher Sicherungskopien anlegen. Beim Kopieren von Disketten sind die Urheberrechte zu beachten.

- Entwickler: Frank Eggen, <frankeggen@emden.net>
- Projekte: <https://github.com/FraEgg/Switchless-Multi-Speeder-Project>
- Freiwillige Spende: [PayPal](https://www.paypal.com/donate/?cmd=_s-xclick&hosted_button_id=Q8HXKYARXKT4L&ssrt=1714757590172)
