# DIN Rail Ladder Logic Control System

## System Overview

The control system uses industrial-grade DIN rail mounted components operating at 24VDC to provide reliable shutdown sequencing and protection interlocks. This approach offers superior reliability, easy troubleshooting, and standard industrial components that are readily available.

## Control Panel Components

### DIN Rail Enclosure
- **Type**: NEMA 4X/IP66 rated enclosure
- **Size**: 16" × 12" × 8" minimum
- **Mounting**: Wall-mounted near operator position
- **Features**:
  - Lockable door with window
  - Internal DIN rails (35mm standard)
  - Terminal blocks for field wiring
  - Cooling vents or fan if needed

### Primary Components List

#### Time Delay Relays (3 required)
**Model**: Schneider Electric RE22R2AMR or equivalent
- **Type**: Multi-function time delay relay
- **Voltage**: 24VDC coil
- **Timing Range**: 0.1s to 100h
- **Function**: ON-delay (Timer On Delay)
- **Contacts**: 2 C/O (DPDT)
- **Mounting**: 22.5mm DIN rail
- **LED**: Status indicator

#### Control Relays (4 required)
**Model**: Phoenix Contact PLC-RSC-24DC/21 or equivalent
- **Type**: Relay module with LED
- **Voltage**: 24VDC coil
- **Contacts**: DPDT (2 C/O)
- **Current Rating**: 6A @ 250VAC
- **Mounting**: DIN rail
- **Features**: LED indicator, test button

#### Power Contactors (2 required)
**Model**: ABB AF09-30-10-13 or equivalent
- **Type**: 3-pole contactor
- **Coil**: 24VDC
- **Rating**: 25A @ 600VAC
- **Auxiliary**: 1NO + 1NC
- **Mounting**: DIN rail mount available

#### Circuit Breakers
**Model**: Schneider Electric C60H series
- **Main Power**: 10A, 2-pole, 24VDC
- **Control Circuits**: 2A, 1-pole, 24VDC (×4)
- **Type**: C-curve characteristic
- **Mounting**: DIN rail

#### Power Supply
**Model**: Phoenix Contact QUINT-PS/1AC/24DC/10
- **Input**: 120VAC (from inverter output)
- **Output**: 24VDC, 10A
- **Features**: Power boost, active PFC
- **Mounting**: DIN rail
- **Protection**: Short circuit, overload

#### Terminal Blocks
**Model**: Weidmüller WDU series
- **Power Terminals**: WDU 35 (35mm²)
- **Control Terminals**: WDU 2.5 (2.5mm²)
- **Ground Terminals**: WDU 2.5/PE (green/yellow)
- **End Plates**: WEW 35/2
- **Jumpers**: WQB series for common connections

## Control Logic Design

### Input Devices

#### Key Switch (KS1)
- **Type**: 3-position maintained
- **Positions**: OFF - RUN - START
- **Contacts**: 2NO + 2NC
- **Rating**: 10A @ 24VDC

#### Emergency Stop (ES1)
- **Type**: Push-button, twist reset
- **Contacts**: 2NC + 1NO
- **Color**: Red mushroom head
- **Mounting**: Panel mount, 22mm

#### Shutdown Sequencer Enable (SW1)
- **Type**: Toggle switch, 2-position
- **Function**: Enable/Bypass sequencer
- **Contacts**: SPDT

#### Sequencer Timing Adjust (POT1)
- **Type**: 10-turn potentiometer
- **Range**: 0-5 minutes adjustment
- **Mounting**: Panel mount with knob

### Control Logic Sequence

```mermaid
sequenceDiagram
    participant OP as Operator
    participant KS as Key Switch
    participant ES as E-Stop
    participant CR1 as Main Control
    participant CR2 as Engine Run
    participant TD as Timers
    participant OUT as Outputs
    
    Note over OP,OUT: System Startup
    OP->>KS: Turn to RUN
    KS->>ES: Check safety circuit
    ES->>CR1: Enable main control
    CR1->>CR2: Enable engine run
    CR2->>OUT: Start engine & inverter
    
    Note over OP,OUT: Normal Operation
    loop While Running
        CR2->>OUT: Maintain outputs
        OUT->>OUT: AC contactor ON
        OUT->>OUT: Inverter enabled
        OUT->>OUT: Engine running
    end
    
    Note over OP,OUT: Shutdown Sequence
    OP->>KS: Turn to OFF
    KS->>TD: Start sequencer
    TD->>TD: Wait 1 second
    TD->>OUT: Open AC contactor
    TD->>TD: Wait 2 more seconds
    TD->>OUT: Disable inverter
    TD->>TD: Wait 2 more seconds
    TD->>OUT: Stop engine
    
    Note over OP,OUT: Emergency Stop
    OP->>ES: Press E-Stop
    ES-->>CR1: Break all circuits
    CR1-->>CR2: Immediate stop
    CR2-->>OUT: All outputs OFF
```

