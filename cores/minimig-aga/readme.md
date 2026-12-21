Minimig-AGA for MiST (with Ethernet)
=====================================================

This is a custom build of the MinimigAGA-MiST-TC64 core featuring Zorro II Ethernet card emulation (based on RTL8019AS IP block).

Why this build?
=====================

The upstream Minimig core for MiST currently lacks functional network support.
This build adds *X-Surf 10* compatible network interface that works with standard AmigaOS drivers (such as *xsurfnet.device*) and TCP/IP stacks (Roadshow, MiamiDX, AmiTCP_NG).

Requirements
=====================

- Requires [firmware](https://github.com/jaz119/mist-firmware/releases/tag/latest-build) with the updated NIC API and CDC-ECM USB network driver support.
- A *USB CDC-ECM* compatible network adapter connected to the MiST board (Realtek based 1-2.5 GbE USB dongle).
- Standard Minimig setup (kick.rom on the root of a FAT32/exFAT SD card).


Build Notes & Limitations
=====================

Due to the FPGA logic/memory constraints on the original MiST board (Cyclone III EP3C25),
the following optional features **were disabled** during synthesis to fit the RTL8019AS Ethernet controller:
- *HRTmon*
- *Drive Sounds*

Files
=====================

- **minimig_mist_eth.rbf** — Minimig-AGA core with Ethernet support.
- MinimigUtils.adf — Utilities disk (RTG, Akiko C2P, FAT95, wheel mouse).
- minimig_boot_art.zip — Optional boot animation assets.

Upstream
=====================

Based on minimig-dev/MinimigAGA-MiST-TC64.
