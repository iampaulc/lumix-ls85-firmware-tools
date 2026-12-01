# Panasonic Lumix DMC-LS85 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (5,699 functions / 242,781 lines of C)** for the **Panasonic Lumix DMC-LS85** (v1.10, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `a7cadf50a7de0d8c8d63fc80763aa1bd`.
  - SHA-256: `1ddd2ad22262d65b40519150edd309aea144c6af50511b2f20bb43a57275866b`.
- **Full C Decompilation Included (`decompiled/ls85_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x55be0000`** (`mn10300:LE:32:default`).
  - **5,699 functions** decompiled (**99.96% clean**, **242,781 lines of C**, ~5.86 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/ls85_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x55be0000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `LS85_110.bin` | Official v1.10 firmware image |
| `LS85_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin ls85_program.elf auto
```