### Timing Sequence Diagram

```mermaid
gantt
    title Shutdown Sequencer Timing
    dateFormat X
    axisFormat %s
    
    section Key Switch
    RUN State           :active, ks1, 0, 0
    OFF State           :crit, ks2, 0, 10
    
    section Timer TD1
    Inactive            :done, td1a, 0, 0
    Active              :active, td1b, 0, 10
    
    section AC Contactor
    ON (Connected)      :active, k1a, 0, 1
    OFF (Disconnected)  :done, k1b, 1, 10
    
    section Inverter
    Enabled             :active, cr3a, 0, 3
    Disabled            :done, cr3b, 3, 10
    
    section Engine
    Running             :active, eng1, 0, 5
    Stopping            :crit, eng2, 5, 10
```

## Status Indication Panel

### LED Indicators
All LEDs are 24VDC, 22mm panel mount

| LED Color | Function | Connected To |
|-----------|----------|--------------|
| Green | System Ready | CR1 (NO) |
| Green | Engine Running | CR2 (NO) |
| Yellow | Timer Active | TD1 (NO) |
| Green | Inverter Enabled | CR3 (NO) |
| Green | AC Output Active | K1 Auxiliary |
| Red | Fault/E-Stop | ES1 (NC inverted) |
| Blue | Manual Mode | SW1 (Bypass position) |

### Digital Sequencer Display
**Model**: Kübler Codix 923
- **Display**: 4-digit LED
- **Function**: Shows remaining shutdown time
- **Input**: From TD1 relay
- **Mounting**: Panel mount, 48×24mm

## Interlocks and Safety Features

### Interlocks
1. **Low Battery Voltage**
   - Signal from battery monitor
   - Prevents inverter start if voltage < 22V
   - Opens CR3 (Inverter Enable)

2. **Inverter Fault**
   - Signal from inverter alarm output
   - Opens K1 (AC Contactor)
   - Illuminates fault LED

3. **Over-Temperature**
   - Thermostats in battery compartment
   - Opens charging circuit if T > 50°C

4. **Ground Fault**
   - GFCI monitors on AC circuits
   - Opens relevant circuit breaker

### Safety Features
1. **Emergency Stop**
   - Hardwired to break all control circuits
   - Requires manual reset (twist)
   - Bypasses all timers

2. **Key Switch Lockout**
   - Removable key in OFF position
   - Prevents unauthorized operation

3. **Door Interlock**
   - Optional magnetic switch on panel door
   - Prevents operation with door open

## Wiring Specifications

### Internal Panel Wiring
- **Control Circuits**: 14 AWG stranded, 600V
- **Color Coding**:
  - 24VDC+: Red
  - 24VDC-: Black
  - AC Hot: Black
  - AC Neutral: White
  - Ground: Green/Yellow
- **Wire Markers**: Heat-shrink labels every 6"
- **Wire Duct**: Panduit G2X2LG6 or equivalent

### Field Wiring Terminals
| Terminal Block | Function | Wire Size |
|----------------|----------|-----------|
| TB1 (1-4) | 24VDC Power Input | 10 AWG |
| TB2 (1-3) | Engine Control | 14 AWG |
| TB3 (1-3) | Inverter Control | 14 AWG |
| TB4 (1-3) | AC Contactor | 12 AWG |
| TB5 (1-10) | Status Signals | 18 AWG |
| TB6 (1-3) | Emergency Stop | 14 AWG |

## Panel Layout

