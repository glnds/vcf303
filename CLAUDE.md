# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Hardware reverse engineering and troubleshooting documentation for the **DinSync VCF303** eurorack module - a clone of the Roland TB-303 bass synthesizer filter section.

**No schematic available** (closed source). Reverse engineering relies on:

- TB-303 service documentation and schematics
- x0xb0x / x0x-heart open source projects
- Devil Fish TB-303 modification documentation
- VCF303 BOMs (parts lists)

## Repository Structure

```text
docs/
├── BUILD/           # VCF303_build_manual.pdf - assembly instructions
├── MANUAL/          # VCF303_User_Manual.pdf - operation guide
├── BOM/
│   ├── PDF/         # Bill of materials (BASE, TOP, TOTAL PCBs)
│   └── XLSX/        # Excel versions of BOMs
├── TROUBLESHOOTING/ # Diagnostic guides
└── MODS/            # Hardware modification guides
```

## Key Technical Context

### VCF303 Architecture

- **BASE PCB**: Main filter circuit (4-pole diode ladder), envelope, accent
- **TOP PCB**: Front panel controls, jacks, potentiometers
- **Power**: ±12V eurorack, 5.33V internal reference
- **PCB lead spacing**: 2.5mm (0.1") for capacitors

### TB-303 Reference Components

| VCF303 Component | TB-303 Equivalent | Function |
|------------------|-------------------|----------|
| CD4066BE | IC12 | Accent analog switch |
| 2SC945P (14x) | Q transistors | Filter/control |
| 2SA733P (4x) | PNP transistors | Biasing |
| 1µF tantalum (2x) | C13 | Accent timing (known failure) |

### Known Issues

**Accent circuit failure**: Most common issue. C13 (1µF tantalum) DC leakage causes accent malfunction even when capacitance measures correctly. Fix: replace with WIMA MKS02 1µF/50V polyester film (2.5mm pitch).

## Research Resources

- [x0x Envelope Mods](https://www.ladyada.net/wiki/x0x/envelopemods) - C13, Q35, Q37 details
- [Devil Fish TB-303 Analysis](https://www.firstpr.com.au/rwi/dfish/303-unique.html) - accent/envelope operation
- [ModWiggler VCF303 threads](https://modwiggler.com/forum/viewtopic.php?t=261360) - user experiences
- [Gearspace TB-303 Maintenance](https://gearspace.com/board/electronic-music-instruments-and-electronic-music-production/1116801-tb-303-maintenance-repair-thread.html) - repair knowledge
