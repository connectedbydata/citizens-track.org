# Preparing Supporter Logos (`img/logo/`)

This guide explains how supporter logos are displayed across the Citizens' Track on AI website and how to prepare new logo files so they render cleanly on both dark and light backgrounds.

## How Logos Are Displayed

Every entry in `_data/partners.yml` is rendered in multiple places:

1. **Front-page Supporter Carousel** (`_includes/partners.html`, `#partners`)
   - Dark Fjord blue background (`#00447c`)
   - CSS applies `.partner-logo { filter: brightness(0) invert(1); max-height: 50px; }`
   - Every opaque pixel is forced to solid white — any solid background rectangle or filled interior shape becomes a solid white block.
2. **Supporters Page** (`supporters.md`, `/supporters/`)
   - White card background (`#ffffff`), `max-height: 65px`
   - Full-color/dark logos display as-is.
   - If `invert_on_light: true` is set in `_data/partners.yml`, CSS applies `.invert-dark` (`filter: brightness(0) opacity(0.82)`), turning all opaque pixels dark charcoal.
3. **Composite Supporter Images** (`helper_scripts/generate_supporters_composite.py`)
   - Generates transparent `1300×600` PNGs combining all unique supporter logos.
   - Automatically keeps full-color logos in color and recolors white-only logos (and white lettering in mixed logos where configured) to `#242c36`.

## Requirements for Logo Files

- **Format:** Transparent **PNG** (RGBA) or **SVG**. Avoid **JPEG**, because JPEG cannot store transparency.
- **Transparent background:** The outer canvas must be fully transparent (`alpha = 0`), with no white, black, or colored rectangular backing.
- **Transparent interior cutouts:** Any white details inside dark or colored shapes (for example, the white Swiss cross inside the FDFA red shield, or white text inside a dark circle) **must be punched out to transparent**. Otherwise, `filter: brightness(0) invert(1)` on the front-page carousel turns the entire shape into a flat white silhouette.
- **Trimmed margins:** Crop away excess empty transparent padding so logos scale consistently against one another.
- **Resolution:** Aim for roughly **300–1200 px wide** (for SVGs, ensure a clean `viewBox`).
- **Filename:** Use lowercase **kebab-case** (e.g. `img/logo/organisation-name.png`).

## Step-by-Step Preparation

All commands below assume you are in the repository root and have `helper_scripts/venv/bin/python` (with Pillow) and ImageMagick (`magick`) available.

### 1. Dark or full-color logo on a solid white background (JPEG/PNG)

Use white-to-alpha color unmixing rather than a simple color-key threshold. This removes the white background, cuts out interior white marks (like crosses or lettering inside colored shapes), and preserves smooth anti-aliased edges without white halos.

```bash
helper_scripts/venv/bin/python -c "
from PIL import Image

src = 'img/logo/input.jpg'
dst = 'img/logo/output.png'

im = Image.open(src).convert('RGB')
data = list(im.get_flattened_data() if hasattr(im, 'get_flattened_data') else im.getdata())
out = []
for r, g, b in data:
    m = min(r, g, b)
    if m >= 245:
        out.append((0, 0, 0, 0))
    else:
        a = min(1.0, (245 - m) / 225.0)
        ro = max(0, min(255, round(255 - (255 - r) / a)))
        go = max(0, min(255, round(255 - (255 - g) / a)))
        bo = max(0, min(255, round(255 - (255 - b) / a)))
        out.append((ro, go, bo, round(a * 255)))

rgba = Image.new('RGBA', im.size)
rgba.putdata(out)
mask = rgba.getchannel('A').point(lambda x: 255 if x > 10 else 0)
bbox = mask.getbbox()
if bbox:
    rgba = rgba.crop(bbox)
rgba.save(dst, format='PNG', optimize=True)
print('Saved', dst, rgba.size, rgba.mode)
"
```

### 2. Light or white logo on a solid dark background

For white lettering/marks sitting on a dark or black background, derive alpha from brightness so the background becomes transparent and the artwork stays crisp white-on-transparent:

```bash
helper_scripts/venv/bin/python -c "
from PIL import Image

src = 'img/logo/input.png'
dst = 'img/logo/output.png'

im = Image.open(src).convert('RGBA')
data = list(im.get_flattened_data() if hasattr(im, 'get_flattened_data') else im.getdata())
out = []
for r, g, b, a in data:
    if a == 0:
        out.append((0, 0, 0, 0))
        continue
    lum = 0.299 * r + 0.587 * g + 0.114 * b
    if lum <= 20:
        out.append((0, 0, 0, 0))
    elif lum >= 180:
        out.append((255, 255, 255, 255))
    else:
        out.append((255, 255, 255, round((lum - 20) / (180 - 20) * 255)))

rgba = Image.new('RGBA', im.size)
rgba.putdata(out)
bbox = rgba.getchannel('A').getbbox()
if bbox:
    rgba = rgba.crop(bbox)
rgba.save(dst, format='PNG', optimize=True)
print('Saved', dst, rgba.size, rgba.mode)
"
```

Remember to set `invert_on_light: true` in `_data/partners.yml` for white-only logos so they remain visible on `/supporters/`.

### 3. Existing transparent PNG (trim excess padding)

If the logo already has a clean transparent background and interior cutouts, trim empty margins and re-save:

```bash
magick img/logo/input.png -trim +repage img/logo/output.png
```

## Adding the Logo to `_data/partners.yml`

Add an entry in `_data/partners.yml`:

```yaml
- name: "Organisation Name"
  url: "https://example.org/"
  logo: "img/logo/organisation-name.png"
```

- **Omit `invert_on_light: true`** for full-color or dark logos (otherwise `.invert-dark` turns colors like red or blue black on `/supporters/`).
- **Add `invert_on_light: true`** only for **white/light-only** logos that would be invisible on the white cards on `/supporters/`.

## Verification Checklist

After saving the file and updating `_data/partners.yml`:

1. Build the site:
   ```bash
   bundle exec jekyll build
   ```
2. Check the **front-page carousel** (`/#partners`, dark `#00447c` background):
   - No solid white rectangle or box around the logo.
   - Interior cutouts (crosses, counters, icons, text inside badges) remain visible.
3. Check the **Supporters page** (`/supporters/`, white cards):
   - Full-color/dark logos display in their intended colors with no grey/white fringing.
   - White-only logos have `invert_on_light: true` and render cleanly in dark charcoal.
4. Remove any obsolete original file (e.g. an old `.jpg` replaced by `.png`) so the folder stays tidy.
5. If regenerating composite images, re-run:
   ```bash
   helper_scripts/venv/bin/python helper_scripts/generate_supporters_composite.py
   helper_scripts/venv/bin/python helper_scripts/generate_supporters_composite.py --variant spaced
   ```
