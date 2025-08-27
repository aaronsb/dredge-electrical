# Dredge Power System - Sequential Shutdown Design

## System Architecture

### Power Generation Path

**Component Color Legend:**
- 🔴 **Red** - Mechanical (Engine, AC loads)
- 🔵 **Blue** - Generation (Alternator)
- 🟢 **Green** - Storage (Batteries)
- 🟡 **Yellow** - Conversion (Inverter)
- 🟣 **Purple** - Smart Control (Orion XS)
- 🟠 **Orange** - Control Logic

```mermaid
graph LR
    ENG[Engine<br/>Variable RPM] --> ALT[Alternator<br/>24V, 250A]
    ALT --> HB[House Battery Bank<br/>24V, 200-300Ah]
    HB --> INV[Inverter<br/>3000W]
    INV --> AC[120VAC Loads<br/>AC & Controls]
    
    ALT --> ORION[Orion XS<br/>DC-DC Charger]
    ORION --> EB[Engine Battery<br/>24V, 100Ah]
    ORION -.->|Engine Detection| CTRL[Control Logic]
    
    style ENG fill:#ff6b6b,stroke:#000,stroke-width:3px,color:#fff
    style ALT fill:#4dabf7,stroke:#000,stroke-width:3px,color:#fff
    style HB fill:#51cf66,stroke:#000,stroke-width:3px,color:#fff
    style INV fill:#ffd43b,stroke:#000,stroke-width:3px,color:#000
    style AC fill:#ff8787,stroke:#000,stroke-width:3px,color:#fff
    style ORION fill:#845ef7,stroke:#000,stroke-width:3px,color:#fff
    style EB fill:#20c997,stroke:#000,stroke-width:3px,color:#fff
    style CTRL fill:#fd7e14,stroke:#000,stroke-width:3px,color:#fff
```

### Core Components
- **Alternator**: Prestolite Leece-Neville 24V, 250A (6000W max)
- **House Batteries**: 2× AGM in series, 200-300Ah @ 24V
- **Inverter**: 3000W continuous, 4000W surge, 24VDC input, 120VAC pure sine output
- **Loads**: Control system (1200W) + Air conditioner (2160W max)

## Shutdown Sequence Control Logic

### Primary Goal
Prevent back-EMF damage that occurs when inverter shuts off under load or batteries disconnect suddenly. High-inertia loads (AC compressors) can generate damaging voltage spikes if not disconnected first.

### Planned Shutdown Sequence (Key OFF)
```
T+0s:  Operator turns key to OFF → Engine stops immediately
T+10s: AC loads disconnect from inverter (prevent back-EMF)
T+20s: Inverter shutdown command (controlled power-down)
T+30s: Complete shutdown verified

Note: If engine restarts within 10s, shutdown sequence cancels
```

### Unplanned Engine Stop (Fuel/Mechanical)
```
Engine stops but key remains ON:
- Alternator output drops to zero
- House batteries continue supplying inverter
- AC loads remain operational
- Victron monitors remaining runtime
- No shutdown sequence initiated

Options:
1. Turn key OFF → Normal shutdown sequence
2. Turn key to START → Attempt restart
3. Continue on battery until depleted
```

### Restart During Shutdown
```
Key OFF→ON within shutdown sequence:
- Check engine running signal (field voltage/DC rise)
- If engine running detected → Cancel shutdown
- If no engine running → Continue shutdown
- Prevents damage from premature reconnection
```

### Control Implementation

#### GRT8-M2 Timer Based Solution
- Independent time delay relays for each stage
- Hardware-based reliability
- No programming required
- Simple DIP switch configuration
- Cost-effective and maintainable

### Safety Interlocks
- **Emergency Stop**: Immediate shutdown bypassing sequence
- **Low Battery**: Prevent inverter start below 22V
- **High Temperature**: Disable charging above 50°C
- **Ground Fault**: Trip GFCI protection
- **Inverter Fault**: Open AC contactor on fault signal

### Engine Running Detection
- **Primary Method (Victron)**: Orion XS 24/24 DC-DC charger
  - Input voltage monitoring detects alternator active (>26.6V configurable)
  - Provides clean engine running signal to control logic
  - Replaces battery combiner/isolator
  - Maintains engine battery charge automatically
  - Bluetooth configuration and monitoring
- **Alternative Methods** (if Victron not used):
  - Alternator field voltage presence
  - DC bus voltage rise (>26V indicates charging)

## Operating Modes

### Normal Operation
- Engine RPM varies with dredge operations
- Alternator maintains positive charge on house bank
- Inverter provides stable 120VAC/60Hz regardless of RPM

### Low Idle Condition
- Alternator output reduced (~150A @ 800 RPM)
- House bank supplements deficit
- Monitor shows negative charge rate
- Operator increases RPM if prolonged

### Emergency Mode
- Battery banks combined via selector
- Provides additional capacity
- Use only when one bank depleted

## Power Budget

| Component | Current | Power | Usage |
|-----------|---------|-------|-------|
| Control System | 10A | 1200W | Continuous |
| Air Conditioner | 18A | 2160W | 50% duty |
| Safety Margin | 5.6A | 672W | 20% |
| **Total Maximum** | **33.6A** | **4032W** | |

### Alternator Output vs Engine Speed
| Engine RPM | Alt Output | Power |
|------------|------------|-------|
| 800 | 150A | 3600W |
| 1200 | 200A | 4800W |
| 1800 | 250A | 6000W |

