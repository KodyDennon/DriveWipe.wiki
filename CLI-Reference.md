# CLI Reference

## Global Options

| Flag | Description |
|---|---|
| `--verbose` / `-v` | Enable debug logging |
| `--config <path>` | Use custom config file |
| `--version` | Show version |
| `--help` | Show help |

## Commands

### `drivewipe list`

List all detected drives.

```bash
sudo drivewipe list [--format <table|json>]
```

### `drivewipe info`

Show detailed information about a drive.

```bash
sudo drivewipe info --device <path>
```

### `drivewipe wipe`

Wipe a drive with the specified method.

```bash
sudo drivewipe wipe --device <path> --method <id> [options]
```

| Option | Description |
|---|---|
| `--device <path>` | Device path (e.g., /dev/sda) |
| `--method <id>` | Wipe method ID (e.g., zero, dod-short) |
| `--verify` | Run read-back verification after wipe |
| `--report-pdf <path>` | Generate PDF certificate |
| `--force` | Skip interactive confirmation (requires --yes-i-know-what-im-doing) |
| `--yes-i-know-what-im-doing` | Required with --force |

### `drivewipe verify`

Verify a previously wiped drive.

```bash
sudo drivewipe verify --device <path> --pattern <zero|random>
```

### `drivewipe report`

Generate a report from a saved session.

```bash
drivewipe report --input <json-path> --format <json|pdf> [--output <path>]
```

### `drivewipe queue`

Manage batch wipe operations.

```bash
sudo drivewipe queue add --device <path> --method <id>
sudo drivewipe queue start [--parallel <n>]
sudo drivewipe queue status
sudo drivewipe queue cancel
```

### `drivewipe resume`

Resume interrupted wipe sessions.

```bash
sudo drivewipe resume --list          # Show resumable sessions
sudo drivewipe resume --auto          # Auto-resume all
sudo drivewipe resume --session <id>  # Resume specific session
```
