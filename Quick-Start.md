# Quick Start

> 🇫🇷 [[Démarrage rapide|Demarrage-rapide]]

This page replaces the boot screen in about ten minutes.

## 0. Back up the original

Copy Creality's `tjc.tft`, rename the copy `tjc_origine.tft`, and keep another copy somewhere safe. **Always start from this file.**

## 1. Extract

1. Open **TJC TFT Tool**.
2. **Original .tft file** → choose `tjc_origine.tft`. The tool suggests an `images` folder and an `output\tjc.tft` file next to it.
3. Click **Extract images**. The log shows *2628 images extracted*.

Each image is named `number_widthxheight.png`. Image `0000_240x320.png` is the boot screen.

## 2. Edit

1. Create a `modifs` folder.
2. Copy `0000_240x320.png` into it.
3. Edit it in any image editor and save it **as PNG, same name, same 240×320 size**.

See [[Editing Images]] for the rules and tips.

## 3. Rebuild

1. **Images folder** → choose `modifs`.
2. **Output .tft file** → e.g. `output\tjc.tft`.
3. Click **Rebuild .tft**.

The log shows the size of each edited image, the remaining free space and the four checksums. They must all read **OK**.

## 4. Check and flash

1. Click **Check a .tft**: the log must end with *File is consistent.*
2. Copy the new `tjc.tft` to the SD card, following Creality's display update procedure for your version.
3. Printer off, insert the card, switch on, and wait until the update ends **without cutting the power**.

To go back to the stock display, flash `tjc_origine.tft` the same way, renamed `tjc.tft`.

## Interface overview

| Area | Contents |
| --- | --- |
| Top right | `? Help` button (or F1) and **FR \| EN** language selector |
| Fields | Original .tft file, images folder, output .tft file |
| Main buttons | Extract images · Rebuild .tft · Check a .tft |
| Log | Green when all is well, red on error |
| Bottom | Status, credits, *About & credits* |

The language choice is remembered between sessions.
