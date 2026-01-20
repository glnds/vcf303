# VCF303 Accent Circuit Troubleshooting Guide

## Problem

Accent trigger signal reaches AC TRIG input but filter behavior doesn't change.

## Quick Start - Most Likely Fix

**Based on TB-303 repair forum consensus:** Replace both **1µF tantalum capacitors** with **1µF film capacitors** (polyester/polypropylene).

**Why**: C13 (accent timing capacitor) is the most common TB-303 accent failure. Tantalum DC leakage increases with age, disrupting timing even when capacitance measures correctly. Film capacitors have zero DC leakage.

**See detailed parts list and ordering information**: [Accent Capacitor Upgrade Guide](../MODS/accent-capacitor-upgrade.md)

**If accent still fails after film cap replacement**, work through priorities 1-6 below.

## TB-303 Accent Circuit Operation

### Signal Flow

```text
AC TRIG input
    │
    ▼
CD4066 Analog Switch (IC12)
    │
    ├──► Envelope Shortening Circuit
    │         │
    │         ▼
    │    MEG Decay Switch (forces fast decay)
    │
    └──► Accent CV Path
              │
              ▼
         ACCENT Pot (100K)
              │
              ├──► Filter Frequency Path
              │         │
              │         ▼
              │    47K + Diode ──► 1µF Cap ──► 100K Mixer ──► VCF
              │
              └──► VCA Amplitude Path
                        │
                        ▼
                   47K + 0.033µF RC ──► VCA Control
```

### Key Mechanisms

1. **Envelope Shortening**: When accent trigger HIGH, ENV DECAY pot bypassed, envelope decays fast
2. **Filter Sweep**: Accent CV added to filter frequency via RC network (creates "acid" squelch)
3. **VCA Boost**: Accent CV boosts amplitude via separate RC path (makes notes louder)

## VCF303 Component Mapping

### Accent Path Components (BASE PCB)

| Function | TB-303 | VCF303 BOM Match |
|----------|--------|------------------|
| Accent Switch | IC12 CD4066 | CD4066BE (1x) |
| Accent Sweep Cap | C13 1µF | Tantalum 1µF 35v (2x) |
| VCA Smoothing | 0.033µF | Poly Film 0.033µF (3x) |
| Mixing Resistor | 100K | 100K Resistor (7x) |
| RC Series Resistor | 47K | 47K Resistor (1x) |
| Signal Diodes | 1N4148 | 1N4148 (6x) |
| Accent Transistors | Q35, Q37 (2SC536/945) | 2SC945P (14x) |

### Control Components (TOP PCB)

| Function | Component |
|----------|-----------|
| ACCENT + ENV MOD Pot | 50K Dual Lin |
| Signal Conditioning | TL082 Op-Amp |
| Control Transistor | 2SC945 (1x) |

## Failure Priority List

### Priority 1: CD4066 Analog Switch

**Why**: Central to accent gating. If switch doesn't close, accent signal never reaches filter.

**Test**:

- Measure resistance across switch pins when accent trigger is HIGH vs LOW
- Should show low resistance (~100Ω) when trigger HIGH
- Check pin 13 (Vdd) has +12V, pin 7 (Vss) has 0V

### Priority 2: Accent Path Diodes (1N4148)

**Why**: Rectify accent CV, if open or shorted, accent signal blocked/wrong polarity.

**Test**:

- Check forward voltage drop (should be ~0.6V)
- Check reverse blocking (should be open)
- Look for cracked or cold solder joints

### Priority 3: 1µF Tantalum Capacitors (C13 Equivalent) ⚠️ KNOWN FAILURE

**Why**: **Most common TB-303 accent failure**. C13 stores accent charge between triggers. Tantalum DC leakage increases with age, causing timing circuit failure even when capacitance measures correctly.

**Known Symptoms** (from TB-303 repair forums):

- Accent works briefly after power-on, then fails after 10-15 seconds
- Thermal issue - fails as component warms up
- DC leakage disrupts charging current (needs 10x leakage for proper operation)

**Test**:

- Measure capacitance (should be 0.8-1.2µF) - **NOTE: May measure OK but still be bad**
- Check ESR (should be less than 1Ω for tantalum)
- **Critical**: Measure DC leakage current at operating voltage
- **Best test**: Replace with film capacitor (polyester/polypropylene) - zero leakage