## AC Load Contactor

![Main AC Contactor](main-contactor.jpg)

The main contactor (shown above) disconnects AC loads from the inverter during the shutdown sequence. This prevents back-EMF damage when the engine stops.

## Control Panel Interface

### Status Indicators

#### LED Color Standards
- **🟢 Green LEDs**: Normal operation states
  - PWR: 24VDC system power present
  - RUN: Engine running normally
  - AC: AC output active and stable
  
- **🟡 Yellow LEDs**: Transitional/timing states
  - SEQ: Shutdown sequencer active
  - T1: AC disconnect countdown (10s)
  - T2: Inverter shutdown countdown (20s)
  
- **🔴 Red LEDs**: Fault/stop conditions
  - FAULT: System fault detected
  - E-STOP: Emergency stop activated
  
- **🔵 Blue LEDs**: Monitoring/information
  - CHRG: Battery charging
  - DATA: Communication active (future)

### Controls
- **Key Switch**: 3-position (OFF/RUN/START)
- **Emergency Stop**: Red mushroom button
- **Sequencer Enable**: Toggle to enable/bypass sequencing
- **Battery Selector**: Combine banks if needed

## Monitoring Requirements

### Current System (Phase 1)
- **BMV-712 Smart Battery Monitor**
  - DC shunt for precise current monitoring
  - Battery state of charge display
  - Time-to-empty calculation for unplanned stops
  - Bluetooth connectivity to phone/tablet

### Local Panel Indicators
- Power presence LEDs
- Sequencer active LED
- AC output status
- Timer stage indicators

## Future Telematics Expansion (Phase 2)

### Remote Monitoring Platform
Adding Cerbo GX with GX IO-Extender 150 and cellular connectivity would enable:

**Dredge Operations Monitoring**
- Engine RPM, fuel level, oil pressure
- Pump status and operation mode
- Hydraulic pressure and flow rates
- Production hours tracking

**Electrical System Monitoring**
- All DC voltages and currents
- Battery health and remaining runtime
- Inverter status and AC output
- Historical power consumption

**Remote Capabilities**
- Real-time alerts (low fuel, faults)
- Remote diagnostics and troubleshooting
- Fleet management for multiple dredges
- Predictive maintenance scheduling
- Cloud-based data logging and analytics

**Implementation Cost**: ~$640 additional
- Cerbo GX: $290
- GX IO-Extender 150: $150
- 4G Modem: $200

## System State Machine

```mermaid
stateDiagram-v2
    [*] --> EngineOff: System Start
    
    EngineOff --> Starting: Key to START
    Starting --> EngineRunning: Engine starts
    Starting --> EngineOff: Start fails
    
    EngineRunning --> NormalOperation: Alternator charging
    
    NormalOperation --> UnplannedStop: Engine stops<br/>(fuel/mechanical)
    NormalOperation --> PlannedShutdown: Key to OFF
    
    UnplannedStop --> BatteryOperation: Key still ON
    BatteryOperation --> Starting: Key to START<br/>(restart attempt)
    BatteryOperation --> PlannedShutdown: Key to OFF
    BatteryOperation --> BatteryDepleted: SOC < 20%
    
    PlannedShutdown --> ShutdownT0: Engine stops
    ShutdownT0 --> ShutdownT10: Wait 10s<br/>(AC disconnect pending)
    ShutdownT10 --> ACDisconnected: Timer 1 expires
    
    ShutdownT0 --> CancelShutdown: Key to START<br/>(within 10s)
    CancelShutdown --> Starting: Restart engine
    
    ACDisconnected --> ShutdownT20: Wait 10s<br/>(Inverter off pending)
    ShutdownT20 --> InverterOff: Timer 2 expires
    InverterOff --> SystemOff: Shutdown complete
    
    SystemOff --> [*]
    BatteryDepleted --> SystemOff: Low voltage cutoff
    
    state NormalOperation {
        [*] --> Charging
        Charging --> FullCharge: SOC = 100%
        FullCharge --> FloatMode
        FloatMode --> Charging: Load increase
    }
    
    state BatteryOperation {
        [*] --> Discharging
        Discharging --> LowBattery: SOC < 30%
        LowBattery --> CriticalBattery: SOC < 20%
    }
    
    classDef normal fill:#51cf66,stroke:#000,stroke-width:2px,color:#fff
    classDef shutdown fill:#ff6b6b,stroke:#000,stroke-width:2px,color:#fff
    classDef battery fill:#ffd43b,stroke:#000,stroke-width:2px,color:#000
    classDef transition fill:#4dabf7,stroke:#000,stroke-width:2px,color:#fff
    
    class EngineRunning,NormalOperation,Charging,FullCharge,FloatMode normal
    class PlannedShutdown,ShutdownT0,ShutdownT10,ShutdownT20,ACDisconnected,InverterOff shutdown
    class BatteryOperation,UnplannedStop,BatteryDepleted,Discharging,LowBattery,CriticalBattery battery
    class Starting,CancelShutdown transition
    
    note right of PlannedShutdown
        Shutdown Sequence:
        T+0s: Engine stops
        T+10s: AC loads disconnect
        T+20s: Inverter off
        T+30s: Complete
    end note
    
    note right of CancelShutdown
        Restart Detection:
        Orion XS monitors
        voltage rise >26.6V
    end note
```