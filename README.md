# Dredge Electrical Power System Documentation

## Quick Overview

This repository contains the complete technical documentation for converting a dredge's unstable AC generator system to a reliable DC-to-AC inverter system. The variable-speed engine operation that's essential for dredging has been destroying equipment with unstable power. This solution provides stable 120VAC/60Hz power regardless of engine RPM.

**Key Features:**
- ⚡ Stable power output independent of engine speed
- 🔋 Battery backup for unplanned engine stops
- 🔄 Sequential shutdown to prevent back-EMF damage
- 🎮 Simple timer-based control system
- 📡 Future-ready for remote monitoring

## Documentation Guide

Read these documents in order for the complete system understanding:

### 📘 Core Documentation

1. **[System Overview](01-overview.md)**  
   *Start here* - Problem statement, solution summary, and project benefits

2. **[System Design](02-system-design.md)**  
   Complete architecture, control logic, and state machine diagrams

3. **[Timer Implementation](03-timer-implementations.md)**  
   GRT8-M2 timer configuration and troubleshooting guide

4. **[Component Specifications](04-components-specifications.md)**  
   Complete bill of materials with pricing and alternatives

5. **[Installation Guide](05-installation-guide.md)**  
   Step-by-step installation and commissioning procedures

6. **[Wiring Diagrams](06-grt8-m2-wiring.md)**  
   Detailed wiring connections and terminal assignments

### 🖼️ Visual References

- **[GRT8-M2 Timer Module](grt8-m2-timer.jpg)** - Physical timer appearance
- **[Main AC Contactor](main-contactor.jpg)** - Load switching contactor
- **[Contactor Schematic](contactor-schematic.jpg)** - Terminal identification
- **[Wiring Examples](grt8-wiring-examples.jpg)** - Timer connection patterns

## System Specifications

| Parameter | Value |
|-----------|-------|
| **Input Power** | 24VDC from 250A alternator |
| **Output Power** | 120VAC, 60Hz, 3000W continuous |
| **Battery Bank** | 24V, 200-300Ah AGM |
| **Shutdown Sequence** | 30 seconds total |
| **Cost** | ~$5,862 complete system |

## Key Components

- **Power Generation**: Prestolite Leece-Neville 24V/250A alternator
- **Energy Storage**: 2× AGM batteries in series (24V system)
- **Power Conversion**: Victron Phoenix 24/3000 inverter
- **Battery Management**: Victron Orion XS 24/24 DC-DC charger
- **Control System**: GRT8-M2 timer relays with 10/20 second delays
- **Monitoring**: Victron BMV-712 battery monitor

## Safety Features

- 🛑 Emergency stop button bypasses all sequencing
- ⏱️ Sequential shutdown prevents equipment damage
- 🔄 Automatic restart detection cancels shutdown
- 📊 Battery monitoring prevents deep discharge
- 🌡️ Temperature protection for batteries and inverter

## Future Expansion

The system is designed with Victron equipment to enable future telematics:
- Remote monitoring via VRM portal
- Fleet management capabilities
- Production metrics tracking
- Predictive maintenance alerts
- Cloud-based data analytics

Add Cerbo GX + GX IO-Extender 150 + 4G modem (~$640) when remote monitoring is needed.

## Repository Structure

```
├── 01-overview.md           # Project introduction
├── 02-system-design.md      # Technical architecture
├── 03-timer-implementations.md # Timer configuration
├── 04-components-specifications.md # Parts list
├── 05-installation-guide.md # Installation procedures
├── 06-grt8-m2-wiring.md     # Wiring details
├── *.jpg                    # Reference images
└── original/                # Archive of original documentation
```

## License

This documentation is provided as-is for educational and reference purposes. Always consult with qualified electrical professionals for implementation.

## Contributing

Issues and suggestions welcome via GitHub issues.

---
*Last updated: November 2024*