# Nikon 1 AW1 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Nikon 1 container decryption (`0x20` plaintext spaces + 3-table XOR with 512-entry `T3`), module + package CRC-16 (`0x1021`) verification, bit-for-bit repacking, and **Ghidra 12.2 C decompilation (19022 functions)** for the **Nikon 1 AW1** (`AW1_0111.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL** — bit-for-bit verified `unpack` / `repack` with module + package CRC-16 regeneration
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `AW1_0111.bin` (24.56 MB)
- **SHA-256**: `4c7916f29c6484119da88d4c8890d51adc14464a9eff13124c84cdc7546199c2`
- **Modules**: `ax0820_11101.bin`, `bx0820_11101.bin`
- **Ghidra 12.2 Decompilation**: **19022 functions** exported (`decompiled/ax0820_11101.c.gz`).

## Quick Usage

```bash
node open-camera-firmware.mjs info AW1_0111.bin
node open-camera-firmware.mjs unpack AW1_0111.bin unpacked/
node open-camera-firmware.mjs --brand nikon repack unpacked/ AW1_0111_custom.bin
```
