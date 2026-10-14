# Installation

> 🇫🇷 [[Installer]]

Two versions are available from the [Releases](../releases) page.

## Windows version (.exe) — recommended

1. Download `TJC_TFT_Tool_1.0_Windows.zip`.
2. Unzip it anywhere.
3. Double-click **`TJC TFT Tool.exe`**. No installation is needed; the manual is built in.

On first launch, Windows SmartScreen may show *"Windows protected your PC"* because the program is not digitally signed. Click **More info**, then **Run anyway**.

| File | Role |
| --- | --- |
| `TJC TFT Tool.exe` | The complete program, with its manual |
| `LISEZMOI - README.txt` | Short bilingual instructions |
| `COPYING` | Full text of the GNU GPL v3 |
| `source/` | Source code of the program |

## Python version (Windows, Linux, macOS)

1. Install **Python 3** from python.org. On Windows, tick **Add python.exe to PATH** in the installer.
2. Check the installation: `python --version`
3. Install the two libraries: `python -m pip install pillow numpy`
4. Download `TJC_TFT_Tool_1.0_Python.zip` and unzip it, ideally in a folder with a short path (e.g. `C:\ecran`).
5. Double-click `tjc_tft_gui.pyw`, or run `python tjc_tft_gui.pyw`.

| File | Role |
| --- | --- |
| `tjc_tft_gui.pyw` | Graphical interface |
| `tjc_tft_tool.py` | Engine, also usable from the [[Command Line]] |
| `aide/` | Built-in manual (French and English) |
| `tjc_tft_tool.ico` | Window icon |
| `COPYING` | License |

On Windows, type `python`, not `python3`: the latter often opens the Microsoft Store.

Tkinter, used for the interface, ships with Python on Windows and macOS. On some Linux distributions, install it separately (e.g. `sudo apt install python3-tk`).

Next step: [[Quick Start]].
