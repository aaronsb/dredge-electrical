# GRT8-M2 Timer Relay Implementation

## Component Overview

### GRT8-M2 Multi-Function Timer Relay
- **Model**: GRT8-M2
- **Voltage**: 24VDC or 120/240VAC (Un terminal)
- **Timing Range**: 0.1s to 100h (adjustable via rotary switches)
- **Functions**: 10 selectable timing modes
- **Contacts**: 2 C/O (DPDT) rated 5A @ 250VAC
- **Terminals**: 
  - A1, A2: Power supply input
  - S: Start/control input
  - 15-16-18: First changeover contact
  - 25-26-28: Second changeover contact
- **Mounting**: 22.5mm DIN rail
- **Indicators**: Un (power), R (relay status)

## Integration Strategy

### Option 1: Single GRT8-M2 with Cascade Triggering

Use one GRT8-M2 as master timer with auxiliary relays for sequencing:

```mermaid
graph TD
    subgraph "Master Timer Configuration"
        MT[GRT8-M2 Master<br/>Function: B Interval<br/>Time: 10 seconds]
        MT --> C1[Contact 1: 15-16-18<br/>Cascade trigger]
        MT --> C2[Contact 2: 25-26-28<br/>Status output]
    end
```

#### Cascade Circuit Design

```mermaid
flowchart TD
    GRT[GRT8-M2 Output] --> CR1[CR1 Relay<br/>1s delay]
    GRT --> CR2[CR2 Relay<br/>3s delay]
    GRT --> CR3[CR3 Relay<br/>5s delay]
    
    CR1 --> AC[AC Contactor<br/>Open]
    CR2 --> INV[Inverter<br/>Shutdown]
    CR3 --> ENG[Engine<br/>Stop]
    
    style CR1 fill:#ffcc99
    style CR2 fill:#99ccff
    style CR3 fill:#ff9999
```

### Option 2: Multiple GRT8-M2 Units (Recommended)

Deploy three GRT8-M2 units for precise independent control:

#### Timer 1: AC Disconnect Controller
```yaml
GRT8-M2 #1 Settings:
  function: A (On Delay)
  delay: 1 second
  trigger: Key switch OFF signal
  output: AC contactor control
```

#### Timer 2: Inverter Shutdown Controller  
```yaml
GRT8-M2 #2 Settings:
  function: A (On Delay)
  delay: 3 seconds
  trigger: Key switch OFF signal
  output: Inverter remote shutdown
```

#### Timer 3: Engine Stop Controller
```yaml
GRT8-M2 #3 Settings:
  function: A (On Delay)
  delay: 5 seconds
  trigger: Key switch OFF signal
  output: Engine stop solenoid
```

## Wiring Configuration

### Power Supply Connections

```mermaid
graph LR
    BUS[24VDC Bus] --> F1[Fuse 2A]
    F1 --> A1_1[GRT8-M2 #1<br/>Terminal A1]
    F1 --> A1_2[GRT8-M2 #2<br/>Terminal A1]
    F1 --> A1_3[GRT8-M2 #3<br/>Terminal A1]
    
    COM[24VDC Common] --> A2_1[GRT8-M2 #1<br/>Terminal A2]
    COM --> A2_2[GRT8-M2 #2<br/>Terminal A2]
    COM --> A2_3[GRT8-M2 #3<br/>Terminal A2]
    
    style BUS fill:#ff9999
    style COM fill:#cccccc
```

### Control Input Wiring

```mermaid
graph TD
    KS[Key Switch<br/>OFF Position] --> TES[Timer Enable<br/>Switch]
    TES --> S1[GRT8-M2 #1<br/>Terminal S]
    TES --> S2[GRT8-M2 #2<br/>Terminal S]
    TES --> S3[GRT8-M2 #3<br/>Terminal S]
    TES --> GND[Ground]
    
    style KS fill:#ffcc99
    style TES fill:#99ccff
```

### Output Connections

```mermaid
graph LR
    subgraph "Timer 1 - AC Disconnect"
        T1_15[Terminal 15] --> V1P[24VDC+]
        T1_16[Terminal 16 NC] --> ACC1[AC Contactor<br/>Hold Circuit]
        T1_18[Terminal 18 NO] --> LED1[Status LED]
    end
    
    subgraph "Timer 2 - Inverter Shutdown"
        T2_15[Terminal 15] --> V2P[24VDC+]
        T2_18[Terminal 18 NO] --> INV_OFF[Inverter<br/>Remote Off]
    end
    
    subgraph "Timer 3 - Engine Stop"
        T3_15[Terminal 15] --> V3P[24VDC+]
        T3_18[Terminal 18 NO] --> ENG_SOL[Engine Stop<br/>Solenoid]
    end
    
    style T1_18 fill:#ffff99
    style T2_18 fill:#99ccff
    style T3_18 fill:#ff9999
```

