# Pmod DAC: 4 channels, 24 bit, ±10 V

A Pmod board that lets an FPGA board drive four analog outputs up to ±10 V.
The schematic and the PCB were created with OpenTrace.

<p align="center"><img src="hardware/original/renders/iso_top.png" width="640" alt="3D render of the board, seen from above at an angle"></p>

| Top | Bottom | Bottom at an angle |
|---|---|---|
| <img src="hardware/original/renders/top.png" width="260" alt="3D render, top side"> | <img src="hardware/original/renders/bottom.png" width="260" alt="3D render, bottom side"> | <img src="hardware/original/renders/iso_bottom.png" width="260" alt="3D render, bottom side at an angle"> |

The pictures show the original board.

## Which board to order

There are two versions of the board. The circuit and the copper are the same.

| Version | Order it if | Size | Revision | Files |
|---|---|---|---|---|
| Original | you use the board **without** a case | 43.2 x 47.4 mm | REV A | [hardware/original/](hardware/original/) |
| Case version | you use the board **with** the case | 45.2 x 47.4 mm | REV B | [hardware/case-version/](hardware/case-version/) |

The case version has an insulated edge of 1.0 mm added on the left and on the right, and small notches at both rear corners. Parts and circuit are the same. The cases fit only this version.

| Case version, top | Case version, at an angle |
|---|---|
| <img src="hardware/case-version/renders/top.png" width="300" alt="3D render of the case version, top side"> | <img src="hardware/case-version/renders/iso_top.png" width="360" alt="3D render of the case version at an angle"> |

## Key numbers

These numbers are simulated or calculated. Nothing has been measured.

| Property | Value |
|---|---|
| Channels | 4 |
| Converter | 2 x Cirrus Logic CS43131, 24 bit audio DAC |
| Sample rate | 96 or 192 kSPS |
| Output | ±10 V open circuit, 51 ohm source resistance, SMA |
| Load | 5 kohm or more with all four channels in use, 1.2 kohm or more with one |
| Noise, 20 Hz to 40 kHz | 18.8 bit with a typical chip, 18.4 bit at the chip limit (calculated) |
| Distortion | about -100 dB at 20 kHz, -94 dB at 40 kHz (estimate from typical data sheet curves) |
| Output stage response | -0.058 dB at 20 kHz, -0.232 dB at 40 kHz (simulated) |
| Crosstalk on the board | -98 dB at 20 kHz, -124 dB at 1 kHz (simulated, upper estimate) |
| Supply | 3.3 V from the Pmod port. Typical 118 to 160 mA, the port must give 260 mA |
| PCB | 4 layers |

## What it can do

- Drive four outputs up to ±10 V.
- Output DC levels (DC coupled as built) or only the AC part of a signal.
- Keep the outputs disconnected until the supply is good. This is also the case at power-on.
- Switch all outputs off when one overload trips the supply. The outputs return by themselves (simulated).
- Protect each output with a clamp.
- Give the FPGA the audio master clock.

### Outputs

- **Outputs only. Never connect a source.**
- Bridge `DC` closed = DC coupled (as built). Cut it for AC coupling. The capacitor is 2.2 uF, the corner frequency 7.3 Hz into 10 kohm.
- With AC coupling, at most ±10 V DC may be present at the SMA.
- The outputs connect 0.3 to 1.1 s after power-on. Send zero until then.
- Green LED `SUPPLY GOOD`: on = supply good and outputs connected. Dark = overload or not ready, all outputs are off. The ±12 V rails are not measured.

### How much current

| Outputs in use | Guaranteed DC current at 10 V | Typical |
|---|---|---|
| all 4 | 2.1 mA | 5.9 mA |
| 2 | 4.1 mA | 11.8 mA |
| 1 | 8.3 mA | 23 mA |

A converter efficiency of 72 % is assumed. The 51 ohm is the source resistance only. The board is **not** made for 50 ohm loads.

