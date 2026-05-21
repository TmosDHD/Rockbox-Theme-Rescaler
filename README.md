# Rockbox Theme Rescaler

A browser-based tool that automatically converts Rockbox themes between 240p and 360p for the **Innioasis Y1** DAP. No install required — open the HTML file in any browser and it runs entirely on your device.

Built to solve a real problem: the 360p Rockbox build for the Y1 was essentially abandoned because maintaining hand-ported themes for both resolutions was too much work. This tool makes that a non-issue.

---

## What it does

Drop in a theme zip, pick your conversion direction, and it handles everything:

- **BMP image rescaling** — pure JavaScript decoder, supports 1-bit, 4-bit, and 24-bit BMP files with no canvas required
- **WPS / SBS / FMS layout rescaling** — all coordinates and dimensions in your theme layout files are scaled correctly
- **FNT bitmap font scaling** — properly reads and rewrites the RB12 rotated column bitmap format, scales glyphs with nearest-neighbour, renames files to match the new size
- **CFG font reference updating** — rewrites font paths in the config file to point to the renamed fonts, and adds/updates the `ui font` line so menus and the file browser use the right size font

Supports both directions: **240p → 360p** and **360p → 240p**.

---

## How to use

1. Download `rockbox_rescaler.html`
2. Open it in any modern browser (Chrome, Firefox, Edge — no server needed)
3. Drop in your theme `.zip` file
4. Select your source and target resolution
5. Click **Rescale** and download the converted zip
6. Install the theme on your Y1 as normal

---

## Why this exists

The Innioasis Y1 has a 480×360 screen. Nearly all Rockbox themes were built for 320×240 (240p) devices like the iPod Video. On the 360p Rockbox build, those themes either don't load at all or render with broken layouts and wrong-sized fonts.

The existing workaround was to manually redo every BMP in GIMP, hand-edit coordinate values in layout files, convert fonts separately with command-line tools, and update config files by hand — a multi-hour process per theme, requiring technical knowledge most users don't have.

This tool does all of that automatically in seconds, in your browser.

---

## Background / technical notes

The trickiest part was the FNT font format. Rockbox uses the RB12 rotated bitmap format where glyph data is stored in row-group-major order (groups of 8 rows × all columns), with byte-unit offsets — not the bit-unit column-major layout you might expect from the name. Getting the extraction and repacking correct took a fair bit of digging through `convbdf.c` in the Rockbox source.

The `ui font` line in the CFG also isn't obvious — it controls the menu and file browser font separately from the WPS font, and was missing from most guides on theme conversion.

---

## Compatibility

Tested on themes from [themes.rockbox.org](https://themes.rockbox.org) targeting the iPod Video (320×240). Works on the majority of themes. Some themes that use non-standard layouts or unusual BMP depths may need manual tweaking.

---

## Credits

Made by [Jolostic](https://github.com/Jolostic) — shared with the Y1 community because the 360p build deserves better theme support.

Rockbox is an open source project — all credit for the firmware itself goes to the Rockbox team and the Y1 port maintainers.
