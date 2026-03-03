# Wipe Methods

DriveWipe supports 17 wipe methods across three categories: software overwrite, firmware erase, and cryptographic erasure.

## Software Overwrite Methods (Fully Implemented)

These write patterns directly to every sector of the drive. Supported on all platforms (Linux, macOS, Windows).

### Zero Fill (`zero`)
- **Passes**: 1
- **Pattern**: 0x00 everywhere
- **Verification**: No (use `--verify` flag)
- **Use case**: Quick wipe, sufficient for most non-classified data

### One Fill (`one`)
- **Passes**: 1
- **Pattern**: 0xFF everywhere
- **Use case**: Quick wipe, alternative to zero fill

### Random Fill (`random`)
- **Passes**: 1
- **Pattern**: AES-256-CTR PRNG with hardware AES-NI acceleration
- **Use case**: Single-pass random overwrite, good general-purpose method

### DoD 5220.22-M Short (`dod-short`)
- **Passes**: 3
- **Pattern**: Pass 1: 0x00, Pass 2: 0xFF, Pass 3: Random
- **Verification**: Built-in after final pass
- **Use case**: US Department of Defense standard (3-pass variant)

### DoD 5220.22-M ECE (`dod-ece`)
- **Passes**: 7
- **Pattern**: Two rounds of the 3-pass DoD method with a random pass between
- **Verification**: Built-in
- **Use case**: Enhanced security, legacy compliance

### Gutmann (`gutmann`)
- **Passes**: 35
- **Pattern**: 4 random + 27 specific patterns + 4 random
- **Verification**: No
- **Use case**: Legacy method (1996), generally considered overkill for modern drives

### HMG IS5 Baseline (`hmg-baseline`)
- **Passes**: 1
- **Pattern**: 0x00
- **Verification**: Built-in
- **Use case**: UK government baseline standard

### HMG IS5 Enhanced (`hmg-enhanced`)
- **Passes**: 3
- **Pattern**: Pass 1: 0x00, Pass 2: 0xFF, Pass 3: Random
- **Verification**: Built-in
- **Use case**: UK government enhanced standard

### RCMP TSSIT OPS-II (`rcmp`)
- **Passes**: 7
- **Pattern**: Alternating 0x00/0xFF for 6 passes, then random
- **Verification**: No
- **Use case**: Royal Canadian Mounted Police standard

## Firmware Erase Methods (Beta — Linux Live Only)

These use drive firmware commands for hardware-level erasure. Currently only available in the **[Live Environment](Live-Environment)**.

| Method | ID | Description |
|---|---|---|
| ATA Secure Erase | `ata-erase` | Standard ATA security erase |
| ATA Enhanced Erase | `ata-erase-enhanced` | Includes remapped sectors |
| NVMe Format (User Data) | `nvme-format-user` | NVMe Format with SES=1 |
| NVMe Format (Crypto) | `nvme-format-crypto` | NVMe Format with SES=2 (near-instant) |
| NVMe Sanitize (Block) | `nvme-sanitize-block` | NVMe block erase sanitize |
| NVMe Sanitize (Crypto) | `nvme-sanitize-crypto` | Destroy encryption key |
| NVMe Sanitize (Overwrite) | `nvme-sanitize-overwrite` | Pattern overwrite via firmware |
| TCG Opal Crypto Erase | `tcg-opal` | Self-encrypting drive key destruction |

## Choosing a Method

| Drive Type | Recommended Method | Why |
|---|---|---|
| HDD (non-classified) | `zero` or `random` | Single pass is sufficient for modern HDDs |
| HDD (classified) | `dod-short` or `hmg-enhanced` | Multi-pass with verification for compliance |
| SSD (SATA) | `ata-erase` | Software overwrite unreliable due to wear leveling |
| SSD (NVMe) | `nvme-format-crypto` | Near-instant cryptographic erase |
| SED | `tcg-opal` | Destroys encryption key, instant |

> **Warning:** Software overwrite methods on SSDs may not erase all data due to wear leveling, over-provisioning, and remapped sectors. Firmware erase is strongly recommended for SSDs.

## Custom Methods

Define custom methods in `~/.config/drivewipe/config.toml`:

```toml
[[custom_methods]]
id = "my-3pass"
name = "My Three Pass"
description = "Zero, random, zero with verification"
verify_after = true

[[custom_methods.passes]]
pattern_type = "zero"

[[custom_methods.passes]]
pattern_type = "random"

[[custom_methods.passes]]
pattern_type = "zero"
```
