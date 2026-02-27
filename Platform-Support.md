# Platform Support

## Implementation Status

| Feature | Linux | macOS | Windows |
|---|---|---|---|
| Drive enumeration | Full (sysfs) | Full (diskutil) | Stub |
| Raw device I/O | Full (O_DIRECT) | Full (F_NOCACHE) | Stub |
| Boot drive detection | Full (/proc/mounts) | Full (/sbin/mount) | Stub (always false) |
| Software wipe methods | Full | Full | Blocked (needs I/O) |
| Firmware wipe methods | Stub | Stub | Stub |
| ATA security state | Not yet | Not yet | Not yet |
| SMART health | Not yet | Not yet | Not yet |
| HPA/DCO detection | Not yet | Not yet | Not yet |

## Linux

Best platform support. The tool uses:
- `/sys/block/` (sysfs) for drive enumeration
- `/proc/mounts` for boot drive detection
- `O_DIRECT | O_SYNC | O_NOFOLLOW` for cache-bypass I/O
- `BLKSSZGET` ioctl for block size detection
- Block device validation via `is_block_device()`

## macOS

Full software wipe support. The tool uses:
- `diskutil list -plist` and `diskutil info -plist` for drive enumeration
- `/sbin/mount` for boot drive detection
- `F_NOCACHE` (fcntl) for cache-bypass I/O
- `DKIOCGETBLOCKSIZE` ioctl for block size detection
- `/dev/rdisk*` raw device paths

**Limitations:**
- ATA passthrough is very limited on macOS
- NVMe access requires private IONVMeFamily APIs
- Recommend using Linux for firmware erase operations

## Windows

Currently stubs only. Planned implementation:
- `SetupDi` + WMI for drive enumeration
- `CreateFileW` with `FILE_FLAG_NO_BUFFERING | FILE_FLAG_WRITE_THROUGH` for I/O
- `DeviceIoControl` for ATA/NVMe passthrough
- `\\.\PhysicalDriveN` device paths
- Administrator privileges required
