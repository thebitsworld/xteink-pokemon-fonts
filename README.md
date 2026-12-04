# Xteink Pokémon Game fonts

Pre-built `.cpfont` reading fonts for [Xteink Pokémon Game](https://github.com/thebitsworld/xteink-pokemon-game),
the e-reader firmware for the Xteink X3, X4, X4 Pro, X4 Classic and the Metalio E-Ink4 Plus.

This repository holds **release files only**. The font list, the converter and the workflow that builds the
releases live in the firmware repository (`lib/EpdFont/scripts/sd-fonts.yaml`,
`.github/workflows/release-fonts.yml`).

## What a release holds

| File | For |
|---|---|
| `<Family>_<size>.cpfont` | One point size of a family (regular, bold, italic, bold italic) |
| `fonts.json`, `<Family>.zip` | Xteink X3, X4, X4 Pro, X4 Classic: 8, 9, 10, 12, 14, 16, 18, 20 pt |
| `fonts-plus.json`, `<Family>-plus.zip` | Metalio E-Ink4 Plus (297 PPI): 16, 18, 20, 22, 24, 26, 28, 32 pt |
| `SHA256SUMS` | Checksums of the catalogs and ZIPs |

The release tag `sd-fonts-m<manifest>-b<format>` matches the catalog and `.cpfont` format versions the
firmware reads.

## Installing

- **On the reader:** Settings → Reader → Font Options → Download Fonts (Wi-Fi).
- **From the SD card:** pick a family on the [Fonts page](https://inkdex.thebitsworld.com/fonts.html), unzip it and
  copy its folder into `/fonts/` on the card.
- **From a browser:** File Transfer on the reader → Fonts tab → upload the `.cpfont` files.

## Licenses

The fonts are open-source families converted to `.cpfont`; each keeps its own license (mostly the SIL Open Font
License 1.1; see each family's upstream project for its terms). Only fonts whose license allows
redistribution are published here.
