# Command Line

> 🇫🇷 [[Ligne de commande|Ligne-de-commande]]

The Python version can be used without the graphical interface. Run the commands from the program folder.

| Command | Effect |
| --- | --- |
| `python tjc_tft_tool.py extract <original.tft> <folder>` | Extracts all images as PNG into `<folder>` |
| `python tjc_tft_tool.py pack <original.tft> <folder> <output.tft>` | Rebuilds `<output.tft>` with the PNGs found in `<folder>` |
| `python tjc_tft_tool.py check <file.tft>` | Verifies the four checksums and the file size |
| `python tjc_tft_tool.py version` | Shows version, copyright and credits |

Add `--lang en` or `--lang fr` anywhere in the command to choose the message language. By default, the system language is used.

## Examples

```
python tjc_tft_tool.py extract tjc_origine.tft images
python tjc_tft_tool.py pack tjc_origine.tft modifs output\tjc.tft
python tjc_tft_tool.py check output\tjc.tft --lang en
```

Put paths containing spaces in quotes: `"C:\My files\tjc_origine.tft"`.

## Sample output of `pack`

```
Report for 1 modified image(s) (size change, + = heavier):
  image    0 (240x320) :   92409 ->   81930 bytes  (-10479)
  Total: -10479 bytes
1 image(s) replaced: [0]
Remaining margin in the resources area: 24847 bytes
File written: output\tjc.tft
  Header 1 CRC    : OK (read 0x814491ce, computed 0x814491ce)
  Header 2 CRC    : OK (read 0x69d3abe1, computed 0x69d3abe1)
  Resources CRC   : OK (read 0x8b4e6e7a, computed 0x8b4e6e7a)
  File CRC        : OK (read 0xd8155da0, computed 0xd8155da0)
  File size       : OK (read 0x00722e7c, computed 0x00722e7c)
```

## Use as a Python module

```python
import tjc_tft_tool as t
t.set_lang("en")
t.cmd_extract("tjc_origine.tft", "images")
t.cmd_pack("tjc_origine.tft", "modifs", "tjc.tft")
t.cmd_check("tjc.tft")
```

On error (wrong dimensions, not enough space, unsupported file), the functions raise `SystemExit` with an explanatory message and write nothing.
