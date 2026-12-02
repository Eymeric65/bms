# MES48: BMS slave board for a Formula Student battery module

This repository holds the BMS slave board I designed in summer 2023 when I was working in a Formula Student team (EPSA, Centrale Lyon). One board sits on each module of the accumulator, measures the 12 cells in series and their temperatures, balances them, and talks to the master through isoSPI.

It is the first version of the board (the silkscreen says "MES48 V0.1"), with the KiCad sources and the Gerber files I generated on 2023-08-31.

**Disclaimer:** I don't guarantee that this board will be rule compliant, and a BMS is a safety part of the car. These files are given "as is", everything needs to be well understood by your team before you build it.

![3D view of the board](docs/board-3d.png)

## What the board does

The module it was designed for is a 12S 6P of INR18650-25R cells (3.6 V and 2.5 Ah per cell), 12 modules in series for a 518.4 V nominal accumulator.

- **Cell measurement:** an LTC6811-1 measures the 12 cell voltages, each input has its own RC filter.
- **Passive balancing:** one PMOS (BSS315P) and a 25 Ω resistor per cell, driven by the LTC6811.
- **Temperatures:** 16 thermistor inputs go through two I2C analog muxes (ADG728) and a buffer (LTC6255) to one ADC input of the LTC6811.
- **Communication:** two isoSPI ports with a signal transformer (SM91501ALE) and an EMI filter, so the boards can be daisy chained.
- **Power stage:** a small buck converter (LT3990) makes the 5 V from the module itself.

The board is 144.5 x 54.5 mm, 2 layers, 103 components.

## Content

| Folder | Content |
|---|---|
| `kicad/` | KiCad 7 project: schematic (one A3 sheet), PCB, project file and the footprint of my logo. Symbols and footprints are embedded in the files, so it opens without my libraries. |
| `gerbers/` | Gerber and drill files generated on 2023-08-31. |
| `bom/` | Bill of materials exported from KiCad (`BMS V1.0.csv`) and the Mouser order list. |
| `docs/schematic.svg` | Picture of the schematic, to read it without KiCad. |
| `docs/blocks/` | Screenshots of each block of the schematic (LTC6811, balancing stages, thermal mux, signal transformer, power stage). |
| `docs/diagrams/` | draw.io diagrams of the module and of the placement in the container. |

## What is missing

- The board was built and tested, but there is no test report here. This is a V0.1, check the schematic against the datasheets before you order anything.
- The 3D models of the components are not included, the 3D view of KiCad will be mostly empty.
- The datasheets are not included, you can find them on the manufacturer websites with the part numbers of the BOM.
- `docs/schematic.svg` is drawn by a small script and not by KiCad. The wiring is exact, but some labels overlap. In case of doubt, open the KiCad file.

## Thanks

Thanks to the EPSA team!
