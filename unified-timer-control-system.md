# Unified Industrial Shutdown Sequencer System

## Executive Summary

This document standardizes the shutdown sequencer control system using GRT8-M2 multi-function timer relays in a DIN rail configuration. The system provides reliable, sequential shutdown of generator, inverter, and AC loads to prevent back-EMF damage and ensure safe equipment operation.

## System Architecture

### Core Components
- **3× GRT8-M2 Timer Relays**: Sequential timing control
- **4× Interface Relays**: Signal isolation and multiplication  
- **2× Power Contactors**: AC load switching
- **1× Control Power Supply**: 24VDC system power
- **1× NEMA 4X Enclosure**: Environmental protection

### Control Philosophy
The system implements a deterministic shutdown sequence:
1. **T+0s**: Shutdown initiated by key switch
2. **T+1s**: AC loads disconnected from inverter
3. **T+3s**: Inverter receives shutdown command
4. **T+5s**: Engine stop solenoid activated
5. **T+10s**: System fully stopped

## Detailed Circuit Design

### Primary Control Circuit

```mermaid
graph TB
    subgraph "Power Distribution"
        24VDC[24VDC Bus] --> CB[CB-MAIN<br/>10A]
        CB --> ES[E-STOP<br/>NC]
        ES --> JB[Junction]
    end
    
    subgraph "Timer Modules"
        JB --> T1[GRT8-M2 #1<br/>AC Disconnect<br/>T+1s]
        JB --> T2[GRT8-M2 #2<br/>Inverter Off<br/>T+3s]
        JB --> T3[GRT8-M2 #3<br/>Engine Stop<br/>T+5s]
    end
    
    subgraph "Outputs"
        T1 --> O1[AC Contactor]
        T2 --> O2[Inverter Remote]
        T3 --> O3[Stop Solenoid]
    end
    
    style 24VDC fill:#ff9999
    style CB fill:#ffcc99
    style ES fill:#ff6666
    style T1 fill:#99ccff
    style T2 fill:#99ccff
    style T3 fill:#99ccff
```

### GRT8-M2 Timer Configuration

#### Timer 1: AC Load Disconnect
```yaml
Model: GRT8-M2
Function: A (On-Delay)
Timing: 1 second
Power: 24VDC via A1-A2
Trigger: Terminal S ← Key OFF
Output 1: 15-16-18 → AC Contactor
Output 2: 25-26-28 → Status LED
```

#### Timer 2: Inverter Shutdown
```yaml
Model: GRT8-M2
Function: A (On-Delay)
Timing: 3 seconds
Power: 24VDC via A1-A2
Trigger: Terminal S ← Key OFF
Output 1: 15-16-18 → Inverter Remote
Output 2: 25-26-28 → Status LED
```

#### Timer 3: Engine Stop
```yaml
Model: GRT8-M2  
Function: A (On-Delay)
Timing: 5 seconds
Power: 24VDC via A1-A2
Trigger: Terminal S ← Key OFF
Output 1: 15-16-18 → Stop Solenoid
Output 2: 25-26-28 → Status LED
```

## Connection Diagrams

### Input Wiring

```mermaid
graph LR
    subgraph "Key Switch"
        KSC[Key Switch<br/>Common] 
        KSO[Key Switch<br/>OFF]
        KSR[Key Switch<br/>RUN]
    end
    
    subgraph "Control Distribution"
        KSO --> STE[Sequencer Enable<br/>Switch]
        STE --> JB2[Junction Box]
        JB2 --> S1[GRT8-M2 #1<br/>Terminal S]
        JB2 --> S2[GRT8-M2 #2<br/>Terminal S]  
        JB2 --> S3[GRT8-M2 #3<br/>Terminal S]
        KSR --> MCR[Main Control<br/>Relay]
    end
    
    KSC --> GND[Ground]
    
    style KSO fill:#ffcc99
    style KSR fill:#99ff99
    style STE fill:#ccccff
```

### Output Wiring

```mermaid
graph LR
    subgraph "GRT8-M2 #1 - AC Disconnect"
        T1_15[Terminal 15<br/>COM] --> V1[24VDC+]
        T1_16[Terminal 16<br/>NC] --> ACC[AC Contactor<br/>Coil]
        ACC --> V1NEG[24VDC-]
        T1_18[Terminal 18<br/>NO] --> LED1[LED-1<br/>Yellow]
        LED1 --> V1NEG2[24VDC-]
    end
    
    subgraph "GRT8-M2 #2 - Inverter Shutdown"
        T2_15[Terminal 15<br/>COM] --> V2[24VDC+]
        T2_18[Terminal 18<br/>NO] --> IRO[Inverter<br/>Remote Off]
        IRO --> GND2[GND]
        T2_16[Terminal 16<br/>NC] --> LED2[Inverter<br/>Enable LED]
        LED2 --> V2NEG[24VDC-]
    end
    
    subgraph "GRT8-M2 #3 - Engine Stop"
        T3_15[Terminal 15<br/>COM] --> V3[24VDC+]
        T3_18[Terminal 18<br/>NO] --> ESR[Engine Stop<br/>Relay]
        ESR --> V3NEG[24VDC-]
        T3_16[Terminal 16<br/>NC] --> LED3[Engine Run<br/>LED]
        LED3 --> V3NEG2[24VDC-]
    end
    
    style T1_18 fill:#ffff99
    style T2_18 fill:#ffff99
    style T3_18 fill:#ff9999
```

