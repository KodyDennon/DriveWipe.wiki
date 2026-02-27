# Getting Started

## Prerequisites

- **Rust 1.85+** (2024 edition)
- **Root/Administrator privileges** (required for raw device access)

## Building from Source

```bash
git clone https://github.com/KodyDennon/DriveWipe.git
cd DriveWipe
cargo build --release
```

The release binaries will be at:
- `target/release/drivewipe` (CLI)
- `target/release/drivewipe-tui` (TUI)

## Installing

```bash
cargo install --path crates/drivewipe-cli
cargo install --path crates/drivewipe-tui
```

## Your First Wipe

### 1. List available drives

```bash
sudo drivewipe list
```

This shows all detected drives with model, serial, capacity, and type.

### 2. Inspect a specific drive

```bash
sudo drivewipe info --device /dev/sda
```

### 3. Wipe the drive

```bash
sudo drivewipe wipe --device /dev/sda --method zero
```

You'll be asked to:
1. Confirm the drive details are correct
2. Type the device path to confirm
3. Wait through a 3-second countdown

### 4. Verify the wipe

```bash
sudo drivewipe verify --device /dev/sda --pattern zero
```

### 5. Generate a report

A JSON report is auto-generated. For a PDF certificate:

```bash
drivewipe report --input ~/.local/share/drivewipe/sessions/<uuid>.report.json --format pdf --output certificate.pdf
```

## Next Steps

- Read the [Wipe Methods](Wipe-Methods) guide to choose the right method
- Check [Safety](Safety) to understand the confirmation flow
- Try the [TUI](TUI-Guide) for an interactive experience