## Block diagram

![Block diagram](docs/img/block_diagram.svg)

The full schematic is in [docs/pmod_dac_schematic.pdf](docs/pmod_dac_schematic.pdf).

## Pmod pins

12-pin Pmod plug, 2 x 6. All signals are 3.3 V.

| Pin | Signal | Direction | Pin | Signal | Direction |
|---|---|---|---|---|---|
| 1 | LRCK | host to board | 7 | SDIN_B (CH3, CH4) | host to board |
| 2 | SDIN_A (CH1, CH2) | host to board | 8 | RESET | host to board |
| 3 | MCLK 24.576 MHz | **board to host** | 9 | SCL | host to board |
| 4 | SCLK | host to board | 10 | SDA | both |
| 5, 11 | GND | | 6, 12 | 3.3 V | |

## How to communicate

The board has two interfaces:

- **I2C** to set up the two DAC chips.
- **I2S** to send the samples.

### Before you plug it in

- **Pin 3 (MCLK) is an output of the board. Set it as an input in the FPGA.**
- Put MCLK on a clock-capable pin (Arty A7 JB/JD, Genesys-2 JA, USB104-A7 JA, Zybo Z7 JB).
- Plug the board in directly, without a cable.

### Clocks

The board has a 24.576 MHz oscillator. It sends this clock to the FPGA as MCLK. The FPGA makes SCLK and LRCK from MCLK.

| Sample rate (LRCK) | SCLK | MCLK |
|---|---|---|
| 96 kHz | 6.144 MHz | 24.576 MHz |
| 192 kHz | 12.288 MHz | 24.576 MHz |

### Audio data (I2S)

- 64 SCLK per frame, 24 bit, MSB first. The first bit comes one SCLK after the LRCK edge.
- LRCK low = first slot.
- Change the data on the falling edge of SCLK.
- CH1 and CH3 are output B of their chip, CH2 and CH4 are output A. Swap the two slots in the host.
- The data sheet does not state which slot feeds output A. Check it once with a tone in one slot.

![I2S format and start sequence](docs/img/timing.svg)

Timing margin at the DAC (calculated, a host clock skew of 2 ns is assumed): setup and hold are 55.9 and 60.9 ns at 96 kSPS, 19.3 and 24.3 ns at 192 kSPS. See [simulation/dac_digital_timing.txt](simulation/dac_digital_timing.txt).

### Registers (I2C)

- I2C addresses (7 bit): chip A (CH1, CH2) `0x30`, chip B (CH3, CH4) `0x33`.
- One write = chip address, 3 bytes register address, `0x00`, data byte.

### Start sequence

Wait 10 ms after power-on. Set RESET low for at least 1 ms, then high, then wait 1.5 ms. Then write to both chips in this order:

| # | Register | Value | Meaning |
|---|---|---|---|
| 1 | 0x1000B | 0x04 (96 kSPS) or 0x06 (192 kSPS) | sample rate |
| 2 | 0x90000 | 0x00 | high-pass off, fast filter |
| 3 | 0x90001, 0x90002 | 0x00 | **volume 0 dB (after reset it is -60 dB)** |
| 4 | 0x90003 | 0xA0 | automatic mute off |
| 5 | 0xB0000 | 0x1C | HV_EN = 0; needed because VP is only 3.3 V |
| 6 | 0x80000 | 0x20 | full scale 1.41 Vrms |
| 7 | 0x10006 | 0x02, then 0x00, wait 150 us | external clock 24.576 MHz |
| 8 | 0x10010, 0x80032 | 0x99, 0x20 | switch-on sequence, start |
| 9 | 0x20000 | 0xBE, then 0xAE, wait 12 ms | serial port on, then outputs on |
| 10 | 0x80032, 0x10010 | 0x00, 0x00 | switch-on sequence, end |

**Before you switch the power off:**

