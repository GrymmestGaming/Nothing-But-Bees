# Third-party notices

Nothing But Bees is free. Its own code, art and sounds belong to
Grymmest Gaming, except for the third-party parts listed here and in
`CREDITS.md`.

This file lists the tools and runtime parts used to build and ship the
app, and shows which licence text covers each file shipped in
`_internal/`. Full licence texts are in the `licenses/` folder.

## Files shipped in `_internal`

| Shipped files (under `_internal/`) | Part | Licence text |
| --- | --- | --- |
| `python315.dll`, `base_library.zip`, `_asyncio.pyd`, `_hashlib.pyd`, `_multiprocessing.pyd`, `_overlapped.pyd`, `_queue.pyd`, `_socket.pyd`, `_ssl.pyd`, `_tkinter.pyd`, `_uuid.pyd`, `_wmi.pyd`, `select.pyd`, `winsound.pyd` | Python 3.15.2 runtime | `licenses/Python-LICENSE.txt` |
| `unicodedata.pyd` | Python Unicode data | `licenses/Python-LICENSE.txt`, `licenses/Unicode-LICENSE.txt` |
| `pyexpat.pyd`, `_elementtree.pyd` | Expat XML parser | `licenses/Expat-LICENSE.txt` |
| `_decimal.pyd` | libmpdec decimal arithmetic | `licenses/libmpdec-LICENSE.txt` |
| `_bz2.pyd` | bzip2 / libbzip2 | `licenses/bzip2-LICENSE.txt` |
| `_lzma.pyd` | liblzma (XZ Utils) | `licenses/liblzma-LICENSE.txt` |
| `_zstd.pyd` | zstd | `licenses/zstd-LICENSE.txt` |
| `_ctypes.pyd`, `libffi-8.dll` | libffi | `licenses/libffi-LICENSE.txt` |
| `libtommath.dll` | libtommath | `licenses/libtommath-LICENSE.txt` |
| `tcl90.dll`, `tcl9tk90.dll`, `_tkinter.pyd` | Tcl/Tk 9.0.4 | `licenses/Tcl-Tk-LICENSE.txt` |
| `libcrypto-3.dll`, `libssl-3.dll`, `_ssl.pyd`, `_hashlib.pyd` | OpenSSL 3.5.9 | `licenses/OpenSSL-LICENSE.txt` |
| `zlib1.dll` | zlib | `licenses/zlib-LICENSE.txt` |
| `VCRUNTIME140.dll`, `VCRUNTIME140_1.dll`, `numpy.libs/msvcp140-a4c2229bdc2a2a630acdc095b4d86008.dll` | Microsoft Visual C++ runtime | `licenses/Microsoft-VCRuntime-LICENSE.txt` |
| `PIL/` (six `.pyd` files) | Pillow 13.0.0 and its bundled libraries | `licenses/Pillow-LICENSE.txt` |
| `numpy/`, `numpy.libs/libscipy_openblas64_-4e39871015dc1470c682dc512497ee22.dll`, `numpy-2.5.5.dist-info/` | NumPy 2.5.5 and OpenBLAS | `licenses/NumPy-LICENSE.txt` |
| `yaml/` (`_yaml.cp315-win_amd64.pyd`) | PyYAML 6.0.4 | `licenses/PyYAML-LICENSE.txt` |
| `assets/` | App art and sounds; the bee buzz is CC BY 3.0 | `CREDITS.md`, `licenses/CC-BY-3.0.txt` |

The app file `Nothing But Bees.exe` (next to `_internal/`) contains the
PyInstaller bootloader. Its licence is in
`licenses/PyInstaller-COPYING.txt`.

All 37 top-level entries in `_internal/` are covered by the table above.

## Tools used to build

| Part | Version | Licence | Licence file |
| --- | --- | --- | --- |
| Python | 3.15.2 | Python Software Foundation License 2.0 | `licenses/Python-LICENSE.txt` |
| Tcl/Tk | 9.0.4 | Tcl/Tk License | `licenses/Tcl-Tk-LICENSE.txt` |
| Pillow | 13.0.0 | MIT-CMU | `licenses/Pillow-LICENSE.txt` |
| NumPy | 2.5.5 | BSD-3-Clause | `licenses/NumPy-LICENSE.txt` |
| PyInstaller | 6.22.3 | GPL-2.0-or-later with bootloader exception | `licenses/PyInstaller-COPYING.txt` |
| PyYAML | 6.0.4 | MIT | `licenses/PyYAML-LICENSE.txt` |

Notes:
- PyInstaller is used only to build the exe. Its bootloader exception
  lets the built app be shared without the GPL covering the app's own
  code.
- Pillow's licence file also includes the full licence texts for the
  codecs and libraries bundled in Pillow: Brotli, FreeType, HarfBuzz,
  Little CMS (lcms2), libavif, libjpeg-turbo, libpng, libwebp, OpenJPEG,
  TIFF, xz and zlib-ng.
- NumPy's licence file also includes the full licence texts for OpenBLAS,
  BSD-3-Clause-Open-MPI code and the GCC runtime exception.
- Python's licence file covers the Python runtime and also carries the
  notices for several parts bundled with Python.

## Other bundled runtime parts

| Part | Licence | Licence file |
| --- | --- | --- |
| Expat | MIT | `licenses/Expat-LICENSE.txt` |
| zstd | BSD-3-Clause | `licenses/zstd-LICENSE.txt` |
| libmpdec | BSD-2-Clause-style (Stefan Krah) | `licenses/libmpdec-LICENSE.txt` |
| bzip2 / libbzip2 | bzip2 licence (BSD-style) | `licenses/bzip2-LICENSE.txt` |
| libffi | MIT | `licenses/libffi-LICENSE.txt` |
| libtommath | Public domain / Unlicense | `licenses/libtommath-LICENSE.txt` |
| liblzma (XZ Utils) | BSD Zero Clause License (0BSD) | `licenses/liblzma-LICENSE.txt` |
| OpenSSL | Apache License 2.0 | `licenses/OpenSSL-LICENSE.txt` |
| zlib | zlib License | `licenses/zlib-LICENSE.txt` |
| Unicode data | Unicode License V3 | `licenses/Unicode-LICENSE.txt` |
| Microsoft Visual C++ runtime | Microsoft Distributable Code terms | `licenses/Microsoft-VCRuntime-LICENSE.txt` |

## Sound

- "Bee buzzing sound (animal noises)" by Free Sounds Library, from
  Wikimedia Commons.
  Licence: Creative Commons Attribution 3.0 Unported (CC BY 3.0).
  Full licence text: `licenses/CC-BY-3.0.txt`.
  Source:
  https://commons.wikimedia.org/wiki/File:Bee_buzzing_sound_(animal_noises).opus
  Changes: cut to short pieces, filtered, panned and made quieter.

## Fonts

The panel uses Segoe UI, a Windows system font. No font files are
bundled with the app.

## No endorsement

The names of the tools and their authors are used only to say what
Nothing But Bees was built with. They do not endorse this app.
