# Editing Images

> 🇫🇷 [[Modifier les images|Modifier-les-images]]

## Three rules

| Rule | Why |
| --- | --- |
| **Same dimensions** | The display draws each image at a fixed position. A different size is rejected: *Wrong dimensions, nothing was written*. |
| **PNG only** | JPG adds invisible colour noise that ruins compression and makes the image much heavier. |
| **Same file name** | The tool finds each image by the number at the start of its name (`0000_…`). |

Put **only the images you change** in your `modifs` folder. Every other image is copied unchanged from the original file. An image whose pixels are identical to the original is not counted as modified.

## Free space

The display file has a fixed-size resources area. The original file leaves only **about 14 KB** free, so edited images must compress at least as well as the originals overall.

| Compresses well | Compresses poorly |
| --- | --- |
| Flat colours | Gradients |
| Sharp shapes, pixel art | Photos, textures |
| Text on a plain background | Soft shadows, blur, glow |

After each rebuild, the log lists edited images from heaviest to lightest, with their old and new sizes, and shows the **remaining margin**. If the images do not fit, nothing is written and the tool tells you by how many bytes they exceed.

The boot screen (`0000_240x320.png`, about 92 KB) is the heaviest image: simplifying its background frees a lot of space for the others.

## Colours

The display uses **RGB565** (65,536 colours). Colours are rounded to the nearest RGB565 value: the difference is at most a few levels per channel. Very fine gradients may show slight banding.

## Finding the right image

- Many interface texts are images, **one per language**. To change a French label, edit the French image.
- Browse the `images` folder with large thumbnails; images are numbered in the order the display stores them, so related images are often next to each other.

## Recommended editors

Any editor that saves PNG at the exact size works: GIMP, Paint.NET, Krita, Photopea (online), Photoshop. Disable any "resize canvas" or "export scale" option when saving.
