# Playground hardware

The schematic of Playground, Colahall's pocket guitar pedal: a stereo digital
effects pedal with four push encoders, a 1.69" color screen, a footswitch, a
headphone output and a rechargeable cell.

- [`schematic/`](schematic/): the KiCad 10 project, ten sheets, with the symbols
  and footprints that aren't in KiCad's own libraries (`playground.kicad_sym`,
  `playground.pretty/`)
- [`doc/`](doc/): system diagrams, and
  [`RP2350-Pin-Map.md`](doc/RP2350-Pin-Map.md), the RP2350B's pins read from the
  schematic

Open `schematic/playground-hw.kicad_pro` in KiCad 10. The board layout isn't
published yet.

## System

![Playground system block diagram](doc/block_diagram.svg)

Red is power, blue is analog audio, and grey is digital and control. Each rail
is named on its cluster rather than drawn to every part: a TPS61022 boosts the
cell to 4.6 V, a TLV75533P makes 3.3 V from it for the digital core, UI and
extensions, and a TPS7A2036, behind a ferrite, makes a clean 3.6 V for the audio
side. Not drawn: the battery-voltage and USB VBUS dividers, which go to RP2350
ADC and GPIO pins, and the pad select, which goes from a GPIO to the TMUX1121.

The source is [`doc/block_diagram.dot`](doc/block_diagram.dot). To regenerate
the SVG, from `doc/`:

```sh
dot -Tsvg block_diagram.dot -o block_diagram.svg
```

## At a glance

- **MCU:** Raspberry Pi RP2350B, 12 MHz crystal, 16 MB flash (W25Q128JV) and
  8 MB PSRAM (APS6404L), both on QSPI
- **Codec:** Everest ES8388, I²S master at 48 kHz from the 12 MHz MCLK; it also
  drives the line out and headphones
- **Audio:** 1/4" TRS in, through a stereo buffer, with a switched −6 dB pad;
  1/4" TRS out; 3.5 mm headphones
- **Digital I/O:** MIDI in and out (Type A), S/PDIF in and out (coax), a 3.3 V
  I²S port, on JST GH headers
- **Power:** USB-C or a 9 V centre-negative pedal supply; a 1S Li-po cell,
  about 1000 mAh with built-in protection, on a BQ25611D charger and power path
- **Controls:** 4 push encoders and a momentary footswitch
- **Display:** 1.69" IPS, 240 × 280, ST7789V2 over SPI
- **Indicators:** 8 RGB status LEDs on an LP5036 driver
- **Debug:** SWD and UART on JST SH headers

## Status

Rev A+. The first boards were assembled in December 2026, and bring-up is under
way.

## Licence

The design is licensed under the CERN Open Hardware Licence v2, strongly
reciprocal (CERN-OHL-S v2): see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE). The
Colahall name and logo are trademarks of Colahall, LLC and aren't covered by the
licence.
