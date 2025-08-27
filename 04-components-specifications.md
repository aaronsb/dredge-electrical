# Component Specifications & Selection Guide

## Power System Components

### Alternator
**Primary**: Prestolite Leece-Neville 24V, 250A
- Output: 6000W maximum @ 1800 RPM
- Mounting: SAE J180 standard
- Regulation: Internal voltage regulator
- Price: ~$800

**Alternative**: Delco Remy 24V, 200A
- Output: 4800W maximum
- Lower cost option (~$600)

### Battery Banks

#### House Bank (Inverter Power)
**AGM Deep Cycle** (2 batteries in series for 24V)
- Capacity: 200-300Ah @ 24V
- Models: Lifeline GPL-L16T or Trojan 8D-AGM
- Price: ~$600-800 each

#### Engine Bank
- Existing 24V system
- Typical 100-150Ah capacity
- Starting batteries (not deep cycle)

### Power Inverter
**Primary**: Victron Phoenix 24/3000
- 3000W continuous, 6000W peak
- Pure sine wave output
- Efficiency: 94%
- Price: ~$1200

**Alternative**: AIMS 3000W Industrial
- 3000W continuous, 9000W surge
- Modified sine wave (cheaper)
- Price: ~$600

### Battery Management / Engine Detection
**Primary (Victron Architecture)**: Orion XS 24/24-12A DC-DC Charger
- Smart DC-DC battery charger
- Engine running detection via input voltage
- Maintains engine battery from house bank
- Bluetooth monitoring and control
- Configurable charge profiles
- Price: ~$350

**Alternative**: Blue Sea Systems ML-ACR 7622
- Automatic charge relay only
- No engine detection capability
- 500A continuous rating
- Manual combine option
- Price: ~$250

### System Monitoring (Victron)
**BMV-712 Smart Battery Monitor**
- Precision DC shunt (500A)
- State of charge percentage
- Time-to-empty calculation
- Historical data logging
- Bluetooth app control
- Price: ~$220

### Future Telematics Options

**Cerbo GX** (Future Remote Monitoring)
- Central system hub
- VRM remote monitoring portal
- Programmable relay outputs
- Tank/temperature inputs
- Price: ~$290

**GX IO-Extender 150** (Future Dredge Integration)
- 4 digital inputs (operation modes, status)
- 4 analog inputs (0-10V for sensors)
- 1 PWM input (flow/speed monitoring)
- 2 relay outputs (remote control)
- Seamless Cerbo GX integration
- Price: ~$150

**4G LTE Modem** (Future Remote Access)
- Industrial cellular connectivity
- Cloud-based monitoring
- Remote diagnostics capability
- Price: ~$200

## Control Panel Components

### Timer Options Comparison

| Feature | GRT8-M2 | Schneider RE22R2AMR | ABB CT-ERE.22 |
|---------|---------|---------------------|---------------|
| Price | $58 each | $85 each | $75 each |
| Functions | 10 modes | 10 functions | ON/OFF delay |
| Time Range | 0.1s-100h | 0.1s-100h | 0.1s-100h |
| Contacts | 2 C/O (8A) | 2 C/O (8A) | 2 C/O |
| Width | 17.5mm | 22.5mm | 22.5mm |
| **Total for 4** | **$232** | **$340** | **$300** |

### Control Relays
**Primary**: Phoenix Contact PLC-RSC-24DC/21
- Pluggable relay module
- LED & mechanical indicators
- 2 C/O contacts, 6A rating
- Price: ~$45 each

**Budget Option**: Finder 55.34.9.024.0040
- 4 C/O contacts, 7A rating
- LED indicator
- Price: ~$35 each

### Power Contactors
**AC Load Switching** (2 required)
- ABB AF09-30-10-13: 25A, 24VDC coil, $120 each
- Alternative: Schneider LC1D32 (as shown in main-contactor.jpg), $95 each
- Note: Model LC1D32 provides 32A capacity with auxiliary contacts for status feedback

