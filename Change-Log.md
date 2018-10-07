# Change Log #

## 2018/10/07 1.0.0-alpha3 ##
New features:
* Added split-address table formatter.
* Save & restore main window location and maximization state.
* Added Apple /// symbols (courtesy David Schmidt).
* Added placeholder Atari Lynx definition (+ 65CS02 declaration).
* Added first-word-is-load-addr parameter to system defs, primarily for C64 binaries.

Bug fixes:
* Don't crash when single-byte instructions have a single-byte data format left over from a previous life.
* Fixed some Mono compatibility issues.

Other changes:
* Renamed undocumented 6502 opcodes to match Unintended Opcodes doc.
* Added some hotkeys, removed others.
* Changed cc65 generator to output v2.17-compatible source when assembler binary not found.
* Flipped the Name and Value columns in the Symbols window.
* Edited / expanded documentation.

## 2018/09/28 1.0.0-alpha2 ##
Bug fixes:
* Fixed crash on startup.

## 2018/09/28 1.0.0-alpha1 ##
Initial release.
