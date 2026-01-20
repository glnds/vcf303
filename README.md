# VCF303 Reverse Engineering & Troubleshooting

Documentation for the **DinSync VCF303** eurorack module - a TB-303 filter clone.

## About

The VCF303 replicates the iconic 4-pole diode ladder filter, envelope generator, and accent circuit of the Roland TB-303. No official schematic exists; this repo documents reverse engineering efforts using TB-303 references and VCF303 BOMs.

## Documentation

| Directory | Contents |
|-----------|----------|
| `docs/BUILD/` | Build manual (assembly instructions) |
| `docs/MANUAL/` | User manual (operation, calibration) |
| `docs/BOM/` | Bills of materials (BASE, TOP, TOTAL PCBs) |
| `docs/TROUBLESHOOTING/` | Diagnostic guides |
| `docs/MODS/` | Hardware modifications |

## Common Issues

### Accent Not Working

**Symptom**: Trigger reaches AC TRIG input but filter doesn't respond.

**Most likely cause**: 1µF tantalum capacitor (C13 equivalent) DC leakage.

**Fix**: Replace both 1µF tantalums with WIMA MKS02 polyester film caps (2.5mm pitch). See [accent-capacitor-upgrade.md](docs/MODS/accent-capacitor-upgrade.md).

## Key Specs

- **Power**: ±12V eurorack
- **Internal reference**: 5.33V (adjustable via TM1)
- **PCB lead spacing**: 2.5mm for capacitors
- **Accent switch IC**: CD4066BE

## References

- [x0x-heart / x0xb0x](https://www.ladyada.net/wiki/x0x/envelopemods) - open source TB-303 clone
- [Devil Fish TB-303](https://www.firstpr.com.au/rwi/dfish/303-unique.html) - circuit analysis
- [ModWiggler VCF303](https://modwiggler.com/forum/viewtopic.php?t=261360) - community discussion
