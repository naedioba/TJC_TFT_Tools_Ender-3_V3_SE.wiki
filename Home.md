# TJC TFT Tool

> 🇫🇷 **Version française : [[Accueil]]**

**TJC TFT Tool** lets you customize the images of the Creality **Ender-3 V3 SE** display: boot screen, icons, backgrounds and labels.

It extracts the 2,628 images stored in the display file `tjc.tft` as PNG files, then rebuilds a new `tjc.tft` that the display accepts, with all its checksums recalculated. Unchanged images are copied byte for byte; edited images are re-encoded exactly like the TJC compiler does.

## At a glance

| | |
| --- | --- |
| Supported display | Ender-3 V3 SE stock display (TJC, T1 series), file `tjc.tft` |
| Platforms | Windows (.exe, no installation) · any system with Python 3 |
| Interface | Graphical, bilingual French / English · command line |
| Manual | Built in (`? Help` button or F1), works offline |
| License | GNU GPL v3 or later |

## Workflow

1. **Extract** the images from the original `tjc.tft`.
2. **Edit** the images you want to change, keeping their exact dimensions.
3. **Rebuild** a new `tjc.tft`.
4. **Check** it, then flash it to the printer.

Start with **[[Installation]]**, then follow the **[[Quick Start]]**.

## Pages

- [[Installation]]
- [[Quick Start]]
- [[Editing Images]]
- [[Command Line]]
- [[Troubleshooting]]
- [[FAQ]]
- [[How It Works]]: technical description of the `tjc.tft` format
- [[Building from Source]]
- [[Credits and License]]
- [[Changelog]]

## Important

- **Always keep a copy of the original `tjc.tft`.** Flashing it again restores the stock display.
- This software is not affiliated with Creality, TJC or Nextion and comes without any warranty.

## Credits

This tool builds on the reverse-engineering work of **Clark Scheff (0xD34D)** and **Max Zuidberg (UNUF project)**. See [[Credits and License]].
