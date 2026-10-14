# Building from Source

> 🇫🇷 [[Compiler depuis les sources|Compiler-depuis-les-sources]]

## Requirements

- Python 3.10 or later
- `pip install pillow numpy`
- To build the Windows executable: `pip install pyinstaller`, on Windows

## Project files

| File | Role |
| --- | --- |
| `tjc_tft_tool.py` | Engine: format, RLE codec, CRC, encryption, command line, messages (`MSG`), credits (`CREDITS_LIST`) |
| `tjc_tft_gui.pyw` | Tkinter interface, interface strings (`UI`), help button |
| `aide/manuel_fr.html`, `aide/manual_en.html` | Built-in manual |
| `tjc_tft_tool.ico` | Icon |
| `version_info.txt` | Version resource of the .exe |

## Build the Windows .exe

From the source folder, on Windows:

```
pyinstaller --noconfirm --clean --onefile --windowed ^
  --name "TJC TFT Tool" ^
  --icon tjc_tft_tool.ico ^
  --version-file version_info.txt ^
  --add-data "aide;aide" ^
  --add-data "tjc_tft_tool.ico;." ^
  tjc_tft_gui.pyw
```

The executable is created in `dist\`. At runtime, the program looks for the manual and the icon inside the executable (`sys._MEIPASS`), next to the script, and next to the executable.

## Release checklist

1. Update `__version__` in `tjc_tft_tool.py`.
2. Update `filevers`, `prodvers`, `FileVersion` and `ProductVersion` in `version_info.txt`.
3. Test: rebuilding with an empty `modifs` folder must give a file identical to the original (`fc /b` on Windows, `cmp` on Linux).
4. Build the .exe, then zip it with `COPYING`, `LISEZMOI - README.txt` and the `source/` folder (required by the GPL).
5. Create the tag `vX.Y.Z` and the release, and update the [[Changelog]].

## Adding a language

1. Add a block to `MSG` in `tjc_tft_tool.py` (engine messages) and to `UI` in `tjc_tft_gui.pyw` (interface strings), with the same keys as `"en"`.
2. Add the contribution texts for that language in `CREDITS_LIST`.
3. Add a button for the language next to **FR | EN**, and a manual file to `HELP_FILES` and the `aide/` folder.

## Contributing

Bug reports and pull requests are welcome in [Issues](../issues). Please attach the tool's log and, for format-related issues, your display firmware version. Contributions are accepted under the GNU GPL v3 or later.