```mermaid
graph TB
    subgraph "DREDGE POWER CONTROL SYSTEM"
        subgraph "Circuit Protection Row"
            CB1[CB1<br/>10A]
            CB2[CB2<br/>2A]
            CB3[CB3<br/>2A]
            CB4[CB4<br/>2A]
            DISP[TIMER DISPLAY<br/>0:45]
        end
        
        subgraph "Timer Relay Row"
            TD1[TD1<br/>Master<br/>Timer]
            TD2[TD2<br/>AC Off<br/>T+1s]
            TD3[TD3<br/>Inv Off<br/>T+3s]
            TD4[TD4<br/>Engine<br/>Stop<br/>T+5s]
        end
        
        subgraph "Control Relay Row"
            CR1[CR1<br/>Main]
            CR2[CR2<br/>Engine]
            CR3[CR3<br/>Inverter]
            CR4[CR4<br/>Stop]
        end
        
        subgraph "Status Indicators"
            LED1[Ready LED]
            LED2[Run LED]
            LED3[Timer LED]
            LED4[AC Out LED]
            LED5[Fault LED]
            LED6[Inv LED]
            LED7[Manual LED]
        end
        
        subgraph "Control Switches"
            ESTOP[E-STOP<br/>Button]
            TMEN[Timer<br/>ON/OFF]
        end
        
        subgraph "Terminal Row"
            TB[TB1 - TB2 - TB3 - TB4 - TB5 - TB6]
        end
    end
    
    style TD1 fill:#ffff99
    style TD2 fill:#ffcc99
    style TD3 fill:#ffcc99
    style TD4 fill:#ff9999
    style ESTOP fill:#ff0000
    style LED1 fill:#99ff99
    style LED2 fill:#99ff99
    style LED3 fill:#ffff99
    style LED4 fill:#99ff99
    style LED5 fill:#ff9999
    style LED6 fill:#99ff99
    style LED7 fill:#9999ff
```

## Troubleshooting Guide

### Visual Diagnostics
Each relay and timer has LED indication:
- **Solid LED**: Component energized
- **Flashing LED**: Timer counting
- **No LED**: Component de-energized or no power

### Test Points
- **TP1-TP4**: 24VDC at each circuit breaker output
- **TP5-TP8**: Relay coil voltages
- **TP9-TP12**: Timer output contacts
- **TP13-TP16**: Field device connections

### Common Issues

| Problem | Check | Solution |
|---------|-------|----------|
| No control power | CB1 status, ES1 position | Reset breaker, check E-stop |
| Sequencer won't start | SW1 position, KS1 contacts | Enable sequencer switch |
| AC won't disconnect | TD2 operation, K1 coil | Check sequencer settings |
| Engine won't stop | TD4 operation, CR4 contacts | Verify solenoid connection |
| Immediate shutdown | SW1 in bypass mode | Switch to sequencer mode |

## Advantages of DIN Rail Design

1. **Reliability**: Industrial components rated for millions of operations
2. **Serviceability**: Standard components available worldwide
3. **Visibility**: LEDs show exact state of every relay and timer
4. **Modularity**: Easy to modify or expand
5. **Documentation**: Standard ladder logic understood by any electrician
6. **Testing**: Can manually operate each relay for diagnostics
7. **Durability**: Designed for industrial environment
8. **Cost**: Lower than PLC but more reliable than basic timer circuits

## Maintenance

### Daily
- Visual check of all LED indicators
- Verify sequencer display operation

### Monthly
- Test E-stop function
- Operate each relay manually using test buttons
- Check terminal connections for tightness

### Annual
- Clean contacts with contact cleaner
- Calibrate sequencer delays
- Replace any components showing wear
- Update documentation

## Component Cost Estimate

| Component | Qty | Unit Cost | Total |
|-----------|-----|-----------|-------|
| Enclosure 16×12×8 NEMA 4X | 1 | $200 | $200 |
| Time Delay Relay | 4 | $85 | $340 |
| Control Relay | 4 | $45 | $180 |
| Contactor 25A | 2 | $120 | $240 |
| Circuit Breakers | 5 | $35 | $175 |
| Power Supply 24V/10A | 1 | $180 | $180 |
| Terminal Blocks | 30 | $8 | $240 |
| Digital Timer Display | 1 | $150 | $150 |
| LED Indicators | 7 | $15 | $105 |
| Switches (Key, E-stop, Toggle) | 3 | $40 | $120 |
| DIN Rail, Wire, Misc | 1 | $200 | $200 |
| **Total Estimated** | | | **$2,130** |