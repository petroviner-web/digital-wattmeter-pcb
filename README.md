# Digital Wattmeter – KiCad PCB

Schematic and two-layer through-hole PCB of a digital wattmeter for 230 V single-phase mains, designed in **KiCad 9**. The mains side is galvanically isolated from the low-voltage measurement and display side, which runs from an 18650 Li-ion cell.

Student team project at the Faculty of Technical Sciences, University of Novi Sad (Measurement and Control).
Authors: **Stefan Petrović** and **Dušan Ćetojević**.

> **Status: design only.** The schematic and the routed PCB are finished; the board has not been manufactured or tested.
>
> **Safety:** this board connects to 230 V mains. It is a student design that has not been verified on real hardware. Do not build or power it without a qualified review.

![PCB, top side (KiCad 3D render)](docs/pcb_top.png)

## What is on the board

| Block (schematic sheet) | Main parts | Role |
|---|---|---|
| Voltage sensor (`Naponski_senzor`) | 4 × 1.6 MΩ divider, ACPL-790B isolation amplifier, OP07, varistor, fuse | Scales the mains voltage down and carries it across the isolation barrier |
| Current sensor (`Strujni_senzor`) | 10 mΩ / 3 W shunt (Vishay WSL), ACPL-790B, INA128, fuse, varistor | Measures load current on the mains side and carries it across the barrier |
| Analog multiplier (`Analogni_mnozac`) | MPY634 | Multiplies voltage and current signals into an instantaneous-power signal |
| ADC (`MAX1498`) | MAX1498 | High-resolution A/D conversion of the measured signal |
| Microcontroller (`MCU`) | ATmega328P, 16 MHz crystal, MCP23008 I/O expander | Reads the measurement, drives the display and the buzzer |
| Display (`LCD_Display`) | WC1602A 16×2 LCD module on a 1×16 header, 4 × M2.5 mounting holes | Shows the result |
| Buzzer (`Zujalica`) | TMB12A05, LM311 comparator with hysteresis, BC327 | Audible alarm above a set power level |
| Power supply (`PSu`) | 18650 holder (MPD BH-18650-PC), LT1171 switching regulator, isolated DC/DC converters (Murata MEE3S0505SC, XP Power IA0515D), P-MOSFET switch | Supplies the low-voltage side and the isolated sides of the sensors |
| Mounting holes (`Mounting holes`) | 4 × M2.5 | Hold the LCD module on standoffs above the board |

The full parts list is in [`docs/bom.csv`](docs/bom.csv) and the complete schematic in [`docs/schematic.pdf`](docs/schematic.pdf).

## PCB layout

- Two copper layers, through-hole parts only, board 200.8 × 145.1 mm with a 3 mm margin from the parts to the edge on every side
- Parts grouped into functional blocks, each labelled on the silkscreen: power supply, U/I measurement (230 V), analog processing, A/D converter, MCU, I/O expander, display and alarm; the 230 V area is also marked "OPASNO 230V" (danger, 230 V)
- The LCD module stands vertically on the right side on 11 mm standoffs; its outline is marked on the silkscreen and only its header is underneath it
- **Isolation barrier:** keep-out zones 5.4–5.9 mm wide between the 230 V side and the low-voltage side (no tracks, vias or copper pour), with 1 mm milled slots between the pin rows of both ACPL-790B isolation amplifiers. Only the isolation amplifiers and the isolated DC/DC converter cross it
- **Isolation design rule** (`hardware/proj.kicad_dru`): at least 6 mm between any copper on the 230 V side and any copper on the low-voltage side (reinforced insulation, 300 V, pollution degree 2, IEC 60664-1). The ground pours are pulled back from the barrier to keep this distance. The isolation parts themselves are excluded, because their package sets that spacing
- Net classes: signal, power, two separate grounds with different via sizes (`GND`, `GND1`), mains (`Mreza_230V`, 3 mm tracks, 2 mm clearance, 1.8 mm vias) and the mains voltage divider (`Mreza_delitelj`)
- Ground pour on both layers: `GND` on the low-voltage side and `GND1` on the isolated side, joined across the layers by stitching vias on an 8 mm grid
- Fully routed with Freerouting: 834 track segments, 11 signal vias, about 4.9 m of tracks

**Design rule check** (KiCad 9 `kicad-cli pcb drc`, including the isolation rule): 0 errors, 0 warnings, 0 unconnected pads, 0 schematic/PCB mismatches.

The weakest point of the isolation is the Murata MEE3S0505SC: its input and output pins are on a 2.54 mm pitch. A DC/DC converter rated for reinforced insulation would be needed in a real product.

| Top | Bottom |
|---|---|
| ![top](docs/pcb_top.png) | ![bottom](docs/pcb_bottom.png) |

## Repository layout

```
hardware/        KiCad 9 project: proj.kicad_pro, schematic sheets, proj.kicad_pcb, proj.kicad_dru (isolation rule), local symbol libraries
docs/            schematic.pdf, bom.csv, PCB renders
fabrication/     gerbers_drill.zip (copper, mask, silkscreen, outline, drill)
```

Open `hardware/proj.kicad_pro` in KiCad 9 or newer. Footprints and symbols are embedded in the board and schematic files.
