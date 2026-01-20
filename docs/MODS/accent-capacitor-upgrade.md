# VCF303 Accent Circuit Capacitor Upgrade

## Problem

TB-303 and VCF303 accent failures are commonly caused by C13 (1µF tantalum) capacitor DC leakage. Even when capacitance measures correctly, increased DC leakage with age disrupts the timing circuit.

## Solution

Replace both 1µF tantalum capacitors (C13 equivalents) with film capacitors for zero DC leakage and superior long-term reliability.

## Important: VCF303 PCB Lead Spacing

**The VCF303 uses 2.5mm (0.1") lead spacing** for capacitors. Standard 5mm WIMA parts will NOT fit without bending leads.

**VCF303 Power**: ±12V eurorack (±12VDC rails, 5.33V internal reference)

## Capacitor Selection Priority

### 1. Polyester (PET) 2.5mm Pitch - RECOMMENDED ⭐

**Why**: Only WIMA film option available in 1µF with 2.5mm pitch. Vastly superior to tantalum for timing circuits.

#### WIMA MKS02 1µF/50V (PERFECT FIT)

- **Manufacturer P/N**: MKS0B041000F00KSSD
- **Type**: Metallized Polyester (PET)
- **Rating**: 1µF, 50VDC, 30VAC, ±10%
- **Size**: 5.5x10x4.6mm
- **Lead Spacing**: **2.5mm** (PCM 2.5)
- **Voltage Margin**: 50V >> 12V (4x safety margin - more than adequate)
- **Suppliers**:
  - **TME**: [MKS0B041000F00KSSD](https://www.tme.eu/en/details/mks02-1u_50/tht-film-capacitors/wima/mks0b041000f00kssd/) (MKS02-1U/50)
  - **eBay**: Search "WIMA MKS02 1uF 50V 2.5mm"
  - **Mouser**: Search "WIMA MKS02 1uF 50V"
  - **DigiKey**: Search "MKS0B041000F00KSSD"

**Note**: WIMA does NOT make 1µF polypropylene (FKP02) in 2.5mm pitch - maximum is 0.01µF. MKS02 polyester is the only WIMA film option.

### 2. Alternative: 5mm Pitch (Requires Lead Bending)

**If 2.5mm pitch unavailable**, these 5mm parts can work with careful lead bending:

#### WIMA MKS2 1µF/63V

- **Manufacturer P/N**: MKS2C041001F00KSSD
- **Type**: Metallized Polyester (PET)
- **Rating**: 1µF, 63VDC, 40VAC, ±10%
- **Size**: 5x10x7.2mm
- **Lead Spacing**: **5mm** (will require bending to 2.5mm)
- **Suppliers**:
  - **TME**: [MKS2C041001F00KSSD](https://www.tme.eu/en/details/mks2-1u_63/tht-film-capacitors/wima/mks2c041001f00kssd/)
  - **Mouser**: Search "MKS2-1/63/10"
  - **Farnell**: [CA05627](https://cpc.farnell.com/wima/mks2-1uf-10-63v/capacitor-1uf-63v/dp/CA05627)
  - **DigiKey**: Search "MKS2C041001F00KSSD"

#### WIMA MKS2 1µF/100V

- **Manufacturer P/N**: MKS2D041001K00KSSD
- **Type**: Metallized Polyester (PET)
- **Rating**: 1µF, 100VDC, 63VAC, ±10%
- **Size**: 7.2x7.2x13mm (larger body)
- **Lead Spacing**: **5mm** (will require bending to 2.5mm)
- **Suppliers**:
  - **TME**: [MKS2D041001K00KSSD](https://www.tme.eu/en/details/mks2-1u_100/tht-film-capacitors/wima/mks2d041001k00kssd/)

### 3. Non-WIMA Alternatives (2.5mm pitch)

If WIMA MKS02 unavailable, search other manufacturers:

- **Vishay**: MKT series polyester film capacitors
- **Kemet**: R82 series polyester film capacitors
- **Panasonic**: ECQ-E series polyester film capacitors

**Search parameters**: 1µF, 50V minimum, 2.5mm (0.1") pitch, polyester/PET film

## Installation Notes

1. **Polarity**: Film capacitors are non-polar - can be installed either direction
2. **Lead Spacing**: VCF303 PCB uses **2.5mm (0.1") pitch**
   - **Direct fit**: WIMA MKS02 (2.5mm) - no modification needed
   - **With bending**: MKS2 (5mm) - carefully bend leads inward to 2.5mm spacing
3. **Lead Bending Technique** (for 5mm parts):
   - Gently bend leads inward at base using needle-nose pliers
   - Measure spacing before inserting (should be 2.5mm center-to-center)
   - Avoid sharp bends that could break leads
4. **Quantity**: Replace BOTH 1µF tantalum capacitors on BASE PCB
5. **Avoid**: Do NOT replace with new tantalums - same leakage issue will persist

## Technical Comparison

| Property | Tantalum (Original) | Film (Upgrade) |
|----------|---------------------|----------------|
| **DC Leakage** | Increases with age ❌ | Zero ✅ |
| **Reliability** | Degrades over time | Excellent long-term |
| **Dielectric Absorption** | Moderate | Very low (PP best) |
| **Temperature Stability** | Good | Excellent |
| **Failure Mode** | Silent degradation | Predictable |
| **ESR** | Low | Very low |

## Expected Results

After replacing tantalum with film capacitors:

- ✅ Accent circuit will function reliably
- ✅ No thermal drift issues (accent failing after warm-up)
- ✅ Consistent accent sweep timing
- ✅ Long-term stability (decades vs years)
- ✅ Same "acid" character (C13 is CV circuit, not audio path)

## References

- [ModWiggler: TB-303 Accent Failures](https://modwiggler.com/forum/viewtopic.php?t=139008)
- [Gearspace: TB-303 Maintenance Thread](https://gearspace.com/board/electronic-music-instruments-and-electronic-music-production/1116801-tb-303-maintenance-repair-thread.html)
- [x0x Envelope Mods (C13 Details)](https://www.ladyada.net/wiki/x0x/envelopemods)
- [TB-303 Unique Characteristics](https://www.firstpr.com.au/rwi/dfish/303-unique.html)
- [WIMA MKP10 Datasheet](https://www.wima.de/wp-content/uploads/media/e_WIMA_MKP_10.pdf)
- [WIMA MKP2 Datasheet](https://www.mouser.com/datasheet/2/440/e_WIMA_MKP_2-1139746.pdf)
- [WIMA Product Range](https://www.wima.de/en/our-product-range/)

## Quick Order Guide

**BEST: Direct fit, no lead bending**:

- **TME (Europe/Worldwide)**: [WIMA MKS02-1U/50](https://www.tme.eu/en/details/mks02-1u_50/tht-film-capacitors/wima/mks0b041000f00kssd/) - MKS0B041000F00KSSD - **2.5mm pitch, perfect fit**
- **eBay/Other**: Search "WIMA MKS02 1uF 50V" or part number "MKS0B041000F00KSSD"

**ALTERNATIVE: Requires careful lead bending**:

- **TME**: [WIMA MKS2-1U/63](https://www.tme.eu/en/details/mks2-1u_63/tht-film-capacitors/wima/mks2c041001f00kssd/) - 5mm pitch, bend to 2.5mm
- **Farnell**: [CA05627](https://cpc.farnell.com/wima/mks2-1uf-10-63v/capacitor-1uf-63v/dp/CA05627) - same part
- **Mouser/DigiKey**: Search "MKS2C041001F00KSSD" or "MKS2-1/63/10"

**Quantity**: Order 2 capacitors minimum (one VCF303 module), 4+ if building multiple units.

**Voltage Note**: VCF303 uses ±12V rails. Both 50V and 63V ratings have 4-5x safety margin (more than adequate).
