# STM32 Development Board

A compact 4-layer STM32 development board with USB, SWD programming, a GPIO breakout and an on-board IMU, designed in Altium Designer.

![3D render of the board](docs/images/3D_View.png)

## Overview

This board was built by following the Phil's Lab tutorial [STM32 PCB Design - Complete Walkthrough - Altium Designer & JLCPCB - Phil's Lab #41] (https://www.youtube.com/watch?v=PMEpQZ90f34)
as a hands-on way to learn the Altium Designer workflow, from schematic capture through layout to fabrication outputs. 
The original design and concept are Phil's. This repository is my own build of it.

## Key Specs

| | |
|---|---|
| **MCU** | STM32F411CEU6, 48-pin QFN |
| **Board size** | 30 mm x 30 mm |
| **Layers** | 4 |
| **Power input** | USB |
| **Regulator** | AMS1117-3.3 |
| **Programming** | TC2030-CTX-NL |
| **Expansion** | 6-pin GPIO header |
| **Other** | Crystal (CMP-27762-010727-1), Inertial Measurement Unit (MPU-6050) |
| **Software** | Altium Designer 26.12.2 |

## Board Views

### Full layout (all layers)
![Full layout](docs/images/FullView.png)

### Layer stackup

| Layer | Purpose | Image |
|---|---|---|
| Layer 1 (Top) | Components and signal routing | ![Top](docs/images/Layer_1.png) |
| Layer 2 | [Ground plane] | ![Layer 2](docs/images/Layer_2.png) |
| Layer 3 | [Ground plane] | ![Layer 3](docs/images/Layer_3.png) |
| Layer 4 (Bottom) | Power routing and signals | ![Bottom](docs/images/Layer_4.png) |

## Design Notes

- **4-layer stackup:** The dedicated ground planes give a solid return path for USB and the MCU, and leaves the top layer free for routing.
- **MCU choice:** Chosen due to its strong power and fair price.
- **Decoupling:** The Decoupling Capacitors sit near the MCU Power Pins
- **Thermal pad:** The QFN exposed pad is connected to ground with a 5x5 grid of thermal vias. This improves heat dissipation and gives a low-impedance ground connection.
- **Mounting holes:** Four corner holes for mounting.

## Problems Solved

**Short-circuit violations from imported footprints**
After importing manufacturer footprints, DRC reported 29 short-circuit violations and 80 clearance violations, all inside the QFN packages.
- *Problem:* The thermal vias inside the footprints were on a different net than the exposed pad they touched, so Altium treated them as shorts.
- *Fix:* After the board was made, replacing the components with new ones fixed this issue.

**Manufacturing rule mismatches**
DRC also flagged 161 solder mask sliver violations and 4 hole size violations. 
- *Problem:* The default rules didn't match JLCPCB's capabilities.
- *Fix:* I updated the rules to match JLCPCB's minimums/maximums.

**Keep-Out Region**
DRC flagged 6 clearance constraint violations by the 6 pins in the SWD.
- *Problem:* The keep-out region in the middle of the SWD was too big.
- *Fix:* I unlocked the primitives of the SWD, and adjusted the size of the keep-out region.

The final design passes DRC with 4 violations. 
These violations are negligible due to internal design in the IMU Component.

## Repository Structure

├── hardware/         Altium project, schematics, PCB and libraries
├── outputs/
│   ├── gerbers/      Gerber and drill files (zip)
│   ├── bom/          Bill of materials
│   ├── schematic.pdf
│   └── drc_report.html
└── docs/images/      Renders and layout screenshots


## How to Open

1. Install Altium Designer 26.12.2 or newer.
2. Open `hardware/[ProjectName].PrjPcb`.
3. Libraries are included in Altium

## Manufacturing

- **Fab:** JLCPCB
- **Files:** Gerbers and drill files are in `outputs/gerbers/`.

## License

MIT, see [LICENSE](LICENSE).
