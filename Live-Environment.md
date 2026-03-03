# Live Environment

DriveWipe provides a specialized Linux-based Live Environment designed for high-end server and enterprise decommissioning.

## Overview

The Live Environment is a minimal Linux distribution (built with `musl` and `busybox`) that boots directly into the DriveWipe TUI. This ensures:
1. **No data leakage**: No persistent OS is running that might write swap or temp files to the target drives.
2. **Full hardware access**: Direct access to SATA/SAS/NVMe controllers for firmware-level operations.
3. **Automation**: Support for PXE network booting for mass decommissioning in data centers.

## Boot Methods

### ISO / USB
Download the `drivewipe-live.iso` from the [Releases](https://github.com/KodyDennon/DriveWipe/releases) page and flash it to a USB drive using `dd` or BalenaEtcher.

### PXE Network Boot
DriveWipe supports network booting via UEFI or BIOS.
- **Kernel**: `vmlinuz`
- **Initrd**: `initrd.img` (contains the statically linked TUI)
- **Args**: `console=ttyS0 console=tty0`

## Advanced Features (Linux Only)

These features are powered by the `drivewipe-live` crate and are only available when running on Linux.

### HPA/DCO Detection
Detects **Host Protected Areas (HPA)** and **Device Configuration Overlays (DCO)** that might be used to hide data from standard OS tools.
- **Feature**: View hidden sectors and reset drive to factory max capacity.

### ATA Security Management
Direct management of the ATA Security command set.
- Check security state: `Locked`, `Frozen`, `Expired`
- Manage User/Master passwords
- Secure Erase Unit execution

### Drive Unfreezing
Modern BIOS/UEFI often "freezes" drives during boot to prevent malicious firmware modification. DriveWipe Live can attempt to **unfreeze** drives via a target-specific suspend/resume cycle to enable security erase operations.

## Architecture

The Live Environment uses a statically linked TUI binary (`drivewipe-tui` compiled for `x86_64-unknown-linux-musl`) included in a minimal `cpio` ramdisk. This allow the entire OS to run in RAM, freeing up all physical SATA/SAS ports for drives.
