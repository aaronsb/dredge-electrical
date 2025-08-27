# Installation and Commissioning Checklist

## Pre-Installation

### Site Survey
- [ ] Measure available space for components
- [ ] Identify mounting locations for batteries
- [ ] Locate inverter installation area (ventilated)
- [ ] Plan cable routing paths
- [ ] Verify engine compartment clearances
- [ ] Check existing alternator mounting points
- [ ] Document existing wiring for removal

### Component Verification
- [ ] Verify all components match specifications
- [ ] Check alternator model and output rating
- [ ] Confirm battery specifications (AGM, 255Ah)
- [ ] Verify inverter is pure sine wave type
- [ ] Confirm all fuses and breakers are correct rating
- [ ] Check cable lengths and gauges
- [ ] Verify all connectors and terminals present

### Tools and Materials
- [ ] Multimeter (DC/AC capable)
- [ ] Clamp meter (DC current measurement)
- [ ] Torque wrench (inch-pounds)
- [ ] Wire crimping tool (for 2/0 lugs)
- [ ] Heat gun (for heat shrink)
- [ ] Cable cutter (heavy duty)
- [ ] Drill and bits (for mounting)
- [ ] NO-OX-ID or similar compound
- [ ] Dielectric grease
- [ ] Wire labels and markers
- [ ] Cable ties and mounting hardware

## Mechanical Installation

### Remove Existing System
- [ ] Disconnect batteries (negative first)
- [ ] Document existing wiring configuration
- [ ] Remove AC generator
- [ ] Remove associated mounting hardware
- [ ] Cap or seal unused connections