1. Write 0xF0010 = old value AND 0xFE.
2. Write 0x20000 = 0xBE.
3. Read 0xF0000 until bit 0 (PDN_DONE) is 1.
4. Write 0x20000 = 0xFE.
5. Set RESET low.

Mute alone is not enough.

### Host example

**Not yet tested on hardware.** It does the start sequence for 96 kSPS.

```c
/* Your own functions: i2c_write(addr7, data, n) sends START, address + write, n bytes, STOP.
   reset_pin(level) drives the RESET pin of the board. */
static void wr(uint8_t chip, uint32_t reg, uint8_t val)
{
    uint8_t b[5] = { (uint8_t)(reg >> 16), (uint8_t)(reg >> 8), (uint8_t)reg, 0x00, val };
    i2c_write(chip, b, 5);
}
static void both(uint32_t reg, uint8_t val) { wr(0x30, reg, val); wr(0x33, reg, val); }

void dac_start_96k(void)
{
    delay_ms(10);                                        /* after power-on */
    reset_pin(0); delay_ms(1); reset_pin(1); delay_us(1500);
    both(0x1000B, 0x04);                                 /* 96 kSPS */
    both(0x90000, 0x00);                                 /* high-pass off, fast filter */
    both(0x90001, 0x00); both(0x90002, 0x00);            /* volume 0 dB */
    both(0x90003, 0xA0);                                 /* automatic mute off */
    both(0xB0000, 0x1C);                                 /* HV_EN = 0 */
    both(0x80000, 0x20);                                 /* full scale 1.41 Vrms */
    both(0x10006, 0x02); both(0x10006, 0x00); delay_us(150);   /* external clock */
    both(0x10010, 0x99); both(0x80032, 0x20);
    both(0x20000, 0xBE); both(0x20000, 0xAE); delay_ms(12);    /* outputs on */
    both(0x80032, 0x00); both(0x10010, 0x00);
}
```

### Gain and offset calibration (once per channel)

The hardware reaches 10.5 to 11.6 V and has an offset of about 3 mV typical, 11 mV at most. Correct both in the FPGA:

1. Send 0 and measure the output `V0`. Send +5 000 000 and measure `V1`. `lsb = (V1 - V0) / 5000000` (about 1.3 uV).
2. `OFFS = round(-V0 / lsb)`, `GAIN = round(2**16 * 10 V / (2**23 * lsb))` (about 59 500).

```vhdl
-- x: signed(23 downto 0), +-2**23 = +-10 V;  GAIN: signed(17 downto 0);  OFFS: signed(23 downto 0)
p := x * GAIN;                                          -- 42 bit
y <= resize(shift_right(p + 2**15, 16) + OFFS, 24);     -- cannot overflow: GAIN < 2**16, |OFFS| < 10000
```

Drift after the correction:

- Offset (at 0 V): 11 uV/K typical, 45 uV/K at most, so at most 0.9 mV over 20 K.
- Gain: 100 ppm/K typical from the DAC chip, no maximum in its data sheet. That is about 1 mV/K at 10 V, or 20 mV over 20 K.

Calibrate when the board is warm. For an exact DC voltage repeat the calibration when the temperature changes. This board is not a precision DC source.

