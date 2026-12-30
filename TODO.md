# sdlzx to-do

## Roadmap (2026-12-30)

- [x] Add 48K model option (48K ROM and contention). (Done 2026-12-30: `ZX_MODEL_48K` in `esp32zx` with locked 48K paging; `48K` model choice in `sdlzx` loading `48.rom` or falling back to `128.rom`'s 48K bank.)
- [x] Add mid-scanline screen updates for multicolour demos. (Done 2026-12-30: 8-T-state / 2-column mid-scanline paper rendering in `esp32zx/ula.c` on desktop builds, keeping line-level fast path on ESP32 boards.)
- [x] Add Interface 1 / Microdrive support. (Done 2026-12-30: 8 KB `if1.rom` shadow ROM paging on `$0008`/`$1708`/`$0700`, ports `$E7`/`$EF`/`$F7`, and readable/writable 137,923-byte `.MDR` Microdrive cartridge loop in `esp32zx/zx.c`; `MDV1:` drive and `if1.rom` loader in `sdlzx`.)
- [x] Add `.CSW` tape support (including TZX CSW blocks). (Done 2026-12-30: TZX `$18` CSW RLE/Z-RLE already implemented in `esp32zx/tape.c`; added standalone `.CSW` v1/v2 wrapper in `esp32zx/tape.c` and `.csw` extension in `sdlzx`.)
