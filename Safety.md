# Safety & Confirmation

DriveWipe includes multiple safety mechanisms to prevent accidental data loss.

## Boot Drive Protection

The tool refuses to wipe the drive containing the running operating system. This is detected by checking:
- **Linux**: `/proc/mounts` for the root filesystem device (fail-closed: assumes boot drive on read error)
- **macOS**: `/sbin/mount` output for the root filesystem
- **Windows**: `IOCTL_VOLUME_GET_VOLUME_DISK_EXTENTS` for boot volume mapping

## Symlink Attack Prevention

Device paths are opened with `O_NOFOLLOW` on both Linux and macOS to prevent TOCTOU symlink attacks. This prevents a race condition where a device path could be replaced with a symlink pointing to a different device between validation and open.

## Read-Only Device Access

When performing read-only operations (forensic scans, partition listing, health checks), devices are opened without write permissions. This prevents accidental data modification during inspection operations. Disk unmounting is also skipped for read-only access.

## Multi-Step Confirmation

### CLI Wipe
1. **Review drive details** — Model, serial number, capacity, and type are displayed
2. **Type the device path** — You must type the full device path (e.g., `/dev/sda`) to confirm
3. **Wait through countdown** — A 3-second countdown with abort option

### CLI Clone & Partition Operations
Clone and partition commands now require explicit confirmation before proceeding with destructive operations.

### GUI
1. **Review drive list** — Selected drives shown with full paths
2. **Type "YES"** — Text input requiring exact match
3. **Device paths displayed** — Each target device path shown in the confirmation screen

### TUI
- Wipe: Type "YES" + 3-second countdown
- Partition delete: Double-press confirmation (press 'd' twice)
- Clone: Boot drive rejection when setting target

## Warnings

- **SSD + Software Overwrite**: If you select a software wipe method for an SSD, you'll see a warning that wear leveling makes software overwrite unreliable. Firmware erase is recommended.
- **USB-Attached Drive**: Firmware commands may fail through USB bridges/adapters.
- **ATA Security Frozen**: If the drive's ATA security is in "frozen" state, firmware erase cannot proceed. Suspend/resume the system to unfreeze.
- **HPA/DCO Hidden Areas**: If hidden areas are detected, software overwrite cannot reach them.
- **Privilege Warning**: GUI and TUI display a warning at startup if not running with elevated privileges.

## Audit Log Integrity

Audit log entries are signed with HMAC-SHA256 using a chained hash (each entry's HMAC includes the previous entry's HMAC). This allows detection of log tampering for compliance purposes.

## Force Mode

For scripted/automated use, `--force` bypasses interactive confirmation but requires:
- Explicit `--device <path>` (no interactive selection)
- Explicit `--method <id>` (no default)
- `--yes-i-know-what-im-doing` flag (intentionally hard to typo)

All safety warnings are still logged even in force mode.
