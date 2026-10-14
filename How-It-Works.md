# How It Works

> 🇫🇷 [[Fonctionnement technique|Fonctionnement-technique]]

This page documents the `tjc.tft` format as observed on the Ender-3 V3 SE display firmware (TJC, T1 series) and as implemented in `tjc_tft_tool.py`. All values are little-endian. Fields not listed here are copied unchanged.

## File layout

| Range | Content |
| --- | --- |
| `0x00`–`0xC7` | Header 1 (plain) |
| `0xC8`–`0x18F` | Header 2 (49 encrypted words + plain CRC) |
| … | Bootloader / other data (unchanged) |
| `0x10000` → `0x10000 + resources size` | Resources area: section table, other resources, **pictures**, **fonts**, zero padding |
| after the resources area | User code (unchanged) |
| last 4 bytes | Whole-file CRC |

## Header 1

| Offset | Meaning |
| --- | --- |
| `0x15` | Model series: `100` = T1. Other values are refused. |
| `0x34` | Resources area address (`0x10000`) |
| `0x38` | Number of sections in the section table |
| `0x3C` | Total file size |
| `0x40` | Resources area size (`0x700000`, fixed) |
| `0x44` | **Resources CRC** |
| `0xC4` | **Header 1 CRC** (over `0x00`–`0xC3`) |

## Header 2

The 49 words at `0xC8`–`0x18B` are encrypted with a keystream derived from a fixed nonce and key; each word's transform is independent of the data, so encryption is the exact inverse of decryption. The algorithm comes from Clark Scheff's work. The CRC at `0x18C` is stored in clear and computed over the **encrypted** bytes.

Decrypted words used by the tool:

| Word (offset) | Meaning |
| --- | --- |
| 8 (`0xE8`) | Absolute address of the pictures block |
| 12 (`0xF8`) | Absolute address of the fonts block |
| 15 (`0x104`) | Number of pictures (2,628) |

## Section table

At `0x10000`, one 12-byte entry per section: offset relative to `0x10000`, size, and a third word kept as is. The tool locates the pictures and fonts sections by matching their offsets with header 2.

## Pictures block

A table of 24-byte entries, one per picture, followed by the picture data:

| Bytes | Field |
| --- | --- |
| 0–3 | Flags (kept as is) |
| 4–7 | Picture index |
| 8–11 | Data offset, relative to the start of the pictures block |
| 12–13 | Width |
| 14–15 | Height |
| 16–19 | Data size |
| 20–23 | Reserved |

Each picture starts with a 20-byte header. If byte 0 is `0`, raw RGB565 pixels follow. If byte 0 is `4`, the data is RLE-compressed and the word at offset 4 gives the end of the RLE data.

### RLE format

- The picture is encoded in **bands of 4 rows**; a run never crosses a band boundary.
- Data is a sequence of **20-byte groups**: a 32-bit word of eight 4-bit counts, then eight RGB565 colours.
- If the first count is `0xF`, the group holds **8 raw pixels** (the encoder writes the word `0x1111111F`).
- Otherwise each count repeats its colour; the first count is at most 14, the others at most 15. Unused slots keep the colour bytes of the previous group.
- After the RLE data, a **band index** lists, for each band, the offset of its first group and the offset of a byte list giving the number of pixels decoded by each group.
- A picture is compressed only if the result is smaller than the raw data.

The encoder reproduces the TJC compiler output: re-encoding the 1,994 compressed pictures of the original file gives identical bytes, except two pictures whose unused padding bytes contained uninitialised memory.

## Checksums

All four use the same CRC: **CRC-32, polynomial `0x04C11DB7`, initial value `0xFFFFFFFF`, not reflected, no final XOR, where each byte is processed as a 32-bit big-endian word `00 00 00 b`.** This is the algorithm documented by the UNUF project (Max Zuidberg).

| CRC | Stored at | Covers |
| --- | --- | --- |
| Header 1 | `0xC4` | `0x00`–`0xC3` |
| Header 2 | `0x18C` | encrypted bytes `0xC8`–`0x18B` |
| Resources | `0x44` | the whole resources area, padding included |
| File | last 4 bytes | everything except the last 4 bytes, then XOR with `file[0x03] ^ file[0x2E] ^ file[0x3C]` |

The implementation uses Python's standard `zlib.crc32` with bit-reversed input and output, so no extra library is needed.

## Rebuild steps

1. Keep original data for unchanged pictures; re-encode edited ones.
2. Rebuild the pictures block (table + data) and place the fonts block right after it.
3. Check that everything fits in the resources area; pad the rest with zeros.
4. Update the section table and the fonts address in header 2, then re-encrypt header 2.
5. Recompute the CRCs in order: header 2, resources, header 1, whole file.

The file size never changes.