### Alternator Installation
- [ ] Install mounting bracket
- [ ] Mount alternator (check alignment)
- [ ] Install drive belt(s)
- [ ] Adjust belt tension (1/2" deflection)
- [ ] Verify pulley alignment
- [ ] Check for mechanical interference
- [ ] Ensure adequate cooling airflow
- [ ] Secure all mounting bolts to spec

### Battery Installation
- [ ] Install battery boxes/trays
- [ ] Secure boxes to prevent movement
- [ ] Install ventilation if enclosed
- [ ] Place batteries (use proper lifting)
- [ ] Install battery hold-downs
- [ ] Verify battery orientation (terminals accessible)
- [ ] Check for adequate service clearance

### Inverter Mounting
- [ ] Mount inverter vertically if possible
- [ ] Ensure minimum 6" clearance all around
- [ ] Install on vibration isolators
- [ ] Verify ambient temperature < 40°C
- [ ] Ensure accessible for service
- [ ] Install cooling fan if needed

## Electrical Installation - DC System

### Main Power Cables
- [ ] Route 2/0 cables from alternator to batteries
- [ ] Maintain 12" separation from AC wiring
- [ ] Support cables every 24"
- [ ] Install grommets through bulkheads
- [ ] Leave service loops at connections
- [ ] Apply wire labels at both ends

### Battery Connections
- [ ] Clean all terminals to bright metal
- [ ] Apply NO-OX-ID to terminals
- [ ] Install engine battery interconnect (series)
- [ ] Install house battery interconnect (series)
- [ ] Torque connections to 140 in-lbs
- [ ] Install terminal boots/covers

### Fusing and Disconnects
- [ ] Install 300A fuse at alternator output
- [ ] Install 400A fuse at house battery
- [ ] Mount main DC disconnect switch
- [ ] Install 200A breaker at inverter input
- [ ] Verify all fuse holders properly rated
- [ ] Check fuse/breaker accessibility

### Battery Combiner
- [ ] Mount ACR in accessible location
- [ ] Connect to both battery banks
- [ ] Install manual override switch
- [ ] Wire ground connection
- [ ] Program voltage thresholds if adjustable
- [ ] Verify LED indicators visible

### Grounding System
- [ ] Connect alternator case to engine ground
- [ ] Bond battery negatives to ground bus
- [ ] Install 2/0 ground from inverter
- [ ] Connect chassis/frame grounds
- [ ] Verify ground resistance < 0.1Ω
- [ ] Apply anti-corrosion compound

### Battery Monitor
- [ ] Install shunt in negative battery cable
- [ ] Mount display in visible location
- [ ] Connect voltage sense wires
- [ ] Connect temperature sensor
- [ ] Program battery capacity (255Ah)
- [ ] Set charge efficiency (95% for AGM)
- [ ] Verify Bluetooth connectivity

## Electrical Installation - AC System

### Inverter AC Output
- [ ] Connect inverter AC output (10 AWG)
- [ ] Install main AC contactor
- [ ] Wire to distribution panel
- [ ] Install 30A breaker for controls
- [ ] Install 20A breaker for A/C
- [ ] Verify proper wire color coding

### AC Distribution
- [ ] Connect control system circuit
- [ ] Connect A/C unit circuit
- [ ] Install GFCI protection if required
- [ ] Verify all connections tight
- [ ] Check for proper grounding
- [ ] Label all circuits clearly

## Control System Installation

### Shutdown Sequencer
- [ ] Mount sequencer display in operator view
- [ ] Connect 24V power input
- [ ] Wire relay outputs
- [ ] Set initial timer to 30 seconds
- [ ] Verify display operation
- [ ] Test each relay manually

### Shutdown Sequence Wiring
- [ ] Wire Relay 1 to AC contactor
- [ ] Wire Relay 2 to inverter remote
- [ ] Wire Relay 3 to engine stop
- [ ] Install timer enable switch
- [ ] Connect to key switch circuit

### Emergency Stop
- [ ] Mount E-stop in operator reach
- [ ] Wire NC contacts to engine circuit
- [ ] Test mechanical latching
- [ ] Verify twist-to-reset operation
- [ ] Install E-stop label/signage

### Status Indicators
- [ ] Install power indicator LEDs
- [ ] Wire charging indicator
- [ ] Connect inverter status light
- [ ] Install fault indicator
- [ ] Test all indicators

## Pre-Commissioning Checks

### Visual Inspection
- [ ] Check all connections for tightness
- [ ] Verify correct polarity throughout
- [ ] Confirm proper wire routing
- [ ] Check for chafing or sharp edges
- [ ] Verify all grounds connected
- [ ] Ensure proper ventilation

### Electrical Testing
- [ ] Continuity test all power circuits
- [ ] Insulation resistance test (megger)
- [ ] Verify ground resistance
- [ ] Check control circuit continuity
- [ ] Test all fuses/breakers
- [ ] Verify relay coil resistances

## Initial Power-Up

### DC System Start
- [ ] Install all fuses/breakers (OFF position)
- [ ] Connect battery negative last
- [ ] Check battery voltage (24-25V)
- [ ] Turn on main disconnect
- [ ] Enable alternator field
- [ ] Check for unusual smells/sounds

### Engine Start (No Load)
- [ ] Start engine at idle
- [ ] Check alternator output voltage (27-28V)
- [ ] Verify charge current to batteries
- [ ] Monitor belt operation
- [ ] Check for vibration/noise
- [ ] Increase RPM gradually
- [ ] Verify output increases with RPM

### Inverter Commissioning
- [ ] Turn on DC breaker to inverter
- [ ] Power on inverter (no load)
- [ ] Verify 120VAC output voltage
- [ ] Check frequency (60Hz ± 0.5Hz)
- [ ] Test with small resistive load
- [ ] Monitor DC current draw
- [ ] Check for proper cooling

## Load Testing

### Control System Test
- [ ] Enable control system breaker
- [ ] Power on dredge controls
- [ ] Verify proper operation
- [ ] Check current draw (~10A AC)
- [ ] Monitor inverter temperature
- [ ] Run for 15 minutes minimum

### Air Conditioner Test
- [ ] Enable A/C breaker
- [ ] Start A/C in cooling mode
- [ ] Monitor startup surge current
- [ ] Check running current (~12-18A)
- [ ] Verify compressor operation
- [ ] Monitor for 30 minutes

### Full Load Test
- [ ] Run all loads simultaneously
- [ ] Monitor battery voltage (>24V)
- [ ] Check charge current (positive)
- [ ] Verify alternator temperature
- [ ] Monitor inverter temperature
- [ ] Run for 1 hour minimum

## Shutdown Sequence Testing

### Timer Function Test
- [ ] Set timer to 30 seconds
- [ ] Turn key off
- [ ] Verify timer starts countdown
- [ ] Confirm Relay 1 at T+1s
- [ ] Confirm Relay 2 at T+3s  
- [ ] Confirm Relay 3 at T+5s
- [ ] Verify complete shutdown

### E-Stop Test
- [ ] Start system normally
- [ ] Press E-stop button
- [ ] Verify immediate engine stop
- [ ] Reset and restart system
- [ ] Document response time

### Load Shutdown Test
- [ ] Run with full load
- [ ] Initiate shutdown sequence
- [ ] Monitor for back-EMF issues
- [ ] Verify clean disconnection
- [ ] Check for error codes

## System Calibration

### Battery Monitor
- [ ] Synchronize to 100% SOC (fully charged)
- [ ] Verify current reading accuracy
- [ ] Check voltage display
- [ ] Test low voltage alarm
- [ ] Configure history settings

### Protection Settings
- [ ] Set low voltage disconnect (21V)
- [ ] Configure high voltage alarm (29V)
- [ ] Set over-temperature limits
- [ ] Program load management if available

## Documentation

### Record Keeping
- [ ] Document all settings
- [ ] Record battery date codes
- [ ] Note alternator serial number
- [ ] Log inverter configuration
- [ ] Create wiring diagram as-built
- [ ] Take photos of installation

### Label Installation
- [ ] Label all breakers
- [ ] Mark emergency stops
- [ ] Install operating instructions
- [ ] Post shutdown sequence card
- [ ] Label battery disconnect
- [ ] Mark high voltage warnings

## Operator Training

### Normal Operation
- [ ] Explain system overview
- [ ] Demonstrate startup procedure
- [ ] Show monitoring displays
- [ ] Explain charge indicators
- [ ] Review normal parameters

### Shutdown Procedures
- [ ] Demonstrate timer operation
- [ ] Explain shutdown sequence
- [ ] Practice E-stop use
- [ ] Review manual shutdown

### Troubleshooting
- [ ] Review alarm indicators
- [ ] Explain basic diagnostics
- [ ] Provide emergency contacts
- [ ] Review maintenance schedule

## Final Verification

### Performance Validation
- [ ] Stable 120VAC output confirmed
- [ ] Frequency within spec (60Hz)
- [ ] Full load operation verified
- [ ] Net positive charging confirmed
- [ ] Temperature limits acceptable
- [ ] No unusual noise/vibration

### Safety Check
- [ ] All guards in place
- [ ] Emergency stops functional
- [ ] Proper ventilation confirmed
- [ ] Fire extinguisher available
- [ ] First aid kit accessible
- [ ] Safety signage installed

### Sign-Off
- [ ] Installer signature: ________________
- [ ] Date completed: ________________
- [ ] Inspector signature: ________________
- [ ] Owner acceptance: ________________
- [ ] Warranty start date: ________________

## Post-Installation

### 24-Hour Check
- [ ] Return after 24 hours operation
- [ ] Check all connections for heat
- [ ] Verify battery water levels (if applicable)
- [ ] Review monitoring data
- [ ] Address any operator questions

### One-Week Follow-Up
- [ ] Check belt tension
- [ ] Inspect for loose connections
- [ ] Review battery charge cycles
- [ ] Verify shutdown sequence
- [ ] Update documentation as needed

## Maintenance Schedule Provided

- [ ] Daily inspection checklist delivered
- [ ] Weekly maintenance tasks explained  
- [ ] Monthly service points identified
- [ ] Annual service requirements documented
- [ ] Spare parts list provided
- [ ] Service contact information given

## Spare Parts Recommended

- [ ] Spare drive belts (2)
- [ ] Fuses - complete set
- [ ] Relay set for timer
- [ ] Battery terminal protectors
- [ ] NO-OX-ID compound
- [ ] Wire repair kit