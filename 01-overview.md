# Dredge Power System - Project Overview

## What is this project?

This project converts a dredge's unstable AC generator system to a reliable DC-to-AC inverter system. The dredge engine runs at variable speeds for operational needs, which currently causes power quality issues that have damaged equipment.

## The Problem

### Current Situation
- Dredge engine speed varies based on pumping requirements
- AC generator directly coupled to engine produces unstable power:
  - Voltage swings from <90 to >130VAC (should be steady 120V)
  - Frequency varies <45 to >70Hz (should be steady 60Hz)
- This has destroyed multiple air conditioning units
- Control systems experience random shutdowns

### Why It Matters
- Equipment damage costs (probably ~$5000 in AC units alone)
- Operator discomfort in hot and cold conditions
- Production delays from control system failures and operator discomfort
- No simple fix with current generator setup

## The Solution

### New System Design
Replace the AC generator with:
1. **High-output alternator** → Generates DC power at any engine speed
2. **Battery bank** → Stores energy and smooths power delivery  
3. **Inverter** → Converts DC to clean, stable 120VAC/60Hz
4. **Shutdown sequencer** → Prevents damage during engine shutdown

### Key Innovation: Sequential Shutdown
The sequencer prevents back-EMF damage that occurs when the inverter shuts off under high load or batteries disconnect. The controlled sequence:
- First: Stop engine (immediately)
- Then: Disconnect AC loads (+10 second) - prevents back-feeding from motors
- Then: Shut down inverter (+20 seconds) - controlled power-down
- Optionally: Cancel shutdown upon rapid restart (within 10 seconds of engine stop event)

## Implementation Approach

### Cost-Effective Solution (GRT8-M2 Timers)
- Cost: ~$1,500 for control panel
- Uses proven timer relay modules
- Simple to operate and repair
- Recommended approach due to reliability and maintainability
- Standard components readily available

## Project Benefits

### Immediate
- Stable power regardless of engine speed
- No more equipment damage
- Reliable control system operation

### Long-term
- Expandable for additional loads
- Battery backup during idle
- Reduced maintenance costs
- Better monitoring capabilities

## System Capacity

### Power Available
- Generation: 4000-6000W depending on engine RPM
- Storage: 200-300Ah battery bank
- Output: 3000W continuous, 4000W surge

### Loads Supported
- Control system: 1200W continuous
- Air conditioner: 2160W maximum
- Future expansion: ~600W headroom

## Cost Summary

### Total Investment
- Power system (alternator, batteries, inverter): ~$4,050
- Control panel (GRT8-M2 option): ~$1,500
- **Total: ~$5,550**

### Payback
- Prevents ~$5000 in annual equipment damage
- Reduces downtime losses
- System pays for itself in first year

## Next Steps

1. **Review system design** (Document 02)
2. **Understand timer implementation** (Document 03)
3. **Verify component specifications** (Document 04)
4. **Plan installation** (Document 05)
5. **Configure GRT8-M2 timer system** (Document 06)

## Key Safety Features

### Planned Shutdown Protection
When the operator turns the key OFF, the sequencer automatically disconnects AC loads before shutting down the inverter, preventing back-EMF damage from high-inertia loads like air conditioning compressors.

### Unplanned Engine Stop (Out of Fuel)
If the engine stops unexpectedly with the key still ON:
- AC system continues running on battery power
- Victron monitoring shows remaining runtime
- Operator can turn key OFF for normal shutdown sequence
- Or wait for low-battery cutoff (monitored by Victron)

### Restart Protection
If operator cycles key OFF→ON quickly to restart:
- Engine running detection prevents false shutdown
- Victron Orion XS DC-DC charger provides engine detection
- Monitors input voltage to detect alternator activity
- Clean signal prevents shutdown during restart attempts

## Questions This Documentation Answers

- How does the new system work? → See document 02
- How do the timers work? → See document 03
- What components do I need? → See document 04
- How do I install it? → See document 05
- How do I wire the GRT8-M2 timers? → See document 06

## For Operators

You only need to know:
- **Normal operation**: Turn key to RUN, system works automatically
- **Shutdown**: Turn key to OFF, wait 10 seconds for automatic sequence
- **Emergency**: Hit red E-STOP button for immediate shutdown
- **Monitoring**: Check charge meter - should show positive during operation

## For Maintenance

The system is designed for minimal maintenance:
- Monthly: Test shutdown sequence
- Quarterly: Check belt tension
- Annually: Test batteries
- As needed: Replace fuses if tripped

This is industrial equipment built to last 10+ years with proper care.