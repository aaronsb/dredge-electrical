# GRT8-M2 Timer Implementation Guide

## Overview

The GRT8-M2 multi-function timer relay provides a cost-effective and reliable solution for the shutdown sequencer. With 10 programmable functions and simple DIP switch configuration, it offers the perfect balance of flexibility and simplicity.

## Key Specifications
- **Model**: GRT8-M2
- **Functions**: 10 programmable modes
- **Time Range**: 0.1s to 100h
- **Contacts**: 2 C/O (8A rated)
- **Power**: 12-240V AC/DC
- **Width**: 17.5mm DIN rail mount
- **Price**: ~$58 each

## Implementation Details

### Configuration for Shutdown Sequence
```
Timer 1 (AC Disconnect):
- Function: A (On-Delay)
- Time: 10 seconds
- Trigger: Engine run signal loss (from Orion XS)
- Output: Terminal 18 (NO) → AC contactor

Timer 2 (Inverter Off):
- Function: A (On-Delay)  
- Time: 20 seconds
- Trigger: Engine run signal loss (from Orion XS)
- Output: Terminal 18 (NO) → Inverter remote

Timer 3 (Spare):
- Available for future use
- Can be configured for alarms or additional control
```

### Wiring Connections
```
Power (all units):
A1 → 24VDC+
A2 → 24VDC-

Trigger (all units):
S → Key switch OFF position (common trigger)

Outputs:
15 → 24VDC+ (common)
16 → NC contact (status LEDs)
18 → NO contact (control outputs)
```

### Function Settings via DIP Switches
- S1-S4: Function select (set to 0001 for Function A)
- S5-S8: Time multiplier setting
- Rotate dial for fine adjustment

## Component Layout
```
DIN Rail 1: Power Distribution
[CB-Main][CB1][CB2][CB3][PS1]

DIN Rail 2: Timers
[GRT8-M2 #1][GRT8-M2 #2][GRT8-M2 #3][Spare]

DIN Rail 3: Relays & Contactors
[CR1][CR2][CR3][CR4][K1][K2]
```

## System Cost Summary
```
GRT8-M2 Timers (3 active + 1 spare): 4×$58 = $232
Control relays (4×$35):                      $140
Contactors (2×$95):                          $190
Enclosure/hardware:                          $400
Total Control Panel:                         $962
```

## Testing Procedures

### Initial Setup Test
1. Apply 24VDC power (engine OFF)
2. Verify all timer power LEDs
3. Manually trigger each timer with test button
4. Measure output contact switching
5. Verify timing with stopwatch

### Sequence Test
1. Start engine normally
2. Turn key to OFF (engine stops)
3. Monitor outputs:
   - T+10s: AC contactor opens
   - T+20s: Inverter shutdown signal
4. Verify complete shutdown by T+30s
5. Test restart cancel: Turn key ON within 10s

### Timing Adjustment
- Use time scale selector (×0.1, ×1, ×10)
- Fine tune with rotary dial
- Test and verify actual timing
- For our application: ×10 scale with dial at 1.0 and 2.0

## Troubleshooting Guide

| Problem | Check | Solution |
|---------|-------|----------|
| Timer doesn't start | Engine run signal from Orion XS | Verify signal loss detection |
| Wrong timing | DIP switches | Check function and scale setting |
| No output | Terminal 15-18 | Test with multimeter |
| Continuous run | Function mode | Should be Function A |
| Restart not canceling | Engine detect circuit | Check Orion XS signal |
