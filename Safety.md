# Safety & Confirmation

DriveWipe includes multiple safety mechanisms to prevent accidental data loss.

## Boot Drive Protection

The tool refuses to wipe the drive containing the running operating system. This is detected by checking:
- **Linux**: `/proc/mounts` for the root filesystem device
- **macOS**: `/sbin/mount` output for the root filesystem
- **Windows**: Not yet implemented (always returns false — extra caution needed)

## Multi-Step Confirmation

When wiping a drive interactively, you must:

1. **Review drive details** — Model, serial number, capacity, and type are displayed
2. **Type the device path** — You must type the full device path (e.g., `/dev/sda`) to confirm
3. **Wait through countdown** — A 3-second countdown with abort option

## Warnings

- **SSD + Software Overwrite**: If you select a software wipe method for an SSD, you'll see a warning that wear leveling makes software overwrite unreliable. Firmware erase is recommended.
- **USB-Attached Drive**: Firmware commands may fail through USB bridges/adapters.
- **ATA Security Frozen**: If the drive's ATA security is in "frozen" state, firmware erase cannot proceed. Suspend/resume the system to unfreeze.
- **HPA/DCO Hidden Areas**: If hidden areas are detected, software overwrite cannot reach them.

## Force Mode

For scripted/automated use, `--force` bypasses interactive confirmation but requires:
- Explicit `--device <path>` (no interactive selection)
- Explicit `--method <id>` (no default)
- `--yes-i-know-what-im-doing` flag (intentionally hard to typo)

All safety warnings are still logged even in force mode.
