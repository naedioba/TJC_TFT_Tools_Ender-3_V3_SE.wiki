# Troubleshooting

> 🇫🇷 [[Dépannage|Depannage]]

## Installation and startup

| Message or symptom | Cause | Fix |
| --- | --- | --- |
| *Windows protected your PC* | The .exe is not digitally signed | **More info → Run anyway** |
| The antivirus blocks or deletes the .exe | Common false positive for programs packaged with PyInstaller | Allow the file, or use the Python version |
| The .exe takes a few seconds to open | It unpacks itself in memory at startup | Normal |
| *Python was not found… Microsoft Store* | On Windows, `python3` points to the Store | Type `python` |
| *Cannot load tjc_tft_tool.py* | File missing next to the interface, or libraries not installed | Keep both files together; run `python -m pip install pillow numpy` |
| Double-clicking the .pyw does nothing | Python not associated with .pyw files | Reinstall Python with the PATH option, or run `python tjc_tft_gui.pyw` |
| `No module named tkinter` (Linux) | Tkinter not installed | `sudo apt install python3-tk` (or your distribution's equivalent) |
| *Manual not found* | Python version: `aide` folder missing or moved | Put `aide/` back next to `tjc_tft_gui.pyw` |

## Extraction and rebuild

| Message or symptom | Cause | Fix |
| --- | --- | --- |
| `FileNotFoundError` | Wrong path or current folder | Use **Browse…**, or give the full path in quotes |
| *This file is not a TJC T1-series .tft* | File from another display or printer | Use the Ender-3 V3 SE `tjc.tft` |
| *Wrong dimensions, nothing was written* | Image resized while editing | Restore the size shown in the file name |
| *The modified images exceed the available space by N bytes* | Images too detailed (gradients, photo, JPG noise) | Simplify the images at the top of the report, or lighten the boot screen. See [[Editing Images]] |
| Original margin larger than about 14 KB | You started from an already modified file | Start again from `tjc_origine.tft` |
| A CRC line reads **ERROR** | File damaged or modified by another tool | Do not flash it; rebuild from the original |
| Garbled accents in the Windows console | Console encoding | No effect on the files produced |

## On the printer

| Symptom | What to do |
| --- | --- |
| The display refuses the file | Run **Check a .tft** on it. If all checks are OK, make sure you followed Creality's display update procedure and that the file is named `tjc.tft`. |
| An image looks wrong or shifted | Check its dimensions and that you edited the right image (language variants). |
| You want the stock display back | Flash `tjc_origine.tft`, renamed `tjc.tft`. |

Still stuck? Open an [issue](../issues) with the tool's log output and your display firmware version.
