# SilesiaSat-1 Solar PCB

Solar PCB is the solar power conversion and measurement board design for the SilesiaSat-1 1U CubeSat laboratory demonstrator. The schematic combines LT1618-based conversion circuitry with an STM32G0B1KBT6 controller, panel current sensing, voltage and temperature measurements, output isolation and CAN.

| Design block | Implementation in the schematic |
| --- | --- |
| Power conversion | LT1618 with control and monitoring nets for the panel power stage |
| Measurements | INA180A1 panel current sense and ADC nets for panel voltage, bus voltage and temperature |
| Output | MAX40200 output isolation and `SOLAR_VBUS` at connector J4 |
| Controller | STM32G0B1KBT6, CAN transceiver and SWD |

Open the [KiCad project](hardware/kicad/solar_pcb.kicad_pro) and the [main schematic](hardware/kicad/solar_pcb.kicad_sch). The [MCU control sheet](hardware/kicad/MCU_CONTROL.kicad_sch) is a separate reference. The [BOM](documentation/bom.csv) covers the active schematic.

## Interfaces and design status

The Solar PCB design exposes solar bus output, ground, controller power and CAN on J4. In the EPS design these correspond to the J14 solar connector. The two schematic nets for the 3.3 V connection have different local names. See the [integration notes](https://github.com/DanielSledz03/cubesat-obc/blob/main/documentation/system-interfaces.md) for the comparison.

KiCad 10.0.6 opened the design and exported the BOM and netlist. ERC reported 1 error and 9 warnings. The layout file is an empty KiCad board. MPPT firmware, tracking efficiency and conversion performance remain unverified.

## Related repositories

- [OBC](https://github.com/DanielSledz03/cubesat-obc) contains mission control and the bench test setup.
- [EPS](https://github.com/DanielSledz03/cubesat-eps) receives the solar bus and switches controller power.
- [COMMS](https://github.com/DanielSledz03/cubesat-comms) contains the LoRa communications card schematic.
