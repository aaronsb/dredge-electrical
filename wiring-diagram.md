# Wiring Diagrams

## Main Power Distribution Diagram

```
                              ENGINE COMPARTMENT
    ┌─────────────────────────────────────────────────────────────────┐
    │                                                                   │
    │  [ENGINE]──[Drive Belt]──[ALTERNATOR 24V/250A]                  │
    │                              │                                   │
    │                              ├─[300A Fuse]──[2/0 AWG]──┐        │
    │                              │                           │        │
    │  [Starter]──[4/0]──[Engine Battery Bank 24V]           │        │
    │                      (2×12V Series)                     │        │
    │                              │                           │        │
    └──────────────────────────────┼───────────────────────────┼───────┘
                                   │                           │
                            [Combiner Ground]            [Positive Bus]
                                   │                           │
                    ┌──────────────┼───────────────────────────┼────────┐
                    │              │                           │        │
                    │     [Battery Combiner/ACR]               │        │
                    │      ┌────────────────┐                  │        │
                    │      │ Manual Override│                  │        │
                    │      └────────────────┘                  │        │
                    │              │                           │        │
                    │              ├───────────────────────────┤        │
                    │              │                           │        │
                    │     [House Battery Bank 24V]             │        │
                    │      (2×12V AGM Series)                  │        │
                    │              │                           │        │
                    │      [400A Main Fuse]                    │        │
                    │              │                           │        │
                    │      [DC Disconnect Switch]              │        │
                    │              │                           │        │
                    │      [Battery Monitor Shunt]             │        │
                    │              │                           │        │
                    │              └───[2/0 AWG]───┐           │        │
                    │                               │           │        │
                    │                        ELECTRICAL PANEL   │        │
                    │                               │           │        │
                    │      ┌────────────────────────┼───────────┼────┐  │
                    │      │                        │           │    │  │
                    │      │   [200A CB]────[INVERTER 24V/3000W]    │  │
                    │      │                        │                │  │
                    │      │                 [120VAC Output]         │  │
                    │      │                        │                │  │
                    │      │              [Main AC Contactor]        │  │
                    │      │                        │                │  │
                    │      │         ┌──────────────┼────────────┐   │  │
                    │      │         │              │            │   │  │
                    │      │    [30A Breaker]  [20A Breaker]    │   │  │
                    │      │         │              │            │   │  │
                    │      │   [Control System] [A/C Unit]       │   │  │
                    │      │      120V/10A      120V/18A        │   │  │
                    │      │                                     │   │  │
                    │      └─────────────────────────────────────┘   │  │
                    │                                                │  │
                    └────────────────────────────────────────────────┘  │
```

## Control System Wiring

```
                        CONTROL PANEL
    ┌───────────────────────────────────────────────────────┐
    │                                                         │
    │  [Key Switch]──[24V]──[Turbo Timer Controller]        │
    │       │                        │                       │
    │       │                 ┌──────┼──────┐                │
    │       │                 │      │      │                │
    │       │              [Relay1][Relay2][Relay3]         │
    │       │                 │      │      │                │
    │       │                 │      │      └─[Engine Stop] │
    │       │                 │      └─[Inverter Off]       │
    │       │                 └─[AC Contactor Open]         │
    │       │                                                │
    │  [E-STOP]───────[NC Contact]──[Engine Kill Circuit]   │
    │       │                                                │
    │       └──────[NO Contact]──[Alarm/Indicator]         │
    │                                                         │
    │  [Battery Monitor Display]                            │
    │       ├─[Voltage: 24.8V]                              │
    │       ├─[Current: +45A]                               │
    │       ├─[SOC: 92%]                                    │
    │       └─[Time to Go: 4.2h]                            │
    │                                                         │
    │  [Status Indicators]                                  │
    │       ├─[Engine Run] ──── Green LED                   │
    │       ├─[Charging] ────── Yellow LED                  │
    │       ├─[Inverter On] ─── Green LED                   │
    │       └─[Fault] ───────── Red LED                     │
    │                                                         │
    └───────────────────────────────────────────────────────┘
```

## Shutdown Sequence Logic

```
    START: Operator Turns Key Off
              │
              ▼
    ┌─────────────────────┐
    │  Turbo Timer Active  │
    │    (0-5 minutes)     │
    └─────────────────────┘
              │
              ▼
    T=0s: Timer Countdown Begins
              │
              ▼
    T=1s: ┌──────────────────────┐
          │ Relay 1: AC Contactor│
          │    Opens (120V Off)   │
          └──────────────────────┘
              │
              ▼
    T=3s: ┌──────────────────────┐
          │ Relay 2: Inverter    │
          │    Shutdown Signal    │
          └──────────────────────┘
              │
              ▼
    T=5s: ┌──────────────────────┐
          │ Relay 3: Engine Stop │
          │    Solenoid Activate │
          └──────────────────────┘
              │
              ▼
    T=10s: Engine Stopped
           Alternator Output = 0
           System Shutdown Complete
```