## Control Panel Layout

```mermaid
graph TB
    subgraph "GENERATOR SHUTDOWN SEQUENCER"
        subgraph "Circuit Protection"
            CB1[CB-1<br/>10A]
            CB2[CB-2<br/>2A]
            CB3[CB-3<br/>2A]
            CB4[CB-4<br/>2A]
        end
        
        subgraph "Sequencer Modules"
            GRT1[GRT8-M2 #1<br/>AC DISC<br/>1s]
            GRT2[GRT8-M2 #2<br/>INV OFF<br/>3s]
            GRT3[GRT8-M2 #3<br/>ENG STOP<br/>5s]
        end
        
        subgraph "Status LEDs"
            PWR[PWR LED<br/>Green]
            RUN[RUN LED<br/>Green]
            TMR[SEQUENCER LED<br/>Yellow]
            ACO[AC OUT LED<br/>Green]
        end
        
        subgraph "Control Switches"
            ESTOP[E-STOP<br/>Red Button]
            SEQEN[SEQUENCER<br/>ENABLE<br/>ON/OFF]
        end
        
        subgraph "Terminals"
            TB[TB1-TB9<br/>Terminal Blocks]
        end
    end
    
    style GRT1 fill:#99ccff
    style GRT2 fill:#99ccff
    style GRT3 fill:#99ccff
    style ESTOP fill:#ff6666
    style PWR fill:#99ff99
    style RUN fill:#99ff99
    style TMR fill:#ffff99
    style ACO fill:#99ff99
```

## Operational Sequences

### Normal Shutdown Sequence

```mermaid
sequenceDiagram
    participant OP as Operator
    participant KS as Key Switch
    participant SEQ as Sequencer
    participant AC as AC Contactor
    participant INV as Inverter
    participant ENG as Engine
    
    OP->>KS: Turn to OFF
    KS->>SEQ: Trigger signal
    Note over SEQ: T=0s Start
    
    SEQ->>SEQ: Wait 1s
    SEQ->>AC: Open contactor
    Note over AC: AC loads disconnected
    
    SEQ->>SEQ: Wait 2s more
    SEQ->>INV: Send shutdown
    Note over INV: Inverter stops
    
    SEQ->>SEQ: Wait 2s more
    SEQ->>ENG: Activate stop solenoid
    Note over ENG: Engine stops
    
    Note over SEQ: T=10s Complete
```

### Emergency Shutdown

```mermaid
sequenceDiagram
    participant OP as Operator
    participant ES as E-Stop
    participant ALL as All Circuits
    participant ENG as Engine
    
    OP->>ES: Press button
    ES->>ALL: Break circuits
    ALL->>ENG: Immediate stop
    Note over ALL: No sequencing
    Note over ES: Manual reset required
```

### Bypass Mode Operation

```mermaid
flowchart LR
    A[Sequencer Enable<br/>OFF] --> B[Key OFF]
    B --> C[All Outputs<br/>Activate]
    C --> D[Immediate<br/>Shutdown]
    
    style A fill:#ffcc99
    style D fill:#ff9999
```

## Status Indication

### LED Status Matrix
| LED | Color | Function | Normal State |
|-----|-------|----------|--------------|
| PWR | Green | 24VDC Present | ON |
| RUN | Green | Engine Running | ON during operation |
| TIMER | Yellow | Timer Active | Flashing during countdown |
| AC OUT | Green | AC Power Active | ON with loads |
| T1 | Yellow | AC Disconnect Active | OFF→ON at T+1s |
| T2 | Yellow | Inverter Shutdown Active | OFF→ON at T+3s |
| T3 | Red | Engine Stop Active | OFF→ON at T+5s |

## Interlocks and Protection

### Primary Interlocks

```mermaid
graph LR
    subgraph "Interlock Conditions"
        LBV[Low Battery<br/>&lt;22V] --> IIS[Inhibit<br/>Inverter Start]
        HT[High Temp<br/>&gt;50°C] --> DC[Disable<br/>Charging]
        GF[Ground Fault<br/>Detection] --> GFCI[Trip GFCI<br/>Breaker]
        IF[Inverter<br/>Fault Signal] --> OAC[Open AC<br/>Contactor]
        DO[Door Open<br/>Optional] --> IS[Inhibit<br/>Start]
    end
    
    style LBV fill:#ff9999
    style HT fill:#ff9999
    style GF fill:#ff9999
    style IF fill:#ff9999
    style DO fill:#ffcc99
```

