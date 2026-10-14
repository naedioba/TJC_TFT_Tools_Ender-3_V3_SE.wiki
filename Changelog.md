# Changelog

> 🇫🇷 [[Historique des versions|Historique-des-versions]]

## v1.0.0 — October 2026

First public release.

- Extract the 2,628 images of the Ender-3 V3 SE `tjc.tft` as PNG
- Rebuild a valid `tjc.tft`: RLE encoder matching the TJC compiler, fonts relocated, header 2 re-encrypted, all four CRCs recalculated
- Check the four CRCs and the file size
- Size report per edited image and remaining free space
- Safeguards: original file protected, dimensions checked, nothing written when images do not fit
- Bilingual French / English graphical interface, language remembered
- Built-in bilingual manual (`? Help` button, F1), works offline
- Command line with `--lang fr|en`
- Windows executable (no installation) and Python version (`pillow`, `numpy` only)