**Fix**: Replace both 1µF tantalums with film capacitors.

**See complete parts list with supplier links**: [Accent Capacitor Upgrade Guide](../MODS/accent-capacitor-upgrade.md)

**Quick recommendations**:

- WIMA MKS2 1µF/63V (polyester) - compact, affordable
- WIMA MKP10 1µF/250V (polypropylene) - best performance
- **Avoid**: New tantalum (same leakage issue can persist)

### Priority 4: 47K Resistor (Accent RC)

**Why**: Only ONE 47K in BOM - critical for accent RC network.

**Test**:

- Measure resistance (should be 47K ±5%)
- Check solder joints

### Priority 5: Accent-Related Transistors

**Why**: Q35/Q37 equivalents control accent CV processing.

**Test**:

- Without schematic, hard to identify which of 14x 2SC945P
- Look for transistors near CD4066 or accent pot traces
- Check hFE matching (should be similar to other 2SC945P on board)

### Priority 6: Solder Joints / PCB Traces

**Why**: Given "everything replaced" still failing, possible:

- Cold solder joint on accent trace
- Hairline crack in PCB trace
- Solder bridge shorting accent signal to ground

**Test**:

- Visual inspection under magnification
- Continuity test on accent-related traces
- Look for green corrosion or flux residue

## Troubleshooting Procedure

### Step 1: Verify Trigger Signal

1. Probe AC TRIG jack tip with oscilloscope
2. Send trigger pulse, confirm signal present (5V pulse expected)
3. If no signal: jack wiring issue

### Step 2: Trace Through CD4066

1. Identify CD4066 on BASE PCB
2. With trigger LOW: measure control pin (should be LOW)
3. With trigger HIGH: measure control pin (should be HIGH)
4. If control works but output doesn't switch: replace CD4066

### Step 3: Check Accent CV Path

1. Find 1µF tantalum near CD4066 (accent sweep cap)
2. Probe with oscilloscope during accent trigger
3. Should see voltage ramp up then decay
4. If no voltage change: problem between CD4066 and this cap

### Step 4: Verify Pot Connectivity

1. With accent trigger active, rotate ACCENT pot
2. Measure voltage at pot wiper (should vary with rotation)
3. If no change: trace from CD4066 to pot is broken

### Step 5: Check Filter Injection Point

1. Find filter frequency summing node (near filter transistor ladder)
2. Probe during accent, should see voltage addition
3. If accent CV present but filter doesn't respond: filter input issue

## Forum-Documented Issues

### TB-303 Accent Failures (Applicable to VCF303)

- **[ModWiggler: Roland TB-303 Issues](https://modwiggler.com/forum/viewtopic.php?t=139008)** - C13 capacitor thermal failure mode
- **[Gearspace: TB-303 Maintenance Thread](https://gearspace.com/board/electronic-music-instruments-and-electronic-music-production/1116801-tb-303-maintenance-repair-thread.html)** - Accent timing repairs
- **[electro-music.com: 303 Cloning](https://www.electro-music.com/forum/topic-10430.html)** - Accent sweep circuit challenges

### VCF303-Specific Reports

- **[ModWiggler: Din Sync VCF303 Help](https://modwiggler.com/forum/viewtopic.php?t=261360)** - Triggering and patching issues
- **[ModWiggler: VCF303 Build Thread](https://www.modwiggler.com/forum/viewtopic.php?t=219394)** - Build experiences
- **[ModWiggler: VCF303 Waveform Discussion](https://modwiggler.com/forum/viewtopic.php?t=60293&start=75)** - General issues and usage

### Common VCF303 User Issues

- Accent requires "really hot signal" to trigger
- VCO output fading (signal path problem)
- Resonance less extreme than expected
- Gate vs trigger confusion (use normal gate, not clock)

## References

- [x0x Envelope Mods](http://wiki.openmusiclabs.com/wiki/x0x-heart) - Q35, Q37, R46, R119, C13 details
- [Devil Fish TB-303 Analysis](https://www.firstpr.com.au/rwi/dfish/303-unique.html) - MEG and accent operation
- [TB-303 Service Notes](https://www.firstpr.com.au/rwi/dfish/) - Original Roland documentation
- VCF303 Build Manual - Component placement reference
- VCF303 User Manual - Accent behavior description
