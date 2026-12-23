# RP2350B pin map

The pin map of Rev A+, read from the schematic (U1, the RP2350B in the QFN-80).
The schematic is the source of truth: if this page and the schematic disagree,
the schematic wins and this page is out of date. Firmware takes its pin numbers
from here.

To check it against the schematic, export the netlist from the repository's root
(it reads the files safely while KiCad has them open) and look at U1's nodes:

```sh
kicad-cli sch export netlist --format kicadsexpr \
    -o /tmp/playground-hw.net schematic/playground-hw.kicad_sch
```

## GPIO

"Pin" is the QFN-80's package pin. The peripheral is the function each signal
needs, from the RP2350 datasheet's GPIO function table (section 1.2.3); every
one below is available on its pin.

| GPIO | Pin | Net | Function | Peripheral | Connects to | Notes |
| ---: | ---: | --- | --- | --- | --- | --- |
| 0 | 77 | `PSRAM_CS` | PSRAM chip select | QMI CS1n | U3 (APS6404L) | 10 k pull-up (R3). CS1n exists only on 0, 8, 19 and 47 |
| 1 | 78 | `ENC1_A` | Encoder 1 A | PIO1 | SW1 | Bourns filter: 10 k pull-up, 10 k series, 10 nF |
| 2 | 79 | `ENC1_B` | Encoder 1 B | PIO1 | SW1 | A/B pairs consecutive for the quadrature program |
| 3 | 80 | `ENC2_A` | Encoder 2 A | PIO1 | SW2 | |
| 4 | 1 | `ENC2_B` | Encoder 2 B | PIO1 | SW2 | |
| 5 | 2 | `ENC3_A` | Encoder 3 A | PIO1 | SW3 | |
| 6 | 3 | `ENC3_B` | Encoder 3 B | PIO1 | SW3 | |
| 7 | 4 | `ENC4_A` | Encoder 4 A | PIO1 | SW4 | |
| 8 | 6 | `ENC4_B` | Encoder 4 B | PIO1 | SW4 | One state machine per encoder; PIO1 uses the 0–31 window |
| 9 | 7 | `ENC1_S` | Encoder 1 push | SIO in | SW1 | Switch to GND, **no external pull-up**: enable the internal one |
| 10 | 8 | `ENC2_S` | Encoder 2 push | SIO in | SW2 | As above |
| 11 | 9 | `ENC3_S` | Encoder 3 push | SIO in | SW3 | As above |
| 12 | 11 | `ENC4_S` | Encoder 4 push | SIO in | SW4 | As above |
| 13 | 12 | `FOOTSW` | Footswitch | SIO in | SW5 through D15 (BAT54C) | The footswitch also pulls the charger's QON through D15's other diode (power on). **No external pull-up**: enable the internal one |
| 14 | 13 | `SWREQ` | *spare* | | TP22 only | |
| 15 | 14 | `RP_MCLK` | Codec MCLK, 12 MHz | CLK_GPOUT1 | U8 (ES8388) MCLK, 33 Ω (R14); TP3 | The crystal passed through undivided |
| 16 | 16 | `RP_I2S0_BCLK` | Codec BCLK, in | PIO0 | U8 SCLK, 33 Ω (R15); TP4 | The codec is the I²S master |
| 17 | 17 | `RP_I2S0_LRCLK` | Codec LRCK, in | PIO0 | U8 LRCK, 33 Ω (R16); TP5 | BCLK and LRCK consecutive |
| 18 | 18 | `RP_I2S0_DSDIN` | Codec DAC data, out | PIO0 | U8 DSDIN, 33 Ω (R17); TP6 | |
| 19 | 19 | `RP_I2S0_ASDOUT` | Codec ADC data, in | PIO0 | U8 ASDOUT, 33 Ω (R18); TP7 | |
| 20 | 20 | `I2C_SDA` | I²C data | I2C0 SDA | U8, U9, U10; TP16 | Pull-up R10, 2.2 k. Addresses below |
| 21 | 21 | `I2C_SCL` | I²C clock | I2C0 SCL | U8, U9, U10; TP15 | Pull-up R11, 2.2 k |
| 22 | 22 | `CHARGE_INT` | Charger interrupt | SIO in | U10 (BQ25611D) INT | Open drain, 10 k pull-up (R62) |
| 23 | 23 | `MIDI_RX` | MIDI IN | UART1 RX (F11, UART_AUX) | U5 (TLP2361) output | GPIO 23 is UART1 RTS on F2; the RP2350's aux function makes it RX |
| 24 | 25 | `MIDI_TX` | MIDI OUT | UART1 TX | Q3 (MMBT3904) base, 1 k (R29) | NPN sink: invert the TX output in the pad |
| 25 | 26 | `LCD_RESET` | Display reset | SIO out | J11 pin 11 | |
| 26 | 27 | `LCD_SCK` | Display clock | SPI1 SCK | J11 pin 9 | |
| 27 | 28 | `LCD_MOSI` | Display data | SPI1 TX | J11 pin 10 | |
| 28 | 36 | `LCD_DC` | Display data/command | SIO out | J11 pin 7 | |
| 29 | 37 | `LCD_CS` | Display chip select | SPI1 CSn | J11 pin 8 | |
| 30 | 38 | `LCD_BACKLIGHT` | Backlight PWM | PWM7 A | Q4 (MMBT3904) base, 1 k (R37) | |
| 31 | 39 | `RP_I2S1_BCLK` | I²S port BCLK | PIO0 | J7 pin 2, 33 Ω (R19) | ESD: U6 (TPD4E05U06). Clock direction set in firmware |
| 32 | 40 | `RP_I2S1_LRCLK` | I²S port LRCLK | PIO0 | J7 pin 3, 33 Ω (R20) | |
| 33 | 42 | `RP_I2S1_DOUT` | I²S port data, out | PIO0 | J7 pin 4, 33 Ω (R21) | |
| 34 | 43 | `RP_I2S1_DIN` | I²S port data, in | PIO0 | J7 pin 5, 33 Ω (R22) | |
| 35 | 44 | `SPDIF_TX` | S/PDIF OUT | PIO2 | J8 through 240 Ω (R32), 110 Ω (R33), 100 nF (C24) | |
| 36 | 45 | `SPDIF_RX` | S/PDIF IN | PIO2 | U7 (74LVC2GU04) output | |
| 37 | 46 | `USB_VBUS_SENSE` | USB host present | USB VBUS DET (F10), or SIO in | USB-C VBUS through 100 k / 150 k (R23, R24); TP8 | Taken before the P-FET, so it sees the host even with 9 V in. 5.25 V reads 3.15 V |
| 38 | 47 | `GPIO38` | *spare* | | TP9 | |
| 39 | 48 | `GPIO39` | *spare* | | TP10 | |
| 40 | 49 | `VBAT_SENSE` | Battery voltage | ADC0 | VSYS through 100 k (R6) over 100 k (R7) ∥ 100 k (R8), with Q1 (DMG1012T, gate on +3V3) between them | 1/3 of VSYS: 4.28 V reads 1.43 V. Q1 disconnects the divider from the pin while +3V3 is off |
| 41 | 52 | `AUDIO_PAD` | Input pad select | SIO out | U15 (TMUX1121) SEL1 and SEL2 | 100 k pull-down (R80): the pad is out until firmware drives it high |
| 42 | 53 | `GPIO42` | *spare* | | TP11 | ADC2 |
| 43 | 54 | `GPIO43` | *spare* | | TP13 | ADC3 |
| 44 | 55 | `UART_TX` | Debug UART TX | UART0 TX | J2 pin 3 | J2: JST SH 3-pin, pin 1 RX, pin 2 GND, pin 3 TX |
| 45 | 56 | `UART_RX` | Debug UART RX | UART0 RX | J2 pin 1 | |
| 46 | 57 | `GPIO46` | *spare* | | TP12 | ADC6 |
| 47 | 58 | `GPIO47` | *spare* | | TP14 | ADC7; also QMI CS1n |

