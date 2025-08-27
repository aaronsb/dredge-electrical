# Installation & Commissioning Guide

## Pre-Installation Planning

### Required Tools
- Digital multimeter
- Wire strippers/crimpers
- Ferrule crimping tool
- Torque screwdriver (5-20 in-lb)
- Label maker
- Basic hand tools

### Materials Checklist
- [ ] All components per BOM
- [ ] Wire: 14 AWG (control), 2/0 AWG (DC power)
- [ ] Ferrule terminals
- [ ] Cable ties and mounts
- [ ] Wire labels
- [ ] Thread locker

## Mechanical Installation

### Alternator Mounting
1. Verify engine mounting brackets can handle 250A alternator weight (~40 lbs)
2. Install alternator with proper belt alignment
3. Initial belt tension: 1/2" deflection at center span
4. Use dual V-belts for reliability
5. Check pulley ratio for proper alternator RPM

### Battery Installation
1. Mount house batteries in ventilated compartment
2. Use battery boxes with secure hold-downs
3. Install batteries within 10ft of inverter (minimize voltage drop)
4. Isolate from engine vibration with rubber mounts
5. Ensure access for maintenance

### Control Panel Mounting
1. Mount at operator eye level (5-6ft)
2. Minimum 6" clearance all sides
3. Away from heat sources
4. Protected from water spray
5. Accessible emergency stop location

## Electrical Installation

### DC Power Wiring

#### Main Power Connections
```
Alternator B+ → Fuse (300A) → House Battery +
Alternator B- → House Battery -
House Battery + → Inverter DC Input +
House Battery - → Inverter DC Input -
```

#### Wire Sizing & Color Code
**High Current DC (>50A)**
- Alternator to battery: 2/0 AWG RED (+) / BLACK (-)
- Battery to inverter: 2/0 AWG RED (+) / BLACK (-)
- Longer runs: Calculate 3% max voltage drop

**Control Power (24VDC)**
- Circuit distribution: 14 AWG RED (+) / BLACK (-)
- Timer power: 16 AWG RED (+) / BLACK (-)
- Signal wiring: 18 AWG per color code

### Control Panel Wiring

#### Power Distribution
```
24VDC Input → CB-Main (10A) → E-Stop → Distribution Bus
Distribution Bus → Individual circuit breakers → Components
```

#### Timer Connections (GRT8-M2)
```
Each Timer:
A1 → 24VDC+ (fused)
A2 → 24VDC-
S → Key switch OFF position
15 → 24VDC+ (output common)
16 → NC status LED
18 → NO control output
```

#### Control Outputs
```
Timer 1 (T+1s) → CR1 → AC Contactor coil
Timer 2 (T+3s) → CR2 → Inverter remote off
Timer 3 (T+5s) → CR3 → Engine stop solenoid
```

#### Contactor Terminal Reference
![Contactor Schematic](contactor-schematic.jpg)

The contactor schematic above shows the terminal layout for the main AC load contactor. Main power connects to 1L1, 2L2, 5L3 (top) with outputs on 2T1, 4T2, 6T3 (bottom). Control coil connects to A1-A2, with auxiliary contacts on 13-14 (NO) and 21-22 (NC).

### Grounding System
1. Equipment ground to enclosure
2. DIN rail to enclosure ground
3. Shield drains to single ground point
4. 24VDC common isolated from chassis
5. Engine block to battery negative

## System Connections Diagram

```
         [Key Switch]
              |
              ├── RUN → Normal operation circuits
              |
              └── OFF → Sequencer trigger
                   |
                   ├── Timer 1 (1s) → AC Disconnect
                   ├── Timer 2 (3s) → Inverter Off
                   └── Timer 3 (5s) → Engine Stop

[E-Stop] → Breaks all control power (immediate shutdown)
```

## Wire Routing Best Practices

### Separation Requirements
- AC and DC in separate conduits
- Control signals away from power
- Minimum 2" separation between voltage classes
- Shield analog signals

### Cable Management
```
Top Entry:    AC power cables
Left Side:    DC power cables
Right Side:   Control signals
Bottom Entry: Field devices
```

## Commissioning Procedure

### Pre-Power Checks
1. **Visual Inspection**
   - [ ] All connections tight
   - [ ] Correct wire colors/labels
   - [ ] No stray wire strands
   - [ ] Proper ferrule installation

2. **Continuity Tests**
   - [ ] Ground continuity (< 1Ω)
   - [ ] E-stop breaks circuit
   - [ ] No shorts to ground
   - [ ] Correct timer connections

3. **Insulation Test**
   - [ ] Control circuits to ground (> 1MΩ)
   - [ ] Between voltage classes

### Initial Power-Up

#### Step 1: Control Power Only
1. Disconnect loads (inverter, engine)
2. Apply 24VDC control power
3. Verify all power LEDs
4. Check voltage at each component
5. Test E-stop function

#### Step 2: Timer Testing
1. Set test times (10s, 20s, 30s for faster testing)
2. Trigger sequence with key switch
3. Time each stage with stopwatch
4. Verify relay operations
5. Check LED indications

#### Step 3: Load Connection
1. Connect AC contactor (no AC power yet)
2. Connect inverter control
3. Connect engine stop circuit
4. Test sequence without AC power
5. Verify all outputs switch correctly

### Full System Test

#### With Engine Running
1. Start engine normally
2. Let system stabilize
3. Verify alternator charging
4. Check inverter operation
5. Apply AC loads

#### Shutdown Test
1. Enable sequencer
2. Turn key to OFF
3. Observe sequence:
   - 1s: AC loads drop
   - 3s: Inverter stops
   - 5s: Engine stops
4. Time complete shutdown (< 10s)

## Final Setup

### Timer Adjustments
1. Return timers to operational settings:
   - Timer 1: 1 second
   - Timer 2: 3 seconds
   - Timer 3: 5 seconds
2. Document final settings
3. Lock adjustment covers

### Documentation
- [ ] As-built wiring diagram
- [ ] Timer settings record
- [ ] Test results log
- [ ] Component serial numbers
- [ ] Commissioning date/technician

## Troubleshooting Quick Reference

| Symptom | Check First | Likely Cause |
|---------|-------------|--------------|
| No sequencer activation | Key switch wiring | Open circuit to timer S terminals |
| Timers run but no output | Output wiring | Check terminals 15-18 |
| Immediate shutdown | E-stop | E-stop pressed or wiring fault |
| Incorrect sequence | Timer settings | Verify each timer's delay |
| Inverter won't shut down | Control relay | CR2 not switching |
| Engine won't stop | Stop solenoid | Check wiring and solenoid |

## Safety Verification

### Final Safety Checks
- [ ] E-stop accessible and functional
- [ ] All circuits properly fused
- [ ] Warning labels installed
- [ ] Covers and guards in place
- [ ] Lockout/tagout points marked

### Operator Training Required
- Normal startup procedure
- Shutdown sequence operation
- Emergency stop usage
- Bypass mode (if equipped)
- Basic troubleshooting

## Maintenance Access
- Front panel opens fully
- Components accessible from front
- Terminal labels visible
- Test points marked
- Spare fuses stored inside

## Sign-Off
- [ ] Installation complete
- [ ] Testing successful
- [ ] Documentation provided
- [ ] Operator trained
- [ ] Warranty registered