## Function Mode Selection

### Recommended Timer Functions

For shutdown sequencing, use **Function A: On Delay (Power On)**
- Timer starts when input voltage is applied
- Relay activates after preset delay
- Perfect for sequential shutdown stages

### Alternative Functions for Special Cases

**Function C: Repeat Cycle (Starting Off)**
- Could be used for flashing warning lights during shutdown

**Function H: On/Off Delay**
- Useful if you need both startup and shutdown sequencing

**Function J: Pulse Generator**
- Can create warning pulses before shutdown

## Time Setting Configuration

The GRT8-M2 uses three rotary switches for time setting:
1. **Range Selector**: Units (s, m, h, 10h)
2. **Multiplier (×10)**: 0-9
3. **Multiplier (×1)**: 0-9

### Example Settings
- 1 second: Range=1s, ×10=0, ×1=1
- 3 seconds: Range=1s, ×10=0, ×1=3  
- 5 seconds: Range=1s, ×10=0, ×1=5
- 30 seconds: Range=10s, ×10=3, ×1=0

## Control Sequence with GRT8-M2

```mermaid
sequenceDiagram
    participant OP as Operator
    participant KS as Key Switch
    participant SW1 as Sequencer Enable
    participant GRT1 as GRT8-M2 #1<br/>(AC Control)
    participant GRT2 as GRT8-M2 #2<br/>(Inverter)
    participant GRT3 as GRT8-M2 #3<br/>(Engine)
    participant SYS as System Outputs
    
    Note over OP,SYS: Normal Operation
    OP->>KS: System in RUN
    KS->>SYS: All systems active
    
    Note over OP,SYS: Shutdown Initiated
    OP->>KS: Turn to OFF
    KS->>SW1: Check if enabled
    SW1->>GRT1: Start timer (1s)
    SW1->>GRT2: Start timer (3s)
    SW1->>GRT3: Start timer (5s)
    
    Note over GRT1,SYS: Timed Sequence
    GRT1->>SYS: T+1s: Open AC contactor
    GRT2->>SYS: T+3s: Disable inverter
    GRT3->>SYS: T+5s: Stop engine
    
    Note over OP,SYS: System Stopped
```

## Advantages of GRT8-M2 Implementation

1. **Compact Design**: Single 22.5mm wide module vs larger discrete timers
2. **Versatility**: 10 timing functions in one device
3. **Precision**: Digital accuracy with wide timing range
4. **Visibility**: LED indicators for power and relay status
5. **Cost-Effective**: ~$50-70 per unit vs $85+ for industrial timers
6. **Reliability**: Industrial grade, millions of operations
7. **Easy Adjustment**: Rotary switches for field modifications

## Testing and Commissioning

### Initial Setup
1. Set all GRT8-M2 units to Function A (On Delay)
2. Configure timing via rotary switches
3. Verify 24VDC power at terminals A1-A2
4. Check LED indicators (Un should be lit)

### Functional Testing
1. Simulate key switch OFF signal
2. Observe timing sequence:
   - T+1s: Timer 1 relay activates (R LED on)
   - T+3s: Timer 2 relay activates
   - T+5s: Timer 3 relay activates
3. Verify output contacts with multimeter
4. Test emergency stop override

### Fine Tuning
- Adjust timing if needed using rotary switches
- No programming required
- Changes take effect immediately

## Maintenance Considerations

### Monthly Checks
- Verify LED indicator operation
- Test timer sequence
- Check terminal tightness

### Annual Service
- Clean contacts with compressed air
- Test timing accuracy
- Document any timing adjustments
- Verify contact resistance (<100mΩ)

## Parts List for GRT8-M2 Implementation

| Item | Quantity | Part Number | Description |
|------|----------|-------------|-------------|
| Timer Relay | 3 | GRT8-M2 | Multi-function timer, 24VDC |
| DIN Rail | 1m | 35mm | Standard mounting rail |
| Terminal Blocks | 10 | WDU 2.5 | Feed-through terminals |
| Circuit Breaker | 1 | 2A, C-curve | Timer circuit protection |
| Wire | 100ft | 18 AWG | Control wiring |
| Wire Markers | 1 set | 0-9, A-Z | Cable identification |
| LED Indicators | 3 | 24VDC, 22mm | Status indication |

## Cost Comparison

### Previous Design (Discrete Timers)
- 4 × Schneider RE22R2AMR @ $85 = $340
- Additional relays and wiring = $180
- **Total: $520**

### GRT8-M2 Design
- 3 × GRT8-M2 @ $60 = $180
- Simplified wiring = $50
- **Total: $230**
- **Savings: $290 (56%)**