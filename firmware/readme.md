Custom MiST Firmware
=====================

This is a custom build of the MiST firmware from the *clean* branch of *jaz119/mist-firmware*,
refactored to remove outdated code, reduce Flash/RAM usage, and improve USB and network performance.

Key Improvements
=====================

- New standard CDC-ECM USB network driver (compatible with Realtek-based 1–2.5 GbE adapters) and unified NIC API supporting *X-Surf 10* in Minimig-AGA and *EtherNEC/NetUSBee* in MiSTery.
- Optimized USB Stack: Interrupt-driven MAX3421e handling (INT pin instead of SPI polling), improved hub event handling, better HID compatibility in Report mode, and robust retry/NAK timeouts.
- Storage & Core Loading: Updated FatFs (0.16), SD card hot-swap support, faster FPGA core loading, and full ACSI/ICD/SCSI-2 support with hot-swappable images for Atari ST.
- Reduced Memory Footprint: Legacy V1/ST core support, and unused memory-heavy drivers (ASIX/PL2303) are removed or disabled by default (see the full changelog and memory stats in the clean branch README).

Files
=====================

- *firmware.upg* — Firmware update file for flashing directly via the MiST OSD menu.
- *firmware.bin* — Raw binary image for flashing via USB (SAM-BA / BOSSA) or JTAG.
- mist.inf — Windows driver information file for USB flashing mode.

Unbricking
=====================

If an OSD update fails, the board can be recovered using firmware.bin via:
- USB with official SAM-BA
- USB with BOSSA
- JTAG

Upstream
=====================

Based on mist-devel/mist-firmware.