The register values are described in the [CS43131 data sheet](https://www.cirrus.com/products/cs43131/).

## Speeds

| Item | Value |
|---|---|
| Sample rate | 96 or 192 kSPS |
| MCLK (board to host) | 24.576 MHz |
| SCLK | 6.144 MHz at 96 kSPS, 12.288 MHz at 192 kSPS |
| Audio data | two lines, each with two channels in 32-bit slots |
| Output stage bandwidth | -0.232 dB at 40 kHz, no peak (simulated, without the filter of the DAC chip) |
| Images of a full-scale tone | about -80 dB (1 mV) at 96 kSPS, -83 dB at 192 kSPS |

## Simulation results

All results below are simulated or calculated. They are not measurements. They were made for the original board.

### Frequency response

![Frequency response](simulation/dac_response.png)

### Noise

![Noise](simulation/dac_noise.png)

### Crosstalk

![Crosstalk](simulation/dac_crosstalk.png)

The two outputs of one DAC chip have their own crosstalk (data sheet value, shown on the right). Connectors and cables add to it.

### Heat and current

<img src="simulation/dac_heat.png" width="520" alt="Simulated temperature rise on the board, worst case">

![Current density](simulation/dac_current.png)

### Other checks

| Check | Result |
|---|---|
| Phase margin of the output stage | 61 degrees with 0.1 nF, 75 degrees with 1 nF; at least 61 degrees in 300 random boards |
| Gain spread of the output stage | ±0.145 % (the chip adds ±5 %, removed by the calibration) |
| Start (averaged model) | supply up after 0.15 to 0.56 s, outputs connect after 0.3 to 1.1 s |
| Overload of 100 ohm (averaged model) | the supply trips, all four outputs go off and return by themselves |
| Click at power-on and power-off | at most 11 mV if the host mutes first |
| Unplugged while playing | output undefined for up to 0.35 ms, at most about ±11.6 V |
| Voltage drop at 217 mA | 1.7 mV in the supply, 0.15 mV in ground |
| Copper | highest current density 23 A/mm2, busiest via 155 mA |

The details are in the text files in [simulation/](simulation/).

## Power and heat limits

### Supply

**3.3 V, 260 mA from the Pmod port.**

| Case | Current |
|---|---|
| Quiet | 118 mA |
| Typical (4 x 10 V DC into 5 kohm) | 160 mA |
| Worst case | 217 mA |
| At start | up to 260 mA |

**A host that allows only 100 mA per Pmod port is not supported.** These Digilent reference manuals allow "up to 1A of current" per port:

| Board | Reference manual | PDF page |
|---|---|---|
| Arty A7 | Digilent Arty A7 Reference Manual | 22 |
| Basys 3 | Digilent Basys 3 Reference Manual | 17 |
| Zybo Z7 | Digilent Zybo Z7 Reference Manual | 29 |
| Nexys A7 | Digilent Nexys A7 Reference Manual | 25 |

### Outputs

- **Outputs only. Never connect a source.**
- An overload on one output switches off all four.
- The LED does not watch the ±12 V rails.

### Temperature

**Use the board up to 40 C ambient.** The DAC chips are specified to 70 C.

| Case | Board above the air | Warmest chip above the air |
|---|---|---|
| Typical, 0.44 W | +12 K | +19 K |
| Worst case, 0.58 W | +16 K | +24 K (DAC chips +17 K) |
| Worst case, weak cooling | +24 K | +32 K (DAC chips +25 K) |
| One output overloaded, supply not tripped, 0.79 W | +21 K | +43 K (DAC chips +22 K) |

The heat transfer to the air is an assumption of the simulation. These numbers are for the bare board. For the board inside a case see [Case](#case): those limits are rough estimates, not a simulation.

The board covers the neighbouring Pmod port on each side.

## Ordering notes

These notes are for both versions. The files for JLCPCB are in [hardware/original/fab/](hardware/original/fab/) and [hardware/case-version/fab/](hardware/case-version/fab/). Read the `ORDER-NOTES.txt` in the folder you use before you order ([original](hardware/original/fab/ORDER-NOTES.txt), [case version](hardware/case-version/fab/ORDER-NOTES.txt)). The case version also has a cut-out at both rear corners: ask the board maker to keep it.

- 4 layers, 1.6 mm FR4, ENIG. Vias 0.2 mm hole / 0.45 mm pad. No impedance control.
- Standard PCBA is needed because of the SMA connectors.
- One-sided assembly leaves two legs of each SMA connector open on the bottom side. Solder these 8 joints by hand.
- SMA connector BWSMA-KE-P001 (LCSC C496550): the drawing of its maker gives a slot of 1.7 ±0.10 mm. A 1.6 mm board fits with 0.1 mm play. JLCPCB makes 1.6 mm ±10 % (1.44 to 1.76 mm): a board at the thick end can be up to 0.16 mm too thick for the slot. Ask for 1.6 mm or a little less, or bend the legs open by hand. A replacement drawn for a 1.6 mm board is Minlianda MLD-SMA-KE-H13.5-1.6 (LCSC C52766461). Its drawing gives no slot tolerance, and it was not tried.
- The Pmod plug is a through-hole part. JLCPCB can solder it for a fee, or solder it yourself.
- Low stock when checked: CS43131-CNZR (C965907), 44 pieces, two per board.
- Parts cost per board: \$24.4 at 5 boards, \$22.7 at 10. No quote for boards and assembly was requested.
- Delivered state of the bridges: `DC` closed.
- Follow the first-board tests in the order notes.

## Case

There are two cases. Both are for the **case version** of the board (REV B). The SMA connectors and the Pmod plug stay free. The LED shows through a small hole in the lid.

| | 3D printed | CNC aluminium |
|---|---|---|
| Outside | 49.60 x 48.90 x 13.2 mm | 55.40 x 48.80 x 13.0 mm |
| Lid | pressed on, no screws | six M2 x 8 screws |
| Material | PETG | aluminium EN AW-6082 T6 or 6061 T6, anodised |
| Shields noise | no | with the ground gasket (not measured) |
| Air temperature, up to (estimate) | 40 °C | 50 °C |
| Two cased modules side by side: plug centres at least | 49.6 mm | 55.4 mm |

The temperature is an estimate from a simple thermal network at full load. The chip limit would be reached at about 45 °C (printed) and 56 °C (aluminium). The aluminium value needs the thermal pad. Nothing was measured.

The two Pmod ports directly beside the module stay blocked, as with the bare board. Two cased modules fit three ports apart (68.58 mm). Two ports apart is not enough.

In both cases the `DC` solder jumpers are inside: set them before you close the case. The green `SUPPLY GOOD` LED shows through the hole in the lid.

### 3D printed

<p align="center"><img src="case/print/renders/assembled_front.png" width="420" alt="Printed case, assembled, front"> <img src="case/print/renders/exploded.png" width="420" alt="Printed case, the parts apart"></p>

<p align="center"><img src="case/print/renders/top.png" width="420" alt="Printed case, seen from the top"> <img src="case/print/renders/bottom.png" width="420" alt="Printed case, seen from the bottom"></p>

Files in [case/print/](case/print/):

| File | What it is |
|---|---|
| `bottom.3mf`, `lid.3mf` | the two parts in two colours, ready to print |
| `*_case_colour1.stl`, `*_text_colour2.stl` | the same, one STL per colour, for other slicers |
| `bottom.step`, `lid.step`, `*_no_text.step` | CAD files |
| `lid_press_0.05.*`, `lid_press_0.25.*` | lid with a looser or a tighter fit |
| `press_fit_test/` | small test print for the fit |

Print (made for a Bambu Lab X1 Carbon, 0.4 mm nozzle, profile "0.20mm Standard @BBL X1C"):

- PETG. PLA gets soft too early.
- Filament 1 is the case, filament 2 is the text and the logo. Use two colours with a strong contrast.
- Do not turn the parts: the faces with the text lie on the bed. Use a textured PEI plate, or a smooth one with glue stick.
- 3 walls, 15 % infill, no supports.
- Print `press_fit_test/press_fit_test.3mf` first. It has three lid slices with press ribs of 0.05, 0.15 and 0.25 mm (1, 2 and 3 grooves). The lid uses 0.15 mm. Too tight: print `lid_press_0.05.3mf`. Too loose: print `lid_press_0.25.3mf`.

Assemble:

1. Set the solder jumpers.
2. Lay the board into the bottom part from above. The SMA connectors go into the front openings, the two posts into the notches of the board.
3. Press the lid on until it touches the board. It then stands about 0.4 mm above the bottom part. This gap is wanted. Do not press harder.
4. To open: put a flat plastic tool (at most 1 mm thick, 4 mm wide) into the slot in a side wall, turn it until the lid edge rises, then do the same on the other side.

### CNC aluminium

<p align="center"><img src="case/cnc/renders/assembled_front.png" width="420" alt="Aluminium case, assembled, front"> <img src="case/cnc/renders/exploded.png" width="420" alt="Aluminium case, the parts apart"></p>

<p align="center"><img src="case/cnc/renders/top.png" width="420" alt="Aluminium case, seen from the top"> <img src="case/cnc/renders/bottom.png" width="420" alt="Aluminium case, seen from the bottom"></p>

Files in [case/cnc/](case/cnc/):

| File | What it is |
|---|---|
| `bottom.step`, `lid.step` | the two parts with engraving |
| `drawing.pdf` | 7 sheets: all dimensions, tolerances, threads, finish, engraving, places without anodising |
| `parts-list.md` | screws, thermal pad, ground gasket |
| `*_no_text.step` | the same parts without engraving |

Order:

- Send `bottom.step`, `lid.step` and `drawing.pdf` to the shop.
- A 3-axis mill makes both parts, each in two set-ups. The smallest cutter for the shape is Ø2.0 mm, for the engraving Ø0.3 mm.
- Ask for the masked places on sheet 5 of the drawing.

Assemble:

1. Set the solder jumpers.
2. Cut the thermal pad to 36 x 30 mm. Lay it on the floor of the bottom part: 5 mm from the left and right pocket walls, front edge 8 mm behind the front edge of the board. Keep the pins of the Pmod plug free.
3. For shielding: lay the ground gasket on the floor of the opening of CH1.
4. Lay the board in from above, then put the lid on.
5. Turn in the six screws crosswise, about 0.1 Nm. The lid touches the board, not the bottom part: a gap of about 0.3 mm stays all around. This gap is wanted.

## Folder overview

| Folder | Content |
|---|---|
| [hardware/original/](hardware/original/) | Original board: `kicad/`, `fab/` (Gerber and drill files, BOM, placement file, order notes), `renders/` |
| [hardware/case-version/](hardware/case-version/) | Board for the case (REV B): `kicad/`, `fab/`, `renders/`, schematic PDF. KiCad project: `kicad/pmod_dac4.kicad_pro` |
| [simulation/](simulation/) | Simulation results as text and pictures |
| [docs/](docs/) | Schematic PDF, block diagram, timing picture, [registers and unused pins](docs/registers_and_straps.txt), [design rule check results](docs/checks.txt) |
| [case/](case/) | Case files: `print/` (3D print) and `cnc/` (aluminium) |

The KiCad 10 project is `hardware/original/kicad/pmod_dac4.kicad_pro`. It has its own symbol, footprint and 3D model libraries.

## License

Copyright 2026 Nils Achermann. Created with OpenTrace, prompted by Nils Achermann.

This project is licensed under the [CERN Open Hardware Licence Version 2, Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0). In short:

- You may use, change, build and sell it.
- Keep the [NOTICE](NOTICE) with the names Nils Achermann and OpenTrace and the link to this project in your version, and state what you changed and when.
- If you pass on a changed version, or products made from it, its design files must be available under the same licence.
- Products must show the link `https://github.com/nacherman/pmod-dac-4ch` on the product, its packaging or its documentation.

The licence text and the NOTICE are what counts. Third-party material, such as the 3D models of purchased components, stays under its own terms.

<p align="center"><b>Designed and made by Nils Achermann</b><br><i>Developed with passion, fuelled by Mate.</i></p>
