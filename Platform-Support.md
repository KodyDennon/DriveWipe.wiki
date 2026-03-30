# Platform Support

DriveWipe provides full native support for Linux, macOS, and Windows.

## Implementation Status

| Feature | Linux | macOS | Windows |
|---|---|---|---|
| Drive enumeration | Full (sysfs) | Full (diskutil) | Full (SetupDi/WMI) |
| Raw device I/O | Full (O_DIRECT) | Full (F_NOCACHE) | Full (CreateFileW) |
| Boot drive detection | Full (/proc/mounts) | Full (/sbin/mount) | Full (WMI/Volumes) |
| Software wipe methods | Full (21 methods) | Full (21 methods) | Full (21 methods) |
| Firmware wipe methods | **Full** | **Limited** (nvme-cli) | **Full** (ATA/NVMe) |
| ATA security state | Yes (Native) | No | Yes (Query) |
| SMART health | Yes | Yes | Yes |
| HPA/DCO detection | Yes (Live only) | No | No |

## Linux

Best platform support. The tool uses:
- `/sys/block/` (sysfs) for drive enumeration
- `/proc/mounts` for boot drive detection
- `O_DIRECT | O_NOFOLLOW` for cache-bypass I/O with symlink attack prevention
- `BLKSSZGET` ioctl for block size detection
- Block device validation via `is_block_device()`

**Live Environment:**
On Linux, DriveWipe can access low-level hardware features like ATA Security, HPA, and DCO detection. See [Live Environment](Live-Environment) for details.

## macOS

Full software wipe support. The tool uses:
- `diskutil list -plist` and `diskutil info -plist` for drive enumeration
- `/sbin/mount` for boot drive detection
- `F_NOCACHE` (fcntl) + `O_NOFOLLOW` for cache-bypass I/O with symlink protection
- `DKIOCGETBLOCKSIZE` ioctl for block size detection
- `/dev/rdisk*` raw device paths

**Limitations:**
- ATA passthrough is very limited on macOS due to SIP and restricted hardware access.
- Recommend using the Linux-based [Live Environment](Live-Environment) for firmware erase operations.

## Windows

Full support as of v1.3.0. The tool uses:
- `SetupDi` and WMI for precise drive enumeration
- `CreateFileW` with `FILE_FLAG_NO_BUFFERING | FILE_FLAG_WRITE_THROUGH` for bypass I/O
- `DeviceIoControl` for querying disk geometry and length
- `IOCTL_DISK_SET_DISK_ATTRIBUTES` to offline disks for write access (automatically brought back online on completion)
- `OVERLAPPED` struct for atomic positioned I/O (no seek+write race conditions)
- `SetThreadExecutionState` for sleep prevention during long operations
- `SeBackupPrivilege` and `SeRestorePrivilege` for raw disk access

**Requirements:**
- **Administrator privileges** are required to open physical drive handles (`\\.\PhysicalDriveN`).
- Drives are taken **offline** automatically for write operations and **brought back online** when the device handle is closed.
