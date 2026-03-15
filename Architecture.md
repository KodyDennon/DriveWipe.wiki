# Architecture

## Crate Structure

```
DriveWipe/
├── crates/
│   ├── drivewipe-core/     # Library — all business logic
│   ├── drivewipe-cli/      # CLI binary (drivewipe)
│   ├── drivewipe-tui/      # TUI binary (drivewipe-tui)
│   ├── drivewipe-gui/      # GUI binary (iced framework)
│   ├── drivewipe-live/     # Linux-specific hardware features
│   └── xtask/              # Build automation
```

## Core Traits

### `WipeMethod`
Defines a multi-pass erasure strategy.
- `name()`, `id()`, `description()`, `pass_count()`
- `pattern_for_pass(pass) -> Box<dyn PatternGenerator>`
- `includes_verification() -> bool`
- `is_firmware() -> bool`

### `PatternGenerator`
Produces fill data for a single pass.
- `fill(buf: &mut [u8])` — fills buffer with pattern bytes
- Implementations: `ZeroFill`, `OneFill`, `ConstantFill`, `RandomFill`, `RepeatingPattern`

### `RawDeviceIo`
Direct disk I/O with cache bypass.
- `write_at(offset, buf)`, `read_at(offset, buf)`
- `capacity()`, `block_size()`, `sync()`
- Platform implementations: 
  - **Linux**: `O_DIRECT | O_SYNC`
  - **macOS**: `F_NOCACHE` (fcntl)
  - **Windows**: `CreateFileW` with `FILE_FLAG_NO_BUFFERING`

### `DriveEnumerator`
Drive detection and inspection.
- `enumerate() -> Vec<DriveInfo>`
- `inspect(path) -> DriveInfo`

### `Verifier`
Read-back verification after wipe.
- `verify(device, session_id, progress_tx) -> Result<bool>`
- Implementations: `ZeroVerifier`, `PatternVerifier`

### `ReportGenerator`
Report output generation.
- `generate(result) -> Result<Vec<u8>>`
- `file_extension() -> &str`
- Implementations: `JsonReportGenerator`, `PdfReportGenerator`

## Progress Event System

All frontends receive the same `ProgressEvent` enum via crossbeam channels:
- `SessionStarted`, `PassStarted`, `BlockWritten`, `PassCompleted`
- `VerificationStarted`, `VerificationProgress`, `VerificationCompleted`
- `Error`, `Interrupted`, `Completed`

## Cancellation

Cooperative cancellation via `CancellationToken` (backed by `Arc<AtomicBool>`). The wipe engine checks the token between block writes and stops gracefully, saving state for resume.
