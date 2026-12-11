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
| Display (`LCD_Display`) | WC1602A 16×2 LCD | Shows the result |
| Buzzer (`Zujalica`) | TMB12A05, LM311 comparator, BC327 | Audible signal |
| Power supply (`PSu`) | 18650 holder, LT1171 switching regulator, isolated DC/DC converters (Murata MEE3S0505SC, XP Power IA0515D), P-MOSFET switch | Supplies the low-voltage side and the isolated sides of the sensors |

The full parts list is in [`docs/bom.csv`](docs/bom.csv) and the complete schematic in [`docs/schematic.pdf`](docs/schematic.pdf).

## PCB layout

- Two copper layers, through-hole parts only, board about 202 × 143 mm
- The 230 V side is a separate zone with its own warning label and a clear isolation gap to the low-voltage side; only the isolation amplifiers and isolated DC/DC converters cross it
- Net classes for signal, power, two separate grounds and the mains (`Mreza_230V`) with wider clearances
- Parts placed with space between them, for hand soldering and probing
- Routed with Freerouting; two layout variants were compared (fully routed vs a smaller board) and this one was kept because it routes completely with fewer vias

**Design rule check** (KiCad 9 `kicad-cli pcb drc`): 0 unconnected pads, 0 schematic/PCB mismatches, 11 open items to fix before ordering (annular ring below 0.2 mm on 8 pads, 3 clearance violations of 0.22 mm on low-voltage nets).

| Top | Bottom |
|---|---|
| ![top](docs/pcb_top.png) | ![bottom](docs/pcb_bottom.png) |

## Repository layout

```
hardware/        KiCad 9 project: proj.kicad_pro, schematic sheets, proj.kicad_pcb, local symbol libraries
docs/            schematic.pdf, bom.csv, PCB renders
fabrication/     gerbers_drill.zip (copper, mask, silkscreen, outline, drill)
```

Open `hardware/proj.kicad_pro` in KiCad 9 or newer. Footprints and symbols are embedded in the board and schematic files.