### Circuit Protection
- Main: 10A 2-pole DC breaker - $45
- Control: 2A 1-pole DC breakers - $25 each (3 required)
- DC rated to 125VDC minimum

### Power Supply
**24VDC Control Power**
- Phoenix Contact QUINT 24V/10A - $180
- Alternative: Mean Well SDR-240-24 - $85

### Terminal Blocks & Wiring
- Power terminals (35mm²): ~$12 each
- Control terminals (2.5mm²): ~$3 each
- Ground terminals: ~$3 each
- DIN rail: $15 per meter

### Enclosure
**NEMA 4X Control Panel**
- Size: 16"×12"×8" minimum
- Rittal AE series: ~$200
- Alternative: Hoffman A16H1208: ~$250

### Interface Components
- LED indicators (22mm): $15 each × 7
- Key switch (3-position): $45
- Emergency stop button: $35
- Toggle switch (sequencer enable): $25

## System Cost Breakdown

### Power System
| Component | Qty | Unit Cost | Total |
|-----------|-----|-----------|-------|
| Alternator | 1 | $800 | $800 |
| House Batteries | 2 | $700 | $1400 |
| Inverter | 1 | $1200 | $1200 |
| Orion XS 24/24 DC-DC | 1 | $350 | $350 |
| BMV-712 Battery Monitor | 1 | $220 | $220 |
| DC Cabling (2/0 AWG) | 50ft | $8/ft | $400 |
| **Subtotal** | | | **$4370** |

### Control Panel (GRT8-M2 Based)
| Component | Qty | Unit Cost | Total |
|-----------|-----|-----------|-------|
| Enclosure | 1 | $200 | $200 |
| GRT8-M2 Timers | 4 | $58 | $232 |
| Control Relays | 4 | $35 | $140 |
| Contactors | 2 | $95 | $190 |
| Circuit Breakers | 4 | $30 | $120 |
| Power Supply | 1 | $85 | $85 |
| Terminal Blocks | 35 | $5 | $175 |
| Indicators/Switches | 1 set | $200 | $200 |
| DIN Rail/Wiring | 1 lot | $150 | $150 |
| **Subtotal** | | | **$1492** |

### **Total System Cost: ~$5,862**

## Future Expansion Roadmap

### Phase 2: Remote Telematics Platform
The Victron architecture provides an ideal foundation for comprehensive dredge monitoring:

**With Cerbo GX + GX IO-Extender 150 + 4G Modem** (~$640):
- **Complete Dredge Monitoring**: Engine parameters, hydraulics, production metrics
- **Fleet Management**: Monitor multiple dredges from single dashboard
- **Predictive Maintenance**: Track component health, schedule service
- **Remote Diagnostics**: Troubleshoot without site visits
- **Production Analytics**: Fuel consumption, operating hours, efficiency metrics
- **Geofencing/Alerts**: Location tracking, unauthorized use detection
- **VRM Portal**: Cloud-based monitoring accessible from anywhere

The GX IO-Extender 150 specifically enables monitoring of critical dredge parameters through its multiple input types, making it straightforward to integrate existing sensors and add new monitoring capabilities as needed.

## Supplier Recommendations

### Best Value
- **Automation Direct**: Generic components, good prices
- **Allied Electronics**: Wide selection, technical support

### Fast Delivery
- **Grainger**: Local availability, higher prices
- **McMaster-Carr**: Hardware and mechanical items

### Bulk Orders
- Order all timers from same manufacturer
- Bundle terminal blocks for discount
- Consider used/surplus for enclosure

## Selection Criteria

### Timer Selection
Choose GRT8-M2 if:
- Cost is primary concern
- Compact panel space
- Basic timing functions sufficient

Choose Industrial timer if:
- Maximum reliability required
- Need advanced functions
- Standardization with existing equipment

### Battery Selection
- AGM for maintenance-free operation
- Flooded for lowest cost (requires maintenance)
- Lithium for weight savings (3× cost)