**41 used, 7 spare (14, 38, 39, 42, 43, 46, 47), every spare on a test point.**

## Dedicated pins

| Pin | Function | Net / connects to |
| ---: | --- | --- |
| 30, 31 | XIN, XOUT | Y1, 12 MHz (XOUT through 1 k, R1) |
| 33, 34 | SWCLK, SWDIO | J4 pins 1 and 3 (`DBG_SWCLK`, `DBG_SWDIO`) |
| 35 | RUN | SW7 (RUN button) through 1 k (R5) to GND |
| 66, 67 | USB D−, D+ | 27 Ω (R13, R12) to the USB-C through U4 (USBLC6-2SC6); TP2, TP1. D± also reach U10 for its input detection |
| 70–74 | QSPI SD0–SD3, SCLK | U2 (W25Q128JV flash) and U3 (APS6404L PSRAM), shared |
| 75 | QSPI SS | U2's CS, 10 k pull-up (R2); SW6 (BOOTSEL button) through 1 k (R4) to GND |
| 61, 63, 64, 65 | VREG AVDD, LX, VIN, FB | Core regulator: AVDD from +3V3 through 33 Ω (R9), with C6; LX to L1; VIN on +3V3; FB on +1V1 |
| 10, 32, 51 | DVDD | +1V1 |
| 5, 15, 24, 29, 41, 50, 60, 76 | IOVDD | +3V3 |
| 59, 68, 69 | ADC AVDD, USB OTP VDD, QSPI IOVDD | +3V3 |
| 62, 81 | VREG PGND, GND (exposed pad) | GND |

## I²C bus

| Address | Device | Set by |
| --- | --- | --- |
| 0x10 | U8, ES8388 codec | CE tied to GND |
| 0x30 | U9, LP5036 LED driver | ADDR0 and ADDR1 tied to GND. It also answers the broadcast address 0x1C |
| 0x6B | U10, BQ25611D charger | Fixed |

## Firmware notes

- **PIO windows.** Each PIO block reaches 32 GPIO, either 0–31 or 16–47
  (GPIOBASE).
  - PIO1: the encoders, 1–8, in the 0–31 window. Four state machines, so it is
    full.
  - PIO0: the codec's I²S (16–19) and the I²S port (31–34), in the 16–47 window.
  - PIO2: S/PDIF (35–36), in the 16–47 window.
- **Internal pull-ups.** The four encoder pushes (9–12) and the footswitch (13)
  have none on the board.
- **MIDI uses UART1 on 23 and 24.** TX on 24 is the ordinary F2 function. RX on
  23 needs the RP2350's F11 (UART_AUX) function, which the RP2040 doesn't have.
- **USB connect events.** GPIO 37 can take the USB controller's VBUS DET
  function directly, or be read as a GPIO and passed to the USB stack in
  software.
- **Clock outputs.** CLK_GPOUT is only on 13, 15, 21, 23, 24 and 25; MCLK uses
  15 (GPOUT1).
- **ADC.** Only GPIO 40–47 have it. 40 reads the battery; 42, 43, 46 and 47 are
  spare ADC inputs on test points.
