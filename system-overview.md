# Dredge Electrical Power System Redesign

## System Overview

This document outlines the conversion from a variable-output AC generator system to a stable DC-to-AC inverter system for a dredge with varying engine RPM.

## Problem Statement
- **Current Issue**: Variable engine RPM (tied to dredge operations) causes AC generator output to fluctuate in both voltage and frequency
- **Damage History**: Multiple air conditioning units damaged due to unstable power
- **Load Requirements**: 
  - Control system: ~10A @ 120VAC (1200W)
  - Air conditioner: 18A @ 120VAC max (2160W)
  - Total maximum load: ~28A @ 120VAC (3360W)

## Proposed Solution

### Core Components

#### 1. High-Output Alternator
- **Model**: Prestolite Leece-Neville 24V, 250A
- **Output Capacity**: 6000W maximum (24V × 250A)
- **Efficiency**: ~65-75% at typical operating speeds
- **Net Available Power**: ~4000-4500W continuous

#### 2. Battery Banks

##### House Battery Bank
- **Configuration**: 2 × Large AGM batteries in series (24V)
- **Recommended Capacity**: 200-300Ah @ 24V
- **Purpose**: Power storage for inverter system
- **Location**: Isolated from engine vibration

##### Engine Battery Bank  
- **Configuration**: Existing 24V system
- **Purpose**: Engine starting and controls
- **Capacity**: Existing (typically 100-150Ah)

#### 3. Power Inverter
- **Rating**: 3000W continuous, 4000W surge
- **Input**: 24VDC
- **Output**: 120VAC, 60Hz pure sine wave
- **Efficiency**: ~90-93%

#### 4. Battery Management
- **Combiner**: Selectable battery combiner/isolator
- **Type**: Voltage-sensitive relay (VSR) or manual switch
- **Purpose**: Emergency parallel connection of banks

### System Architecture

```
Engine → Alternator → House Battery Bank → Inverter → 120VAC Loads
                           ↑
                    Battery Combiner
                           ↑
                   Engine Battery Bank
```

## Operating Modes

### Normal Operation
1. Engine runs at variable RPM for dredging operations
2. Alternator charges house battery bank
3. Inverter provides stable 120VAC/60Hz output
4. Net positive charge maintained on batteries

### Low Idle Condition
- Alternator output reduced
- House bank supplements power deficit
- Monitor shows negative charge rate
- Operator should increase RPM if extended

### Emergency Mode
- Battery banks combined via selector switch
- Provides additional capacity/redundancy
- Use only when one bank is depleted

## Control System

### Shutdown Sequence (Automated Sequencer)
1. **T+0**: Operator initiates shutdown
2. **T+1s**: Deactivate inverter output contactors
3. **T+3s**: Shut down inverter
4. **T+5s**: Engine shutdown command
5. **T+10s**: Engine stops (alternator output ceases)

### Safety Features
- Emergency stop button (E-stop)
- Over-current protection on all circuits
- Battery disconnect switches
- Reverse polarity protection
- Low voltage cutoff

### Monitoring
- Digital volt/amp meter for house system
- Charge rate indicator (positive/negative)
- Battery voltage display
- Inverter status indicators

## Load Calculations

### Power Budget
```
Component          | Current | Power  | Daily Usage
------------------|---------|--------|------------
Control System    | 10A     | 1200W  | Continuous
Air Conditioner   | 18A     | 2160W  | 50% duty
Margin (20%)      | 5.6A    | 672W   | Safety
------------------|---------|--------|------------
Total Maximum     | 33.6A   | 4032W  |
```

### Alternator Output vs Engine Speed
```
Engine RPM | Alt RPM | Output (A) | Power (W)
-----------|---------|------------|----------
800        | 2400    | 150        | 3600
1200       | 3600    | 200        | 4800
1800       | 5400    | 250        | 6000
```

## Installation Notes

### Mechanical
- Alternator mounting brackets must handle high torque
- Use proper belt tensioning (critical for high output)
- Consider dual belt system for reliability
- Vibration isolation for battery mounting

### Electrical
- Use 2/0 AWG cable for main DC power runs
- Fuse alternator output at 300A (catastrophic protection)
- Circuit breakers for each load circuit
- Proper grounding of all components

### Thermal Management
- Alternator requires adequate cooling airflow
- Inverter needs ventilation space
- Battery compartment ventilation required
- Monitor component temperatures during commissioning

## Advantages Over Current System

1. **Stable Power Output**: Constant 120VAC/60Hz regardless of engine speed
2. **Equipment Protection**: No more frequency/voltage variations
3. **Battery Buffer**: Smooths power delivery, handles surge loads
4. **Future Expansion**: Capacity for additional loads
5. **Monitoring**: Better visibility of system status
6. **Reliability**: Alternators more robust than AC generators for variable speed

## Maintenance Requirements

### Regular (Weekly)
- Check battery water levels (if not sealed AGM)
- Verify belt tension
- Monitor charge rates

### Periodic (Monthly)
- Clean battery terminals
- Test emergency stop
- Verify shutdown sequence timing
- Check all electrical connections

### Annual
- Load test batteries
- Replace belts preventively
- Service alternator bearings
- Calibrate monitoring equipment