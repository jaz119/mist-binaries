MiSTery for MiST (with improved Ethernet / EtherNEC support)
============================================================

This is a custom build of the MiSTery Atari ST/STe core featuring full RTL8019AS-based Ethernet emulation on the cartridge port (EtherNEC compatible).

Why this build?
=====================

The initial implementation of EtherNEC in MiSTery was simplified and proved unstable under real-world network loads.
In this build, it has been replaced by a full-fledged RTL8019AS IP core. This ensures reliable network operation when using standard Atari ST drivers (such as ENEC.STX for STinG/MiNTNet).

Requirements
=====================

- Requires [firmware](https://github.com/jaz119/mist-firmware/releases/tag/latest-build) with the updated NIC API and CDC-ECM USB network driver support.
- A *USB CDC-ECM* compatible network adapter connected to the MiST board (Realtek based 1-2.5 GbE USB dongle).
- Standard MiSTery setup (tos.img on the root of a FAT32/exFAT SD card).


Build Notes & Limitations
=====================

Due to the FPGA logic/memory constraints on the original MiST board (Cyclone III EP3C25), the *TG68K* (68020 CPU option) **was disabled**
during synthesis to accommodate the full RTL8019AS IP block. Only the 68000 (fx68k) CPU mode is available.

Files
=====================

- **mistery_mist_eth.rbf** — MiSTery core with full RTL8019AS Ethernet support.

Upstream
=====================

Based on gyurco/MiSTery.
