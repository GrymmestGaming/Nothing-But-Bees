# Credits

Nothing But Bees is free to download and use. See `LICENSE.txt`.

Made for Windows. Copyright (c) 2026 Grymmest Gaming. All rights
reserved.

The app, its own code and its own art belong to Grymmest Gaming, except
for the third-party parts listed below.

## Sounds

### Bee buzz (third-party, CC BY 3.0)
- **Title:** Bee buzzing sound (animal noises)
- **Maker:** Free Sounds Library
- **Source:** Wikimedia Commons
- **Page:**
  https://commons.wikimedia.org/wiki/File:Bee_buzzing_sound_(animal_noises).opus
- **Licence:** Creative Commons Attribution 3.0 Unported (CC BY 3.0)
- **Licence link:** https://creativecommons.org/licenses/by/3.0/
- **Full licence text:** `licenses/CC-BY-3.0.txt`
- **Changes:** cut to short pieces, filtered, panned and made quieter.
- **Used in:** `assets/buzz_attack.wav`, `assets/buzz_far.wav`,
  `assets/buzz_low_far.wav`, `assets/buzz_low_near.wav`,
  `assets/buzz_near.wav`, `assets/buzz_swarm.wav` and the files in
  `assets/pan/`.

This credit must stay with every copy you share. That is a condition of
CC BY 3.0.

### MYEH sound (own work)
- `assets/myeh.wav` is the maker's MYEH sound, cut down to the word and
  its short tail (0.38 s).
- It plays when the Grymmest Gaming logo in the panel is clicked, once
  per local day (it resets at local midnight).

## Pictures

- Bee sprites (`assets/bee_*.png`, `assets/photo_*.png`) were cut from
  photos made for this app and from two photos taken by the maker.
- `assets/logo.png`, `assets/logo.jpg` - the Nothing But Bees logo.
- `assets/grymmest-gaming.jpg` - the Grymmest Gaming logo, shown at the
  top left of the panel.
- Panel icons (`assets/ui/*.png`) belong to the maker.

## Tools and runtime

Built with these tools and libraries:

- Python 3.15.2 - Python Software Foundation License 2.0
- Tcl/Tk 9.0.4 - Tcl/Tk License
- Pillow 13.0.0 - MIT-CMU License
- NumPy 2.5.5 - BSD-3-Clause License
- PyInstaller 6.22.3 - GPL-2.0-or-later with bootloader exception
- PyYAML 6.0.4 - MIT License
- Expat - MIT License
- zstd - BSD-3-Clause License
- libmpdec - BSD-2-Clause-style License (Stefan Krah)
- bzip2 / libbzip2 - bzip2 License
- libffi - MIT License
- libtommath - Public domain / Unlicense
- liblzma (XZ Utils) - BSD Zero Clause License (0BSD)
- OpenSSL 3.5.9 - Apache License 2.0
- zlib - zlib License
- Unicode data - Unicode License V3
- Microsoft Visual C++ runtime - Microsoft Distributable Code terms

Full licence texts are in the `licenses/` folder. See
`THIRD_PARTY_NOTICES.md` for the full file-by-file list.

The panel uses Segoe UI, a Windows system font. No font files are
bundled.
