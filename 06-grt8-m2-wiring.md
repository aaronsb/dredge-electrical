# GRT8-M2 Timer Implementation Wiring Guide

![GRT8-M2 Timer Module](grt8-m2-timer.jpg)

## Quick Reference - GRT8-M2 Connections

### Terminal Layout
```
Top Row:    [A1] [A2] [S]  [15] [16] [18]
Bottom Row: [B1] [B2] [Y]  [25] [26] [28]

A1-A2: Power supply (24VDC)
S: Start trigger input
15-16-18: Relay output 1 (COM-NC-NO)
25-26-28: Relay output 2 (COM-NC-NO)
```

## Sequencer Wiring Connections

### Timer 1 - AC Load Disconnect (10 second delay)
```
A1 ← 24VDC+ (from CB2)
A2 ← 24VDC-
S  ← Engine run signal loss (from Orion XS)
15 ← 24VDC+ (output common)
16 ← LED1-Yellow "AC Disconnecting"
18 ← CR1 coil (AC contactor control)
```

### Timer 2 - Inverter Shutdown (20 second delay)
```
A1 ← 24VDC+ (from CB3)
A2 ← 24VDC-
S  ← Engine run signal loss (from Orion XS)
15 ← 24VDC+ (output common)
16 ← LED2-Green "Inverter On"
18 ← CR2 coil (inverter remote)
```

### Timer 3 - Spare/Future (configurable delay)
```
A1 ← 24VDC+ (from CB4)
A2 ← 24VDC-
S  ← Key switch OFF position
15 ← 24VDC+ (output common)
16 ← LED3-Green "Engine Run"
18 ← CR3 coil (stop solenoid)
```

## DIP Switch Settings

### Function A (On-Delay) Configuration
```
Switch:  1 2 3 4 5 6 7 8
Setting: 0 0 0 1 x x x x

Switches 1-4: Function select (0001 = Function A)
Switches 5-8: Time scale multiplier
```

### Time Scale Settings
```
For 10 seconds: Set to ×10 scale, dial to 1
For 20 seconds: Set to ×10 scale, dial to 2
For future use: Configurable as needed
```

## Engine Running Detection Circuit

### Using Victron Orion XS
```
Alternator Output → Orion XS Input
Orion XS Engine Detection Signal → CR4 (Engine Run Relay)
CR4 Contact → Timer Inhibit Circuit

When engine running:
- Orion XS detects voltage >26.6V (24V system)
- Provides engine run signal
- CR4 energizes
- Blocks shutdown sequence if key cycles OFF→ON
```

### Alternative: Voltage Sensing Relay
```
Alternator Field or B+ → Voltage Sensing Relay (26V setpoint)
Relay Contact → CR4 (Engine Run Relay)
CR4 → Timer Inhibit Circuit
```

## Control Panel Terminal Block Layout

```
TB1: 24VDC Power Input
1 - 24VDC+ from power supply
2 - 24VDC- from power supply
3 - Chassis ground
4 - Spare

TB2: Timer Power Distribution
5 - 24VDC+ to Timer 1 (A1)
6 - 24VDC+ to Timer 2 (A1)
7 - 24VDC+ to Timer 3 (A1)
8 - Common 24VDC-

TB3: Trigger Signals
9  - Key switch common
10 - Key OFF position
11 - To all timer S terminals
12 - Sequencer enable switch

TB4: Timer Outputs
13 - Timer 1 output (Terminal 18)
14 - Timer 2 output (Terminal 18)
15 - Timer 3 output (Terminal 18)
16 - Spare

TB5: Control Relay Coils
17 - CR1 (AC contactor control)
18 - CR2 (Inverter control)
19 - CR3 (Engine stop)
20 - Common return

TB6: Field Connections
21 - To AC contactor coil
22 - To inverter remote off
23 - To engine stop solenoid
24 - Common return
```

## Wire Color Code & Voltage Identification

### DC Power Wiring
- **🔴 Red**: 24VDC+ (Primary power)
- **⚫ Black**: 24VDC- (DC common)
- **🟢 Green/Yellow**: Equipment ground

### Control Signals
- **🔵 Blue**: Timer trigger signals (engine run detection)
- **🟡 Yellow**: Timer outputs to relays
- **🟠 Orange**: Control relay coil connections
- **⚪ White**: Status/monitoring signals

### Visual Indicators
- **Solid lines**: Power carrying conductors
- **Dashed lines**: Signal/control wiring
- **Double lines**: High current paths (>10A)

## LED Status Connections

```
Timer 1, Terminal 16 → LED1 → GND
(Yellow LED - flashes during 1s countdown)

Timer 2, Terminal 16 → LED2 → GND
(Green LED - ON when inverter enabled)

Timer 3, Terminal 16 → LED3 → GND
(Green LED - ON when engine running)
```

## Testing Points

### Voltage Measurements
```
TP1: 24VDC supply (24V ±1V)
TP2: Timer 1 trigger (0V idle, 24V when triggered)
TP3: Timer 1 output (0V idle, 24V after delay)
TP4: AC contactor coil voltage
TP5: Inverter control signal
TP6: Engine stop signal
```

## Common Wiring Mistakes

1. **Reversed trigger polarity**: S terminal needs positive signal
2. **Wrong output terminal**: Use 18 (NO) not 16 (NC)
3. **Missing common on 15**: Terminal 15 needs 24VDC+
4. **Parallel trigger without diodes**: Use diodes if multiple triggers

## Spare Timer Configuration

### Timer 4 - Spare/Future Use
```
A1 ← 24VDC+ (switched)
A2 ← 24VDC-
S  ← Available for future trigger
15 ← 24VDC+ 
16 ← Available
18 ← Available
```

Set to Function I (disabled) until needed.

## Wiring Examples Reference

![GRT8 Wiring Examples](grt8-wiring-examples.jpg)

The diagram above shows wiring examples for both GRT8-M1 (single output) and GRT8-M2 (dual output) models. Our implementation uses the GRT8-M2 configuration.