## Grounding Scheme

```
    ┌─────────────────────────────────────────────┐
    │             GROUNDING SYSTEM                 │
    │                                              │
    │  Engine Block ─────[4/0]───── Frame Ground  │
    │       │                            │         │
    │       └──[2/0]── Alternator Case  │         │
    │                                    │         │
    │  Battery Negative Bus ────[2/0]───┤         │
    │                                    │         │
    │  Inverter Ground ─────────[2/0]───┤         │
    │                                    │         │
    │  AC Ground (Green) ───────[10AWG]─┤         │
    │                                    │         │
    │  Control Panel Ground ────[8AWG]──┤         │
    │                                    │         │
    │              Central Ground Bus────┘         │
    │                      │                       │
    │                 [Ground Rod]                 │
    │                  (If Stationary)             │
    └─────────────────────────────────────────────┘
```

## Wire Routing Guidelines

### DC Power Cables (2/0 AWG)
- Route in cable tray or conduit
- Maintain 12" separation from AC wiring
- Support every 24" maximum
- Use rubber grommets through bulkheads
- Allow for thermal expansion/movement

### AC Wiring (10-12 AWG)
- Use marine-grade stranded wire
- Install in separate conduit from DC
- All connections in junction boxes
- Maintain proper color coding:
  - Hot: Black
  - Neutral: White
  - Ground: Green

### Control Wiring (14-18 AWG)
- Use shielded cable for sensor signals
- Route away from power cables
- Use terminal blocks for connections
- Label all wires at both ends

## Connection Specifications

### Battery Terminals
- Clean to bright metal
- Apply NO-OX-ID compound
- Torque to 140 in-lbs (8D terminals)
- Use copper lugs, properly crimped
- Cover with boots after connection

### Alternator Connections
- B+ Terminal: 200 in-lbs torque
- Use lock washers
- Apply dielectric grease
- Secure cables to prevent movement

### Inverter Terminals
- Follow manufacturer torque specs
- Use ferrules on stranded wire
- Install DC breaker within 7" of connection
- Ensure proper polarity (CHECK TWICE!)

### Ground Connections
- Sand paint to bare metal
- Use star washers for bite
- Apply anti-corrosion compound
- Torque to specification
- Inspect annually

## Safety Interlocks

```
    ┌────────────────────────────────────┐
    │         SAFETY INTERLOCKS          │
    │                                    │
    │  1. Low Battery Voltage Cutoff     │
    │     └─ Inverter shuts down @ 21V  │
    │                                    │
    │  2. Over-Temperature Protection    │
    │     ├─ Alternator thermal cutback │
    │     └─ Inverter thermal shutdown  │
    │                                    │
    │  3. Reverse Polarity Protection   │
    │     └─ Diodes in control circuits │
    │                                    │
    │  4. Ground Fault Protection       │
    │     └─ GFCI on AC output circuits │
    │                                    │
    │  5. Emergency Stop Circuit        │
    │     └─ Hardwired, fail-safe       │
    └────────────────────────────────────┘
```

## Test Points

### DC System
1. **TP1**: Alternator B+ output
2. **TP2**: House battery positive
3. **TP3**: Engine battery positive
4. **TP4**: Inverter DC input
5. **TP5**: Ground bus

### AC System
1. **TP6**: Inverter AC output
2. **TP7**: After main contactor
3. **TP8**: Control system feed
4. **TP9**: A/C unit feed

### Control System
1. **TP10**: 24V control power
2. **TP11**: Timer relay outputs
3. **TP12**: E-stop circuit continuity

## Cable Schedule

| Circuit | Wire Size | Type | Length | Notes |
|---------|-----------|------|--------|-------|
| Alternator to Battery | 2/0 AWG | THHN | 12 ft | Red jacket |
| Battery Interconnect | 2/0 AWG | THHN | 2 ft | Red jacket |
| Battery to Inverter | 2/0 AWG | THHN | 6 ft | Red jacket |
| Negative/Ground | 2/0 AWG | THHN | Various | Black jacket |
| Inverter AC Output | 10 AWG | THHN | 10 ft | Black/White/Green |
| Control System AC | 12 AWG | THHN | 15 ft | Black/White/Green |
| A/C Unit AC | 10 AWG | THHN | 20 ft | Black/White/Green |
| Control Power | 14 AWG | THHN | Various | Red/Black |
| Signal Wiring | 18 AWG | Shielded | Various | Various colors |