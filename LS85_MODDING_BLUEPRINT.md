# Panasonic Lumix DMC-LS85 - Reverse Engineering & Modding Blueprint

- **Firmware**: `LS85_110.bin` (v1.10, 6161920 bytes)
- **MD5**: `a7cadf50a7de0d8c8d63fc80763aa1bd` (verified)
- **SHA-256**: `1ddd2ad22262d65b40519150edd309aea144c6af50511b2f20bb43a57275866b`
- **SDRAM VMA**: `0x55be0000`
- **Ghidra 12.2 C**: **5,699 functions** (99.96% clean, 242,781 lines, 5.86 MB)

## Partitions (10)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2c0000` (2816 KB) | `0x00010000` |
| `02` | `storage` | `0x2c4600` | `0x0` (0 KB) | `0x00320000` |
| `03` | `eep_ow_a` | `0x2c4600` | `0x2000` (8 KB) | `0x00320000` |
| `04` | `eep_ow_b` | `0x2c6600` | `0x2000` (8 KB) | `0x00324000` |
| `05` | `eep_adj` | `0x2c8600` | `0x3000` (12 KB) | `0x00328000` |
| `06` | `eep_fix` | `0x2cb600` | `0x5000` (20 KB) | `0x0032b000` |
| `07` | `history` | `0x2d0600` | `0x10000` (64 KB) | `0x00330000` |
| `08` | `osdover` | `0x2e0600` | `0x180000` (1536 KB) | `0x00340000` |
| `09` | `osddata` | `0x460600` | `0x180000` (1536 KB) | `0x004c0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: LS85 v1.10 ===
Partitions: 10
Program VMA (detected): 0x55be0000
Free Code Cave (0xFF) : 0x2184ec..0x2bffff (670.8 KB)
  DMC-          -> 0xff10:"DMC-LS85"
  .upd          -> 0x1ca341:"A:\\LS85e.upd", 0x1ca34d:"A:\\LS85.upd"
  .AHX          -> 0x1d6065:"U\\LS85.AHX", 0x1d6070:"\\LS85E.AHX"
  FIRMWARE.BIN  -> 0x1ec861:"B:\\FIRMWARE.BIN", 0x1ec871:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x1ec843:"B:\\ROMDATA.BIN", 0x1ec852:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x1ec637:"B:\\SETUP.ADJ", 0x1ec645:"A:\\SETUP.ADJ", 0x1ec827:"UB:\\SETUP.ADJ"
  .RW2          -> 0x1ec920:".RW2", 0x1edc5f:".RW2"
  .RAW          -> 0x1ec91a:".RAW", 0x1edc65:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x9606c
```