### Protection Features
- Reverse polarity protection on 24VDC input
- Surge suppression on relay contacts
- Fused circuits for overcurrent protection
- Isolated control and power circuits
- Fail-safe normally closed contacts

## Installation Guidelines

### Mounting Requirements
- Mount enclosure at operator eye level
- Maintain 6" clearance on all sides
- Use vibration dampeners if engine-mounted
- Ensure adequate ventilation
- Protect from direct water spray

### Wiring Best Practices
1. Use ferrule terminals on stranded wire
2. Label all wires at both ends
3. Separate AC and DC wiring paths
4. Use shielded cable for signals >10ft
5. Torque terminals to manufacturer specs

### Grounding Scheme

```mermaid
graph TD
    EG[Equipment Ground] --> EN[Enclosure]
    EG --> DR[DIN Rail]
    EG --> SD[Shield Drains]
    EG --> ISO[24VDC Common<br/>Isolated]
    
    style EG fill:#99ff99
    style ISO fill:#ffcc99
```

## Commissioning Procedure

### Pre-Power Checks
- [ ] Verify all connections per schematic
- [ ] Check wire gauge compliance
- [ ] Confirm proper grounding
- [ ] Test E-stop continuity
- [ ] Verify timer settings

### Power-Up Sequence
1. Apply 24VDC with engine OFF
2. Verify all power LEDs illuminate
3. Test each timer manually
4. Check relay contact operation
5. Verify emergency stop function

### Timing Validation
1. Set test timing (10s, 20s, 30s)
2. Trigger shutdown sequence
3. Record actual delays
4. Adjust rotary switches as needed
5. Document final settings

## Maintenance Schedule

### Daily Operations
- Visual inspection of LEDs
- Test E-stop function
- Check for unusual sounds/smells

### Monthly Service
- Test complete shutdown sequence
- Verify timing accuracy (±0.5s)
- Check terminal tightness
- Clean enclosure filters

### Annual Maintenance
- Replace control power supply filter
- Test all relay contacts
- Calibrate timing to specification
- Update documentation
- Replace any worn components

## Troubleshooting Matrix

| Symptom | Possible Cause | Diagnostic | Solution |
|---------|---------------|------------|----------|
| No timer activation | No trigger signal | Check terminal S voltage | Verify key switch wiring |
| Timer runs continuously | Function mode wrong | Check rotary switch | Set to Function A |
| Incorrect timing | Wrong time setting | Verify switch positions | Adjust multiplier switches |
| Relay doesn't switch | Bad output contact | Test with multimeter | Replace GRT8-M2 unit |
| LED not illuminating | LED failure | Test with meter | Replace indicator |
| Random shutdowns | Loose connection | Wiggle test | Tighten terminals |

## Spare Parts Inventory

### Critical Spares (Keep On-Site)
- 1× GRT8-M2 timer relay
- 2× Control relays
- 5× LED indicators
- 10× Fuses (various ratings)
- Terminal blocks

### Consumables
- Wire markers
- Ferrule terminals
- Cable ties
- Contact cleaner
- Thread locker

## Compliance and Standards

### Applicable Standards
- IEC 60947-5-1: Control circuit devices
- IEC 60529: IP66 enclosure rating
- UL 508A: Industrial control panels
- NFPA 79: Electrical standard for industrial machinery
- ISO 13849: Safety-related control systems

### Documentation Requirements
- Maintain as-built drawings
- Record all timing changes
- Log maintenance activities
- Document any modifications
- Keep test records

## Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2024-01 | Initial design with discrete timers | Engineering |
| 2.0 | 2024-02 | Updated to GRT8-M2 timers | Engineering |
| 2.1 | Current | Added unified documentation | System |

## Appendices

### A. GRT8-M2 Function Reference
- **A**: On-Delay (Power On)
- **B**: Interval (On/Off Delay)  
- **C**: Repeat Cycle (Starting Off)
- **D**: Repeat Cycle (Starting On)
- **E**: Off-Delay (Power On)
- **F**: Single Shot (Rising Edge)
- **G**: Single Shot Trailing Edge
- **H**: On/Off Delay
- **I**: Latching Relay
- **J**: Pulse Generator

### B. Terminal Assignments
```
TB1: 24VDC Power Input (1-4)
TB2: Engine Control (5-8)
TB3: Inverter Control (9-12)
TB4: AC Contactor (13-16)
TB5: Timer Triggers (17-20)
TB6: Status Outputs (21-24)
TB7: Alarm Inputs (25-28)
TB8: Spare (29-32)
```

### C. Wire Color Code
```
Red: 24VDC+
Black: 24VDC-
Blue: Control Signals
Yellow: Status Signals
Green/Yellow: Ground
White: Neutral (AC)
Brown: Line (AC)
Orange: Switched Power
```