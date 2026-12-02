# msvg

CBOR-encoded subset of SVG. Paths and paints only. No filters, no text, no CSS.

Desktop converts SVG to msvg. A device loads the binary, flattens it to a point list, and hands that list to its own rasterizer. Drawing is not this library's job.

## Layout

- `msvg.h` / `msvg.c` — load CBOR, free, flatten to points
- `msvg_decode.c` — file helper that loads and rasterizes if a framebuffer is available
- `svg_to_msvg.py` — convert a simple SVG (rects) to msvg
- `CMakeLists.txt` — ESP-IDF component

## Schema

CBOR map:

- `w`, `h`: float canvas size
- `ops`: array of maps
  - `c`: command (1 move, 2 line, 3 cubic, 4 close, 5 rect)
  - `x`, `y`: point
  - `f`: fill as RGB565

## Why not nanosvg

nanosvg parses SVG XML and rasterizes. msvg is the binary after the parse. It exists so a constrained device can skip the XML and still get a point list for its own n-gon path.
