Open hardware and software for the Timex/Sinclair 1000, 1500 and 2068, built by the community.

**No hardware? Start here:** [run TS2068 programs in your browser](https://www.timexsinclair.com/tsrun/), or [write Sinclair BASIC in your browser](https://timex-sinclair-projects.github.io/zmakebas-plus/) and export it to tape files.

## TS-Pico

An expansion card for the TS2068 that loads and saves files on a micro SD card, and serves ROM and cartridge images from on board memory. Version 3, now in prototype, adds WiFi, sound, a joystick port and an optional OLED display. More at [ts-pico.com](https://ts-pico.com/).

| Repository | What's there |
|---|---|
| [tspico-firmware-build](https://github.com/timex-sinclair-projects/tspico-firmware-build) | Current firmware: [downloads](https://github.com/timex-sinclair-projects/tspico-firmware-build/releases), [user manual](https://github.com/timex-sinclair-projects/tspico-firmware-build/blob/main/docs/manual/user-manual.md) and [programmer's manual](https://github.com/timex-sinclair-projects/tspico-firmware-build/blob/main/docs/manual/programmers-manual.md) |
| [tspico-hardware](https://github.com/timex-sinclair-projects/tspico-hardware) | Board designs, v2.2 to v3, and cases |
| [TS-Pico](https://github.com/timex-sinclair-projects/TS-Pico) | The original project repository and [wiki](https://github.com/timex-sinclair-projects/TS-Pico/wiki) |
| [PicoTerm](https://github.com/timex-sinclair-projects/PicoTerm) | Terminal program for the v3 card's WiFi modem |

## Hardware

### Video

- [PicoVideo](https://github.com/timex-sinclair-projects/PicoVideo): VGA video for the TS2068 from a Raspberry Pi Pico, with a clearer picture and new modes, including 80 columns. [Documentation](https://timex-sinclair-projects.github.io/PicoVideo/)
- [PicoVideoHDMI](https://github.com/timex-sinclair-projects/PicoVideoHDMI): TS2068 video and sound over HDMI. *Early work.*
- [ts2068-video-digitizer](https://github.com/timex-sinclair-projects/ts2068-video-digitizer): a modern frame grabber compatible with the 1987 digitizer's software. *In design.*

### Memory and cartridges

- [2068PicoCart](https://github.com/timex-sinclair-projects/2068PicoCart): a dock cartridge you load over USB, like a thumb drive.
- [TS-2068-Megabank](https://github.com/timex-sinclair-projects/TS-2068-Megabank): 4 MB of expansion-bank RAM, with a RAM disk, for use with the TS-Pico v3.

### Expansion

- TS2068 bus extenders: [four slots](https://github.com/timex-sinclair-projects/TS2068_Extender), [three slots](https://github.com/timex-sinclair-projects/TS2068_3Slot_Extender) or [two slots](https://github.com/timex-sinclair-projects/TS2068_2Slot_Extender) (*two-slot design untested*).
- [TS-2060](https://github.com/timex-sinclair-projects/TS-2060): a re-creation of the Timex/Sinclair 2060 Bus Expansion Unit.
- [openspand-smd](https://github.com/timex-sinclair-projects/openspand-smd): a surface-mount version of the OpenSpand all-in-one expansion for the ZX81 and TS1000. *Prototype.*
- [Pico-2-Universal-Board](https://github.com/timex-sinclair-projects/Pico-2-Universal-Board): connects an RP2350B board to a 5-volt Z80 bus.

### Speech, communications and input

- [Pico-Speech-Synth-2068](https://github.com/timex-sinclair-projects/Pico-Speech-Synth-2068): a Pico in place of the SP0256-AL2 speech chip, for the TS1000 and TS2068.
- [TS-2050-Wifi](https://github.com/timex-sinclair-projects/TS-2050-Wifi): a Pico W that stands in for the TS2050 modem.
- [ts2068-mouse](https://github.com/timex-sinclair-projects/ts2068-mouse): a mouse interface for the TS2068. *In design.*

### Keycaps and 3D prints

- [TS2068-keycaps](https://github.com/timex-sinclair-projects/TS2068-keycaps): keycaps for a full-size replacement keyboard.
- [3d-prints](https://github.com/timex-sinclair-projects/3d-prints): a TS1000 keyboard, a TS2068 cartridge door and more, with links to the cases for our boards.

## Emulators

- [ts2068-p4](https://github.com/timex-sinclair-projects/ts2068-p4): a standalone TS2068 with a TS-Pico, on a 7-inch ESP32-P4 display panel. [Project site](https://timex-sinclair-projects.github.io/ts2068-p4/)
- [ts2068-esp32](https://github.com/timex-sinclair-projects/ts2068-esp32): a standalone TS2068 on the Olimex ESP32-SBC-FabGL. *Early work.*
- Desktop emulators with a TS-Pico built in: [Fuse](https://github.com/timex-sinclair-projects/fuse-tspico), [Fuse for macOS](https://github.com/timex-sinclair-projects/fuse-for-macos-tspico) and [ZEsarUX](https://github.com/timex-sinclair-projects/zesarux-tspico).

## Programming and file tools

- [zmakebas-plus](https://github.com/timex-sinclair-projects/zmakebas-plus): a BASIC editor with syntax checking that exports TAP, P and WAV files. [Try it](https://timex-sinclair-projects.github.io/zmakebas-plus/)
- [zmakebas-py](https://github.com/timex-sinclair-projects/zmakebas-py): the zmakebas command-line tool, ported to Python.
- [ts2068forth](https://github.com/timex-sinclair-projects/ts2068forth): fig-FORTH for the TS2068, on tape or cartridge.
- [2068-TAP-To-Cart](https://github.com/timex-sinclair-projects/2068-TAP-To-Cart): turns a TAP file into a cartridge image. [Try it](https://timex-sinclair-projects.github.io/2068-TAP-To-Cart/)
- [TS-2068-Disk-Imaging-Tools](https://github.com/timex-sinclair-projects/TS-2068-Disk-Imaging-Tools): extracts files from AERCO, Larken, Oliger, Zebra and other disk images.
- [TS-program-capture](https://github.com/timex-sinclair-projects/TS-program-capture): records video of programs running in Fuse.

## Reference

- [TS2068 List Archive](https://timex-sinclair-projects.github.io/ts2068-list-archive/): searchable archive of the TS2068 mailing list, with topic summaries.
- [TS2068-Ref-Library](https://github.com/timex-sinclair-projects/TS2068-Ref-Library): ROM images and disassemblies.
- [TS2068-typeface](https://github.com/timex-sinclair-projects/TS2068-typeface): the TS2068 character set as fonts.

## Projects by team members and friends

**[David Anderson](https://github.com/factus10)**
- [TS2068-Disk-Explorer](https://github.com/factus10/TS2068-Disk-Explorer): desktop app for browsing TS2068 and Spectrum disk images and tape files.
- [TS-2068-TAP-Explorer](https://github.com/factus10/TS-2068-TAP-Explorer): view, edit and assemble TAP files.
- [ZX81-Tape-Reader](https://github.com/factus10/ZX81-Tape-Reader): recovers ZX81 and TS1000 programs from cassette recordings.
- [TS-Tracker](https://github.com/factus10/TS-Tracker): PT3 music editor and player for the TS2068.
- [WordTsar](https://github.com/factus10/WordTsar): a WordStar-style word processor for the TS2068.
- [retro-pixel-converter](https://github.com/factus10/retro-pixel-converter): converts images to TS2068, ZX81, ZX Spectrum and other retro screen formats in your browser. [Try it](https://factus10.github.io/retro-pixel-converter/)

**[Charlie Day](https://github.com/nchiker)**
- [2068-Leap](https://github.com/nchiker/2068-Leap): a replacement TS2068 ROM with a full-screen editor and structured, compiled BASIC. [Try it](https://nchiker.github.io/TSRun/?rom=leap)
- [2068-Leap-C](https://github.com/nchiker/2068-Leap-C): a C compiler and editor in ROM. [Try it](https://nchiker.github.io/TSRun/?rom=leapc)
- [2068-Leap-Forth](https://github.com/nchiker/2068-Leap-Forth): a standalone Forth system in ROM. [Try it](https://nchiker.github.io/TSRun/?rom=leapforth)
- [2068-Leap-Desktop](https://github.com/nchiker/2068-Leap-Desktop): a graphical desktop with windows, menus and mouse support. [Try it](https://nchiker.github.io/2068-Leap-Desktop/web/?cart=desk5)
- [2068-Leap-IDE](https://github.com/nchiker/2068-Leap-IDE): write, run and debug Leap BASIC in your browser. [Try it](https://nchiker.github.io/2068-Leap-IDE/)
- [TS2068 Hardware Lab](https://github.com/nchiker/2068-Hardware-IDE): try out "what if" TS2068 hardware in your browser. [Try it](https://nchiker.github.io/2068-Hardware-IDE/)

**[Jon Becker](https://github.com/jon0x0)**
- [ts2068](https://github.com/jon0x0/ts2068): games, demos, cartridge conversions, CP/M 2.2, diagnostics and PicoCart accelerator projects. [Project hub](https://jon0x0.github.io/ts2068/)
- [TSWriter](https://github.com/jon0x0/TSWriter): a word processor with proportional fonts, color and pictures.
- [berzerk_ts2068](https://github.com/jon0x0/berzerk_ts2068): Berzerk for the TS2068. [Play it](https://jon0x0.github.io/berzerk_ts2068/)
- [speech2ay](https://github.com/jon0x0/speech2ay): turns speech and sound effects into AY sound chip data. [Try it](https://jon0x0.github.io/speech2ay/)
- [TSVideoCodec](https://github.com/jon0x0/TSVideoCodec): an experimental video encoder and player for the TS2068.
- [AISkill_TS2068](https://github.com/jon0x0/AISkill_TS2068): AI skills, tools and technical references for TS2068 development.

**[ohnosec](https://github.com/ohnosec)**
- [Pico ZX Printer](https://github.com/ohnosec/ZXPrinter): emulates a ZX Printer or TS2040 and saves the printout as an image or text.
- [ZXPrinterLibrary](https://github.com/ohnosec/ZXPrinterLibrary): Arduino library that drives a ZX, TS2040 or Alphacom 32 printer.
- [zmakebas](https://github.com/ohnosec/zmakebas): zmakebas with TS2068 keywords.

**[Ryan Gray](https://github.com/ryangray)**
- [ts-pico-commander](https://github.com/ryangray/ts-pico-commander): file navigator, manager and loader for the TS-Pico.
- [thief](https://github.com/ryangray/thief): a game for the TS2068.
- [quickfont](https://github.com/ryangray/quickfont): font editor for the TS2068 and ZX Spectrum.
- [ts-calprint](https://github.com/ryangray/ts-calprint): calendar printer for the TS2068 and ZX Spectrum.
- [zx81-utils](https://github.com/ryangray/zx81-utils): utilities for ZX81 .P files.
- [zmakebas](https://github.com/ryangray/zmakebas): zmakebas with TS2068 keywords.

**[Josef Jelinek](https://github.com/josef-jelinek)**
- [TSRun](https://github.com/josef-jelinek/TSRun): the TS2068 emulator that runs in your browser. [Try it](https://josef-jelinek.github.io/TSRun/)
- [QLRun](https://github.com/josef-jelinek/QLRun): a Sinclair QL emulator that runs in your browser. [Try it](https://josef-jelinek.github.io/QLRun/)
- [WU-3D](https://github.com/josef-jelinek/WU-3D): a browser re-creation of VU-3D, the 3D modeling program for the TS2068 and ZX Spectrum. [Try it](https://josef-jelinek.github.io/WU-3D/)

**[LoadZX](https://github.com/LoadZX)**, the Load ZX Spectrum Museum
- [timex_scld](https://github.com/LoadZX/timex_scld): an implementation of the Timex SCLD chip.

## Get involved

Report a bug or suggest an improvement in the project's own repository. For questions and conversation, join the [TS2068 group on groups.io](https://ts2068.groups.io/g/main).
