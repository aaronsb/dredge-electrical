# Component Specifications

## Primary Components

### 1. Alternator

#### Recommended Model
**Prestolite Leece-Neville 4890JB or 4000 Series**
- Voltage: 24V
- Output: 270A @ 14VDC, 250A @ 28VDC
- Mount: J180 hinge mount
- Pulley: 2.5" or 3" (match to engine RPM range)
- Weight: ~45 lbs
- Cooling: Internal fan, air-cooled
- Regulator: Internal, temperature compensated

#### Alternative Options
1. **Delco Remy 50DN** (24V, 270A)
2. **Bosch LH Series** (24V, 250A)
3. **C.E. Niehoff C803D** (24V, 300A)

### 2. House Battery Bank

#### Recommended Configuration
**2 × Lifeline GPL-8DL AGM Batteries**
- Voltage: 12V each (24V in series)
- Capacity: 255Ah @ 20hr rate
- Dimensions: 20.76" × 10.89" × 9.65"
- Weight: 162 lbs each
- Type: Absorbed Glass Mat (AGM)
- Terminals: Dual 3/8" threaded stud

#### Alternative Options
1. **Trojan 8D-AGM** (12V, 230Ah)
2. **Odyssey PC2250** (12V, 126Ah) - Use 4 in 2S2P
3. **Victron AGM Super Cycle** (12V, 230Ah)

### 3. Inverter

#### Recommended Model
**Victron Phoenix 24/3000 Pure Sine Wave**
- Continuous Power: 3000W @ 25°C
- Surge Power: 6000W
- Input Voltage: 19-33VDC
- Output: 120VAC, 60Hz
- Efficiency: 94% peak
- Features: VE.Direct port, remote on/off
- Dimensions: 19.3" × 9.4" × 5.5"
- Weight: 42 lbs

#### Alternative Options
1. **AIMS Power 3000W 24V** (PWRINV300024W)
2. **Magnum Energy MS2024** (2000W continuous)
3. **Xantrex Freedom SW 3024** (3000W)

### 4. Battery Combiner

#### Recommended Model
**Blue Sea Systems ML-ACR 7622**
- Type: Automatic Charging Relay
- Continuous Rating: 500A
- Intermittent: 700A (5 min)
- Combine Voltage: 13.0V for 30 sec
- Disconnect Voltage: 12.75V for 10 sec
- Manual override capability

#### Alternative Options
1. **Victron Cyrix-ct 24/230**
2. **Sterling Power ProSplit D** (24V)
3. **Cole Hersee 48530 SmartBattery Isolator**

### 5. DC Distribution

#### Main DC Disconnect
**Blue Sea Systems 6006 m-Series**
- Rating: 600A continuous
- Voltage: 48VDC max
- Stud Size: 3/8"-16

#### Fuses/Circuit Breakers
**Class T Fuses**
- Alternator Output: 300A Class T
- Inverter Input: 200A Class T
- Battery Bank: 400A Class T

**DC Circuit Breakers**
- Blue Sea Systems 187 Series
- Ratings: 50A-250A as required

### 6. Monitoring System

#### Recommended Model
**Victron BMV-712 Smart Battery Monitor**
- Voltage Range: 6.5-95VDC
- Current: Via shunt (500A/50mV included)
- Display: Backlit LCD
- Parameters: V, A, Ah, SOC, TTG
- Bluetooth: Built-in
- Temperature sensor included

#### Alternative Options
1. **Blue Sea Systems M2 DC Meter**
2. **Xantrex LinkPRO Battery Monitor**
3. **Bogart Engineering TriMetric TM-2030**

### 7. Control Components

#### Shutdown Sequencer
**GRT8-M2 Timer Relay** (Industrial Grade)
- Timer Range: 0.1s-100h
- Input: 24VDC
- Outputs: 3 programmable relays
- Display: LED countdown

#### Contactors
**Albright SW200 Series**
- Coil: 24VDC
- Contacts: 250A continuous
- Voltage: 48VDC max
- Mounting: M8 studs

#### Emergency Stop
**Banner SSA-EB2-11Q**
- Contacts: 2NC + 1NO
- Rating: 10A @ 250VAC
- Reset: Twist-to-release
- Mounting: 22mm hole

### 8. Cabling

#### DC Power Cables
**Ancor Marine Grade Cable**
- Alternator to Battery: 2/0 AWG (min 10 feet)
- Battery Interconnects: 2/0 AWG (2 feet)
- Inverter Connection: 2/0 AWG (6 feet)
- Ground cables: 2/0 AWG

#### AC Wiring
**THHN/THWN-2**
- Inverter Output: 10 AWG
- Control System: 12 AWG
- Air Conditioner: 10 AWG

### 9. Auxiliary Components

#### Belt System
**Gates PowerGrip HTD**
- Type: 8M HTD synchronous
- Width: 30mm minimum
- Length: Calculate based on pulley centers
- Tensioner: Spring-loaded automatic

#### Battery Box
**NOCO HM485 Dual 8D Battery Box**
- Fits: 2 × 8D batteries
- Material: Polypropylene
- Ventilation: External vent provision
- Tie-downs: Stainless steel

#### Heat Management
**Inverter Cooling Fan**
- 120mm × 38mm 24VDC
- CFM: 100+ 
- Thermostat controlled @ 40°C

## Component Cost Estimate

| Component | Unit Cost | Qty | Total |
|-----------|-----------|-----|-------|
| Alternator (Leece-Neville) | $1,200 | 1 | $1,200 |
| AGM Batteries (8DL) | $850 | 2 | $1,700 |
| Inverter (Victron 3000W) | $1,400 | 1 | $1,400 |
| Battery Combiner | $350 | 1 | $350 |
| Battery Monitor | $250 | 1 | $250 |
| DC Distribution | $400 | 1 | $400 |
| Control Components | $500 | 1 | $500 |
| Cabling & Connectors | $600 | 1 | $600 |
| Mounting Hardware | $300 | 1 | $300 |
| **Total Estimated** | | | **$6,700** |

## Supplier Information

### Primary Suppliers
1. **Alternators**: Prestolite Electric - www.prestolite.com
2. **Batteries**: Lifeline Batteries - www.lifelinebatteries.com
3. **Marine Electrical**: Blue Sea Systems - www.bluesea.com
4. **Inverters**: Victron Energy - www.victronenergy.com

### Alternative Suppliers
- West Marine (retail)
- Defender Marine
- Amazon Business
- Local electrical supply houses

## Notes on Selection

### Alternator Sizing
- 250A provides comfortable margin above maximum load
- Internal regulation simplifies installation
- Consider ambient temperature derating (typically 2.5%/°C above 25°C)

### Battery Capacity
- 255Ah @ 24V = 6.12kWh storage
- Supports ~1.5-2 hours runtime at full load without charging
- AGM chosen for maintenance-free operation and vibration resistance

### Inverter Selection
- Pure sine wave critical for air conditioner compressor
- 3000W continuous handles all loads with margin
- Remote on/off enables automated shutdown sequence

### System Integration
- All components operate on common 24V bus
- Standard marine-grade components for reliability
- Monitoring system provides critical operational data