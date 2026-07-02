# Icon Alpha Forge

A single-file HTML tool that converts a JPG/PNG image into a white silhouette with an alpha channel — the exact format Android requires for status-bar notification icons.

## Why you need this

Android ignores color in notification icons. If you hand it a colored PNG, the OS either flattens it to a gray blob or renders it wrong. What it actually wants is:

- Every pixel colored pure white `#FFFFFF`
- Transparency (alpha) doing all the shape work

This tool takes a normal image and remaps it: brightness becomes alpha, and RGB is forced to white everywhere.

```
#000000  →  alpha 0   (fully transparent)
#FFFFFF  →  alpha 255 (fully opaque white)
```

## Usage

1. Open `icon-alpha-forge.html` in any browser (no install, no server, no build step — it's fully self-contained).
2. Drag in a JPG or PNG, or click the drop zone to browse.
3. Adjust settings if needed:
   - **Mapping direction** — flip to "Black = opaque" if your source is a dark silhouette on a light/white background.
   - **Threshold cutoff** — pushes near-black pixels to fully transparent, useful for cleaning up JPEG noise or faint gray backgrounds.
   - **Alpha curve (gamma)** — bends the brightness→alpha curve; raise it to sharpen edges on low-contrast source art, lower it to keep soft/faded areas visible.
4. Check the four previews:
   - Checkerboard — raw alpha result
   - Light surface — how it looks on a bright background
   - Status bar mock — how it'll actually look in the Android notification tray
5. Click **Download PNG**.

## Exporting for Android

Android expects the icon at multiple densities under `res/drawable-*dpi/`. Base size for a notification icon is **24×24dp**.

| Density | Folder | Pixel size |
|---|---|---|
| mdpi | `drawable-mdpi` | 24×24 |
| hdpi | `drawable-hdpi` | 36×36 |
| xhdpi | `drawable-xhdpi` | 48×48 |
| xxhdpi | `drawable-xxhdpi` | 72×72 |
| xxxhdpi | `drawable-xxxhdpi` | 96×96 |

Recommended workflow: convert your **highest-resolution** source image once with this tool, then resize that single alpha PNG down to each size above (e.g. in Figma, ImageMagick, or an online resizer). Resizing after conversion keeps edges cleaner than re-running the tool at each size.

```bash
# example with ImageMagick, starting from a 192x192 export
convert notification-icon-alpha.png -resize 96x96  drawable-xxxhdpi/ic_notification.png
convert notification-icon-alpha.png -resize 72x72   drawable-xxhdpi/ic_notification.png
convert notification-icon-alpha.png -resize 48x48   drawable-xhdpi/ic_notification.png
convert notification-icon-alpha.png -resize 36x36   drawable-hdpi/ic_notification.png
convert notification-icon-alpha.png -resize 24x24   drawable-mdpi/ic_notification.png
```

## Notes

- Runs entirely client-side — no image data is uploaded anywhere.
- Works with any modern browser (Chrome, Safari, Firefox, Edge).
- Best source images: a clean silhouette/logo shape with a solid black (or solid white) background gives the sharpest alpha edges. Photos or gradient-heavy images will produce a smoother, more translucent result.
