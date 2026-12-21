# LUMENS MOTION 6.1
# FINAL HYBRID THERMAL-ELECTRIC POWERTRAIN
## LM-STX Custom Stirling Engine, Component Blueprints, Electrical Connections, Thermal Circuits, Solar Charging, Propulsion, 
Regeneration, and Vehicle Integration

**Program:** Lumens Motion  
**Engineering Version:** 6.1  
**Primary Engine:** LM-STX Sealed-Helium Free-Piston Stirling  
**Primary Energy Sources:** Solar-Thermal Collection, Photovoltaic Collection, Stored Thermal Energy  
**Electrical Storage:** Approximately 90 kWh usable battery target  
**Thermal Storage:** Approximately 300 kWh-thermal target  
**Generator Output:** 35–45 kWe target  
**Propulsion:** Four electric traction motors  
**Supervisory Controller:** EL-60

**Engineering status:** Integrated conceptual blueprint and design-development specification. Final manufacturing dimensions,
pressure ratings, electrical ratings, and performance require detailed engineering and prototype validation.

---

# PART I — THE FINAL VEHICLE ARCHITECTURE

## 1. The complete energy system

Lumens Motion 6.1 is a series-hybrid thermal-electric vehicle with multiple coordinated energy sources.

The vehicle uses stored solar-derived heat to operate the LM-STX Stirling engine. The engine generates electricity through its 
linear alternator. That electricity enters the high-voltage electrical system and can directly supply the propulsion motors, 
support auxiliary loads, or charge the battery when generation exceeds demand.

The battery also receives electricity from the photovoltaic skin and regenerative braking.

The thermal and electrical systems remain separate until the Stirling engine's linear alternator converts mechanical oscillation into electricity.

### 1.1 Primary thermal-to-electric pathway

SUNLIGHT  
→ Adaptive Solar-Thermal Skin / Optical Canopy  
→ Concentrating Optics  
→ SiC Solar Receiver  
→ SiC/Inconel Heat Exchanger  
→ Three-Zone Thermal Reservoir  
→ LM-STX Hot-Side Heat Exchanger  
→ Sealed Helium Stirling Cycle  
→ Free-Piston Movement  
→ Linear Alternator  
→ Active Rectifier  
→ High-Voltage DC Bus  
→ Motor Inverters  
→ Four Electric Motors  
→ Wheels

### 1.2 Photovoltaic pathway

SUNLIGHT  
→ Photovoltaic Skin  
→ Solar Maximum-Power-Point Tracker  
→ DC/DC Converter  
→ High-Voltage DC Bus  
→ Battery Charging or Direct Electrical Loads

This pathway operates while the vehicle is moving whenever the photovoltaic surfaces receive sufficient sunlight.

### 1.3 Regenerative braking pathway

WHEELS  
→ Traction Motors Operating as Generators  
→ Motor Inverters  
→ High-Voltage DC Bus  
→ Battery Charge Controller  
→ Battery

### 1.4 Thermal recovery pathway

LM-STX Heat Rejection  
→ Heat-Recovery Heat Exchanger  
→ ATEG  
→ Electrical DC/DC Converter  
→ High-Voltage or Auxiliary DC Bus

Remaining suitable intermediate-temperature heat  
→ LM-H2C Elastocaloric Cooling  
→ Electronics / Battery Cooling Assistance  
→ Final Heat-Rejection System

Unusable remaining heat  
→ Radiator  
→ Environment

### 1.5 The essential operating principle

The LM-STX does not need to charge the battery before the motors can use its electricity.

Its output can flow directly onto the DC bus.

The battery acts as an electrical buffer. It accepts surplus energy and supplies additional power when propulsion demand exceeds generator output.

This prevents unnecessary battery cycling and keeps the Stirling operating independently of wheel speed.

---

# PART II — LM-STX 6.1 CUSTOM STIRLING ENGINE

## 2. Complete engine assembly

The LM-STX is the central custom component of Lumens Motion.

It must be designed as a complete thermal-mechanical-electrical generator rather than as a conventional engine modified to fit the vehicle.

The intended design is a sealed-helium free-piston Stirling engine with opposed moving elements, a temperature-staged regenerator,
a high-temperature heater head, a cold-side exchanger, and integrated linear electrical generation.

The engine has no internal combustion, gasoline injection, exhaust system, conventional crankshaft, or conventional connecting-rod drivetrain.

Its working gas remains inside the sealed pressure boundary.

### 2.1 Engine component register

| No. | Component | Engineering purpose |
|---|---|---|
| STX-01 | Main pressure housing | Contains the sealed helium circuit |
| STX-02 | Expansion piston | Participates in the hot-side power cycle |
| STX-03 | Compression/displacer assembly | Moves working gas between temperature zones |
| STX-04 | Expansion space | Contains heated, expanding helium |
| STX-05 | Compression space | Contains cooled, compressed helium |
| STX-06 | SiC/Inconel heater head | Transfers heat into the working gas |
| STX-07 | Hot-side heat exchanger | Distributes heat uniformly |
| STX-08 | Multi-zone regenerator | Stores and returns heat during the cycle |
| STX-09 | Cold-side heat exchanger | Removes heat from the working gas |
| STX-10 | Linear alternator assembly | Converts reciprocating motion into electricity |
| STX-11 | Magnetic assembly | Provides the alternator's electromagnetic coupling |
| STX-12 | Coil and stator assembly | Produces electrical output |
| STX-13 | Flexure or gas-bearing support | Guides moving assemblies with controlled friction |
| STX-14 | Dynamic clearance and seal system | Maintains separation and limits leakage |
| STX-15 | Vibration-isolation mounts | Limits transfer of engine vibration |
| STX-16 | Helium charging connection | Provides controlled gas charging and service |
| STX-17 | Pressure instrumentation | Monitors working-gas pressure |
| STX-18 | Temperature instrumentation | Monitors hot, middle, and cold zones |
| STX-19 | Piston-position sensors | Measures stroke and movement |
| STX-20 | Engine controller | Controls operating frequency and alternator loading |
| STX-21 | Electrical output terminals | Connects the generator to power electronics |
| STX-22 | Emergency protection assembly | Detects unsafe operating conditions |

## 3. Engine cross-section blueprint

The first manufacturing drawing must show the engine in a longitudinal cross-section.

The proposed arrangement is an opposed free-piston architecture with the thermal spaces and regenerator arranged so that 
working gas travels between the hot and cold regions.

A conceptual gas-path arrangement is:

**Expansion region → hot-side passages → regenerator → cold-side passages → compression region.**

The actual port arrangement must be finalized using the selected kinematic architecture.

The drawing must identify:

1. Left-side expansion piston or power-piston assembly.
2. Right-side opposing moving assembly.
3. Hot expansion volume.
4. Cold compression volume.
5. Displacer or gas-transfer volume.
6. Heater head.
7. Hot-side heat exchanger.
8. Regenerator cartridge.
9. Cold-side heat exchanger.
10. Linear alternator magnetic assembly.
11. Electrical stator coils.
12. Flexure supports.
13. Pressure housing.
14. Helium charging port.
15. Position sensors.
16. Thermal-fluid inlet and outlet.
17. Structural mounting points.
18. Engine centerline.

The cross-section must also show that the thermal-transfer fluid and helium working gas occupy separate sealed passages.

**The heat-transfer fluid must never be confused with the helium working gas.** The helium stays sealed inside the engine;
the thermal circuit delivers heat to the heater head through a separate heat exchanger.

## 4. Opposed piston architecture

### 4.1 Expansion piston

The expansion piston participates in the pressure-volume cycle that converts thermal energy into mechanical movement.

Its movement must be coordinated with the working-gas pressure variation and the motion of the opposing element.

The design must specify:

- Piston diameter.
- Effective piston area.
- Stroke.
- Moving mass.
- Material.
- Thermal exposure.
- Clearance.
- Guidance method.
- Flexure stiffness, if used.
- Maximum permissible displacement.

### 4.2 Compression/displacer assembly

The displacer moves helium between the hot and cold regions.

It does not simply function as a second conventional power piston.

Its purpose is to control the distribution of working gas and establish the thermodynamic timing of the Stirling cycle.

The design must specify:

- Displacer diameter.
- Displacer length.
- Displacer stroke.
- Moving mass.
- Transfer passage area.
- Clearance.
- Thermal expansion allowance.
- Support arrangement.
- Relationship to the expansion piston.

### 4.3 Phase relationship

The moving assemblies must operate with a controlled phase relationship.

The phase is a critical design parameter because it determines how the gas moves between hot and cold spaces relative to expansion and compression.

It must be established through a coupled thermodynamic and dynamic model.

The final value must not be copied from an unrelated Stirling engine because the phase depends on the actual geometry, 
dead volumes, regenerator resistance, working pressure, and dynamic support.

## 5. Piston dynamics and operating specifications

The following parameters must appear on the engine design sheet.

| Parameter | 6.1 design requirement |
|---|---|
| Expansion piston bore | To be calculated |
| Compression/displacer bore | To be calculated |
| Expansion piston stroke | To be calculated |
| Displacer stroke | To be calculated |
| Moving piston mass | To be calculated |
| Displacer mass | To be calculated |
| Mean helium pressure | To be engineered |
| Helium charge quantity | To be calculated |
| Hot-side temperature | Set by selected storage medium and material limits |
| Cold-side temperature | Set by cooling-system capability |
| Operating frequency | Determined by coupled dynamic simulation |
| Piston phase | Determined by thermodynamic and dynamic optimization |
| Clearance volume | Minimized within safe manufacturing tolerances |
| Dead volume | Calculated and controlled |
| Maximum stroke | Defined by mechanical and electromagnetic limits |

These are not omissions to conceal. They are the essential unknowns that the 6.1 engineering drawings must resolve.

## 6. Helium working-gas system

The LM-STX uses a sealed helium working circuit.

The helium is not consumed during normal operation.

The pressure boundary must be engineered to contain the selected operating pressure throughout thermal cycling and service life.

Required parts:

- Helium charging valve.
- High-pressure charging connection.
- Pressure-rated housing.
- Pressure transducer.
- Pressure relief or engineered overpressure protection.
- Gas-compatible seals.
- Leak-test access.
- Service isolation.
- Pressure verification procedure.

The working pressure and helium charge must be selected after the swept volume, operating temperature, target power, and material limits are established.

The pressure vessel and hot-side components require professional pressure-boundary and fatigue analysis before fabrication.

## 7. Heater head and hot-side assembly

The heater head transfers stored thermal energy into the helium.

The selected material concept remains SiC/Inconel.

The design should separate the roles:

- SiC: high-temperature heat-transfer or receiver structure where suitable.
- Inconel-family alloy: pressure-bearing hot-side metallic structures where justified.
- Insulating ceramic: thermal separation between hot and cooler assemblies.
- Compatible joining and sealing materials: maintain containment across temperature changes.

Required components:

1. High-temperature heater head.
2. Heat-transfer passages.
3. Thermal-fluid jacket or heat exchanger.
4. High-temperature seals.
5. Insulating support structure.
6. Hot-side temperature sensors.
7. Thermal expansion accommodation.
8. Emergency heat-isolation mechanism.

The heater head must be sized for the actual thermal input required to sustain the LM-STX output target.

## 8. Multi-zone regenerator

The regenerator is the internal thermal-recovery core.

It captures heat from the working gas during one direction of flow and returns it during the opposite direction.

The final design must specify:

- Regenerator length.
- Cross-sectional area.
- Porosity.
- Hydraulic diameter.
- Material composition.
- Temperature zoning.
- Surface area.
- Thermal capacity.
- Pressure drop.
- Flow distribution.
- Retention structure.

The 6.1 design retains a staged regenerator rather than assuming one uniform material will perform equally well throughout the temperature gradient.

The candidate material stack must be selected using actual temperature, pressure, corrosion, thermal cycling, and flow requirements.

The regenerator must be optimized for thermal effectiveness without creating excessive pressure loss.

## 9. Cold-side heat exchanger

The cold-side exchanger maintains the cold-side temperature necessary for the Stirling cycle.

Required components:

- Cold-side gas passages.
- Coolant jacket.
- Coolant inlet and outlet.
- Coolant pump.
- Flow sensor.
- Temperature sensors.
- Pressure sensor.
- Heat-recovery outlet.
- Radiator connection.
- Emergency bypass.

The helium remains inside the sealed engine.

The liquid coolant circulates through a separate circuit.

The cold-side exchanger must be sized using the actual rejected heat from the LM-STX, not an assumed generic radiator capacity.

## 10. Linear alternator

The linear alternator is the primary mechanical-to-electrical converter.

The piston assembly moves relative to the electromagnetic stator.

This movement changes magnetic flux through the coil assembly and produces electrical power.

Required parts:

- Permanent magnet or suitable magnetic mover assembly.
- Stator.
- Copper windings.
- Magnetic return structure.
- Electrical insulation.
- Mechanical supports.
- Cooling provisions.
- Position feedback.
- Output terminals.
- Electromagnetic loading controller.

The alternator must be designed around the engine's actual stroke, moving mass, operating frequency, and force profile.

Its electrical load also influences piston motion.

The alternator controller must therefore coordinate electrical output and mechanical stability.

## 11. Engine power electronics

The linear alternator will produce variable-frequency electrical output.

It must not be connected directly to the vehicle battery.

The required conversion chain is:

Linear Alternator  
→ Generator Protection  
→ Active Rectifier  
→ DC-Link Capacitor  
→ DC/DC Power Converter  
→ High-Voltage DC Bus

Required components:

- Alternator-side voltage and current sensing.
- Active rectifier.
- DC-link capacitor bank.
- DC/DC converter.
- Overvoltage protection.
- Overcurrent protection.
- Isolation monitoring.
- Thermal monitoring.
- Generator control unit.
- Emergency electrical disconnect.

The DC/DC converter must regulate the generator output to the selected vehicle bus voltage.

The final voltage and current ratings depend on the chosen battery and traction system.

## 12. Engine startup, operation, and shutdown

The LM-STX must have a defined operating sequence.

**Startup**

1. Confirm pressure containment.
2. Verify piston-position sensors.
3. Verify hot-side and cold-side temperature sensors.
4. Verify coolant circulation.
5. Confirm electrical isolation and protection.
6. Establish the permitted thermal input.
7. Initiate controlled piston oscillation.
8. Verify stable operation.
9. Connect the alternator output through the controlled power electronics.

**Normal operation**

- Monitor piston stroke.
- Monitor frequency.
- Monitor helium pressure.
- Monitor hot-side temperature.
- Monitor cold-side temperature.
- Adjust electrical loading.
- Regulate heat input.
- Maintain safe coolant flow.

**Shutdown**

1. Reduce generator loading in a controlled manner.
2. Reduce or isolate thermal input.
3. Allow the engine to move toward a controlled stop.
4. Maintain cooling as required.
5. Verify safe temperature and pressure conditions.
6. Isolate electrical output.

**Emergency shutdown**

The engine must have independent protection against excessive piston travel, overpressure, excessive temperature, loss of cooling, and electrical faults.

The thermal source must have a safe defocusing, diversion, or isolation mechanism. Removing electrical load alone must never be assumed to make a hot Stirling engine safe.

---

# PART III — SOLAR-THERMAL COLLECTION AND THERMAL STORAGE

## 13. Adaptive solar-thermal skin

The body shell is an energy-collection surface as well as an aerodynamic structure.

It contains two separate collection technologies.

**Photovoltaic regions:** Convert sunlight directly into electricity.

**Thermal collection regions:** Collect and guide sunlight toward the thermal receiver.

Required components:

1. Photovoltaic cells.
2. Solar-thermal absorber surfaces.
3. Optical light guides.
4. Concentrating elements.
5. Protective transparent covers.
6. Thermal insulation.
7. Surface temperature sensors.
8. PV string wiring.
9. Solar junction boxes.
10. Maximum-power-point trackers.
11. Thermal routing controls.
12. Structural mounting interfaces.

The solar skin contributes energy while the vehicle travels, but its available power is limited by the actual exposed collection area and irradiance.

It is a range extender, not an assumed replacement for the main thermal generator.

## 14. Deployable solar canopy

The approximately 130 m² canopy remains the large-area collection system.

Required components:

- Deployable structural frame.
- Optical collector surface.
- Thermal collector channels.
- Photovoltaic regions where allocated.
- Actuation system.
- Deployment hinges.
- Locking mechanisms.
- Wind sensors.
- Position sensors.
- Emergency stow system.
- Thermal-fluid connection.
- Electrical connection.

The canopy is primarily a parked or controlled low-speed collection system unless a separate aerodynamic and structural design validates operation while moving.

It must not be assumed safe to deploy a large-area canopy at highway speed.

## 15. Adaptive concentrator

The concentrator directs collected sunlight toward the SiC receiver.

Required parts:

- Primary optical collector.
- Secondary concentrator.
- Light-guiding elements.
- Reflective surfaces.
- Receiver alignment mechanism.
- Defocusing mechanism.
- Position feedback.
- Solar tracking control.
- Overtemperature protection.

EL-60 monitors thermal-storage state and receiver temperature and requests the appropriate collection mode.

## 16. SiC thermal receiver

The SiC receiver converts concentrated sunlight into usable heat.

It must be physically isolated from the helium working circuit.

The receiver transfers heat into the storage circuit through a designed heat exchanger.

Required parts:

- SiC absorber.
- High-temperature enclosure.
- Optical entrance surface.
- Heat-transfer passages.
- Temperature sensors.
- Insulating structure.
- Thermal-fluid interface.
- Overtemperature protection.

## 17. SiC/Inconel transfer exchanger

This is the connection between the solar receiver and thermal storage.

It must transfer energy at the required rate without allowing the storage medium, receiver material, and Stirling working gas to mix.

Required parts:

- High-temperature heat exchanger.
- Thermal-fluid channels.
- Expansion accommodation.
- Pressure-rated fluid boundary.
- Temperature sensors.
- Flow sensors.
- Isolation valves.
- Thermal insulation.

## 18. Three-zone thermal reservoir

The existing 300 kWh-thermal target is retained.

The architecture consists of:

**High-temperature zone:** Supplies the LM-STX heater head.

**Intermediate-temperature zone:** Supports ATEG recovery, preheating, and the LM-H2C heat-actuation pathway where temperature conditions permit.

**Low-temperature zone:** Supports cabin heating, battery conditioning, and suitable thermal sinks.

The proposed materials remain:

- SiC structural or porous matrix.
- Graphite heat-spreading network.
- Encapsulated phase-change material.
- Multilayer high-temperature insulation.
- Containment structure.
- Thermal expansion allowances.

Required components:

1. Thermal-storage modules.
2. SiC matrix.
3. Graphite spreaders.
4. PCM containment capsules.
5. High-temperature insulation.
6. Intermediate-zone exchanger.
7. Low-temperature exchanger.
8. Thermal-fluid pumps.
9. Valves.
10. Flow sensors.
11. Temperature sensor arrays.
12. Pressure sensors where required.
13. Emergency thermal isolation.

The PCM chemistry must be selected only after the actual LM-STX temperature requirements are established.

The thermal reservoir must have sufficient heat-transfer capacity, not merely sufficient theoretical storage capacity.

---

# PART IV — COMPLETE ELECTRICAL POWERTRAIN

## 19. High-voltage battery

The battery retains the approximately 90 kWh usable target.

It is the main electrical buffer.

Required battery components:

- Battery cells.
- Module housings.
- Pack enclosure.
- Busbars.
- Battery management system.
- Cell voltage monitors.
- Temperature sensors.
- Main contactors.
- Precharge circuit.
- Current sensor.
- Pack fuse.
- Service disconnect.
- Isolation monitor.
- Thermal-management plates.
- Cooling connections.
- Crash protection.
- Venting and containment provisions appropriate to the selected chemistry.

The battery must be selected using required voltage, power, energy density, cycle life, thermal stability, and vehicle packaging.

A 90 kWh energy rating does not establish the battery's maximum discharge power. That must be specified separately.

## 20. Main high-voltage DC bus

The DC bus is the shared electrical highway.

It connects:

- LM-STX generator converter.
- Battery pack.
- PV converter.
- ATEG converter.
- Four traction inverters.
- Auxiliary converters.
- Charging and protection equipment.

Required parts:

1. DC bus conductors or laminated busbars.
2. Main contactors.
3. Precharge circuit.
4. DC-link capacitors.
5. Current sensors.
6. Voltage sensors.
7. Isolation monitoring.
8. Overcurrent protection.
9. High-voltage interlock.
10. Service disconnect.
11. Emergency shutdown circuit.
12. Enclosure and insulation.

All power sources must be controlled so that no converter drives the bus beyond its permitted voltage.

## 21. Battery charging and power conversion

The battery requires a bidirectional DC/DC interface or an appropriately designed direct-bus arrangement.

The final topology depends on whether the selected battery voltage matches the DC bus.

The charging interfaces must support:

- LM-STX surplus generation.
- Photovoltaic contribution.
- Regenerative braking.
- External charging, if included in the vehicle's final requirements.

The charging controller must coordinate with the battery management system.

Charging is limited by battery state of charge, temperature, cell voltage, and charge acceptance.

## 22. Four electric traction motors

The four-motor arrangement remains the primary propulsion design.

Each motor receives power from its own inverter or an appropriately engineered multi-channel inverter system.

Required components:

- Four traction motors.
- Four motor inverters or equivalent channels.
- Motor position sensors.
- Motor temperature sensors.
- Cooling circuits.
- Wheel-speed sensors.
- Motor mounting assemblies.
- Reduction gears if required.
- Half-shafts or integrated wheel-drive assemblies.
- Differential or torque-vectoring control logic where applicable.

The final design must determine whether the four motors are in-wheel, axle-mounted, or otherwise integrated.

The motors must be sized for:

- Continuous power.
- Peak power.
- Continuous torque.
- Peak torque.
- Maximum speed.
- Thermal limits.
- Efficiency.
- Regenerative operation.

The total motor power rating must be coordinated with battery peak power and generator continuous power.

## 23. Regenerative braking

The four traction motors can recover part of the vehicle's kinetic energy during deceleration.

Required components:

- Motor generator control.
- Inverter regeneration mode.
- DC-bus energy management.
- Battery charge-acceptance monitoring.
- Brake blending controller.
- Brake pedal sensors.
- Wheel-speed sensors.
- Conventional friction brakes.
- Stability and traction control integration.

The regenerative pathway is:

Motor → Inverter → DC Bus → Battery.

If the battery cannot accept additional energy, regeneration must be reduced and friction braking must provide the remaining braking force.

Regeneration must never compromise stopping distance or vehicle stability.

## 24. Auxiliary electrical system

The vehicle also requires a low-voltage electrical network.

Required components:

- High-voltage-to-low-voltage DC/DC converter.
- Low-voltage battery.
- EL-60 controller.
- Lighting.
- Sensors.
- Pumps.
- Fans.
- Valves.
- Displays.
- Communications.
- Safety systems.
- Control power distribution.

The low-voltage network must remain available for critical safety functions when the high-voltage traction system is isolated.

---

# PART V — THERMAL RECOVERY AND COOLING

## 25. ATEG thermal-electric recovery

The ATEG is installed downstream of the primary Stirling heat-conversion stage where a useful temperature gradient remains.

Required components:

- Thermoelectric modules.
- Hot-side heat exchanger.
- Cold-side heat exchanger.
- Thermal interface materials.
- Module clamping structure.
- Electrical wiring.
- DC/DC converter.
- Temperature sensors.
- Output monitoring.

The previous 5–8% recovery figure is a target for an appropriate residual heat stream, not a guaranteed conversion efficiency for the complete vehicle.

The ATEG must be bypassed when its output is less valuable than the additional thermal resistance, cooling demand, or pumping losses it introduces.

## 26. LM-H2C elastocaloric cooling

The LM-H2C concept remains part of the architecture, but its vehicle-scale cooling performance has not been demonstrated.

Its proposed parts include:

- TiNi shape-memory actuator film.
- TiNiFe elastocaloric refrigerant film.
- Mechanical coupling.
- Actuation frame.
- Strain-control mechanism.
- Heat input interface.
- Cold-side heat exchanger.
- Hot-side rejection exchanger.
- Temperature sensors.
- Cycle monitoring.
- Fatigue monitoring.
- Control electronics.

Its first intended applications are electronics and battery-pack edge cooling.

Cabin cooling remains a later research application, not a guaranteed capability.

The system must be compared against conventional liquid cooling and refrigeration to establish whether its net cooling benefit justifies its complexity.

## 27. Radiator and coolant system

The final heat-rejection system remains essential.

Required parts:

- Radiator.
- Coolant pump.
- Coolant reservoir.
- Expansion tank.
- Thermostatic or controlled valves.
- Fans.
- Coolant lines.
- Flow sensors.
- Temperature sensors.
- Leak detection.
- Emergency cooling mode.

Separate thermal circuits should be used where temperature and contamination requirements differ.

The final cooling system must handle sustained LM-STX output in hot weather and low-speed operation.

A zero-radiator mode can only be temporary when other thermal sinks are available.

---

# PART VI — CONTROL, SENSORS, AND CONNECTIONS

## 28. EL-60 supervisory controller

EL-60 coordinates the thermal and electrical energy systems.

It does not replace the dedicated motor controllers, battery management system, or LM-STX engine controller.

Its job is to determine how the available energy should be distributed.

Required interfaces:

- LM-STX engine controller.
- Battery management system.
- PV maximum-power-point controllers.
- ATEG converter.
- LM-H2C controller.
- Four motor controllers.
- Cooling controllers.
- Vehicle dynamics controller.
- Safety monitoring system.

## 29. Required sensor network

| Sensor group | Measurement |
|---|---|
| LM-STX | Piston position, frequency, pressure |
| LM-STX thermal | Heater head and cold-side temperature |
| Thermal reservoir | Temperature in each storage zone |
| Solar receiver | Receiver temperature and irradiance |
| Solar system | Canopy position and optical alignment |
| Battery | Voltage, current, cell temperature, SOC |
| DC bus | Bus voltage and current |
| Motors | Speed, temperature, torque estimate |
| Inverters | Temperature, current, fault status |
| Cooling | Coolant temperature, flow, pressure |
| Vehicle | Speed, acceleration, wheel speed |
| Braking | Brake demand and regenerative power |
| Environment | Ambient temperature and solar conditions |

## 30. Control and communication architecture

The system should use automotive-grade communication and safety practices.

Candidate interfaces include:

- CAN or CAN FD for vehicle control.
- Dedicated local engine-controller connections.
- High-voltage interlock circuits.
- Isolated sensor interfaces.
- Safety-rated shutdown paths.
- Diagnostic communications.

EL-60 must not be the only protection against overpressure, thermal runaway, excessive piston stroke, or high-voltage faults.

Independent safety mechanisms must remain available if the supervisory controller fails.

---

# PART VII — COMPLETE COMPONENT CONNECTION REGISTER

## 31. Thermal connections

| Source | Destination | Connection |
|---|---|---|
| Solar-thermal skin | Optical concentrator | Optical path |
| Deployable canopy | SiC receiver | Concentrated solar path |
| SiC receiver | Thermal exchanger | High-temperature thermal interface |
| Thermal exchanger | Thermal reservoir | Thermal-fluid circuit |
| High-temperature reservoir | LM-STX heater head | Controlled thermal circuit |
| LM-STX cold side | Heat-recovery exchanger | Separate coolant circuit |
| Heat-recovery exchanger | ATEG | Thermal interface |
| Intermediate heat stream | LM-H2C | Controlled thermal interface |
| LM-H2C | Heat rejection | Separate thermal circuit |
| Remaining heat | Radiator | Coolant circuit |

## 32. Electrical connections

| Source | Destination | Electrical connection |
|---|---|---|
| LM-STX linear alternator | Active rectifier | Variable-frequency AC |
| Active rectifier | DC/DC converter | Regulated DC link |
| Generator DC/DC | HV DC bus | Controlled DC |
| PV cells | MPPT | Solar DC |
| MPPT | HV bus or battery interface | Regulated DC |
| ATEG | DC/DC converter | Low-voltage variable DC |
| ATEG converter | DC bus or auxiliary bus | Regulated DC |
| Battery | HV DC bus | Bidirectional controlled power |
| HV DC bus | Motor inverters | High-voltage DC |
| Inverters | Four traction motors | Controlled multiphase AC |
| Motors | Inverters | Regenerative electrical output |
| Inverters | HV DC bus | Regenerative DC |
| HV bus | Low-voltage DC/DC | Low-voltage supply |
| Low-voltage bus | EL-60 and controls | Protected low-voltage DC |

## 33. Mechanical connections

| Component | Connection |
|---|---|
| Expansion piston | Flexure or engineered guidance |
| Displacer assembly | Flexure or gas-bearing support |
| Alternator mover | Piston mechanical interface |
| Alternator stator | Engine housing |
| Engine housing | Vibration-isolated structural mounts |
| Thermal reservoir | Structural mounting frame |
| Battery | Protected chassis enclosure |
| Motors | Axle or wheel-drive mounting structure |
| Canopy | Deployable frame and vehicle attachment |
| Radiator | Front or engineered airflow location |

---

# PART VIII — VEHICLE OPERATING MODES

## 34. Driving while sunlight is available

While travelling:

1. Photovoltaic skin produces electrical power.
2. The MPPT controller regulates PV output.
3. Electricity enters the DC bus or battery charging interface.
4. Thermal skin collects solar heat where the geometry and irradiance permit.
5. Available thermal energy is transferred into the thermal system.
6. The LM-STX supplies its scheduled electrical output.
7. The battery supplies or absorbs the difference between generation and demand.
8. The motors propel the vehicle.

The photovoltaic system can charge the battery while travelling, provided that solar production exceeds the electrical demand assigned
to charging and the battery can accept the energy.

The thermal collection system can replenish thermal storage while travelling if its receiver, optical geometry, and thermal-transfer
system support that operating mode.

The 130 m² canopy is a separate large-area collection system and should not be assumed deployed during ordinary highway driving.

## 35. Steady cruising

During cruising:

- LM-STX operates at its efficient thermal operating point.
- Generator output feeds the DC bus.
- Motors draw power through their inverters.
- Battery supplies only the required difference.
- EL-60 maintains battery reserve.
- Thermal recovery operates when beneficial.

## 36. Acceleration and climbing

During acceleration or climbing:

- Battery supplies additional electrical power.
- LM-STX continues its scheduled generation.
- Four motor controllers distribute torque.
- EL-60 monitors battery current and temperature.
- Generator output can be adjusted within its permitted response rate.

## 37. Braking and downhill travel

During braking:

- Motors recover kinetic energy.
- Inverters return electrical power to the DC bus.
- Battery receives energy within its charge limits.
- Friction brakes provide any additional braking required.
- EL-60 preserves battery charge-acceptance headroom where route information allows.

## 38. Parked solar charging

When parked:

- Deploy the solar canopy under safe conditions.
- Align the optical collector.
- Direct solar heat toward the receiver.
- Charge the thermal reservoir.
- Direct photovoltaic output to the battery.
- Monitor receiver and storage temperatures.
- Retract or defocus the collector under unsafe conditions.

---

# PART IX — THE FINAL ENGINEERING BLUEPRINT PACKAGE

## 39. Required manufacturing and integration drawings

The following drawing package defines the work required to move from concept to an engineering design.

| Drawing | Blueprint title | Main content |
|---|---|---|
| LM-001 | Complete vehicle energy architecture | All energy pathways |
| LM-002 | LM-STX longitudinal cross-section | Opposed pistons, helium spaces, heater, regenerator, alternator |
| LM-003 | LM-STX piston assembly | Bore, stroke, mass, clearances, supports |
| LM-004 | LM-STX helium pressure boundary | Housing, ports, pressure instrumentation |
| LM-005 | Heater head and hot-side exchanger | SiC/Inconel structure and thermal passages |
| LM-006 | Multi-zone regenerator cartridge | Material zones, flow area, geometry |
| LM-007 | Cold-side exchanger | Gas passages and coolant jacket |
| LM-008 | Linear alternator | Mover, stator, coils, magnetic circuit |
| LM-009 | Engine power electronics | Rectifier, DC link, DC/DC |
| LM-010 | Thermal storage assembly | SiC, graphite, PCM, insulation |
| LM-011 | Solar receiver and optical assembly | Concentrator, SiC receiver, alignment |
| LM-012 | Adaptive solar skin | PV and thermal collection layout |
| LM-013 | Deployable canopy | Frame, optics, actuation and safety |
| LM-014 | High-voltage distribution | DC bus, contactors, protection |
| LM-015 | Battery assembly | Modules, BMS, cooling and enclosure |
| LM-016 | Four-motor propulsion layout | Motors, inverters and mechanical mounting |
| LM-017 | Regenerative braking | Motor and electrical energy recovery |
| LM-018 | ATEG recovery assembly | Hot/cold interfaces and converter |
| LM-019 | LM-H2C cooling assembly | Films, actuation and heat exchangers |
| LM-020 | Cooling and radiator circuits | Pumps, valves, radiator and routing |
| LM-021 | EL-60 wiring and communications | Controllers, sensors and interfaces |
| LM-022 | Vehicle packaging | Mass distribution, mounting and clearances |
| LM-023 | Safety and emergency isolation | Electrical and thermal protection |
| LM-024 | Complete system wiring diagram | Every power and control connection |

## 40. Parameters that must be finalized before fabrication

The engine's missing numerical design parameters are:

- Piston bore.
- Piston stroke.
- Moving mass.
- Displacer dimensions.
- Mean helium pressure.
- Helium charge quantity.
- Operating frequency.
- Phase relationship.
- Expansion volume.
- Compression volume.
- Clearance volume.
- Regenerator geometry.
- Heater-head dimensions.
- Hot-side operating temperature.
- Cold-side operating temperature.
- Alternator voltage and current.
- Alternator continuous power.
- Alternator peak power.
- Pressure-housing material and wall design.
- Flexure stiffness.
- Vibration isolation.
- Coolant flow requirements.

The vehicle's missing numerical design parameters are:

- Final curb mass.
- Frontal area.
- Drag coefficient.
- Wheel and tire specifications.
- Motor continuous and peak power.
- Inverter ratings.
- Battery voltage.
- Battery peak discharge power.
- DC-bus voltage.
- Thermal-storage mass and volume.
- Thermal-fluid selection.
- Solar skin active area.
- Canopy deployment geometry.
- Radiator capacity.

These values must be calculated together. Selecting piston dimensions before determining the thermal input, output target, and engine operating 
conditions would create a drawing that looks complete but may not work.

---

# PART X — FINAL HYBRID THERMAL-ELECTRIC DESIGN

## 41. Consolidated architecture

The finalized 6.1 concept uses the following structure:

**Energy collection**

Adaptive solar-thermal skin, photovoltaic skin, optical concentrator, deployable solar canopy.

**Thermal conversion and storage**

SiC receiver, SiC/Inconel exchanger, three-zone SiC/graphite/PCM thermal reservoir, high-temperature insulation.

**Primary thermal generator**

LM-STX sealed-helium free-piston Stirling, expansion and compression spaces, opposed moving elements, multi-zone regenerator, heater head,
cold-side exchanger, linear alternator.

**Electrical conversion**

Active rectifier, generator DC/DC converter, high-voltage DC bus, battery interface, power protection.

**Electrical propulsion**

Approximately 90 kWh usable battery target, four traction motors, four inverter channels, regenerative braking, low-voltage DC/DC system.

**Thermal recovery**

ATEG, LM-H2C elastocaloric cooling concept, intermediate-temperature thermal storage, coolant loops, final radiator.

**Control and safety**

EL-60 supervisory controller, engine controller, BMS, motor controllers, sensor network, independent protection systems.

## 42. Energy architecture summary

The vehicle has two coordinated energy stores:

1. Approximately 300 kWh-thermal in the thermal reservoir.
2. Approximately 90 kWh usable electrical energy in the battery.

The Stirling converts a portion of the stored heat into electricity.

The battery buffers the electrical system.

Solar PV contributes electricity directly.

Solar thermal collection replenishes the thermal system.

Regenerative braking recovers part of the vehicle's kinetic energy.

ATEG recovers a portion of suitable residual heat.

LM-H2C is intended to use intermediate-temperature heat to provide supplementary cooling.

The radiator rejects heat that cannot be used elsewhere.

## 43. Important power and energy check

The 35–45 kWe generator target and 300 kWh-thermal storage target must be evaluated together.

For example, at 40 kWe and an assumed 45% heat-to-electricity efficiency:

\[
P_{\mathrm{thermal}}
=
\frac{40}{0.45}
=
88.9\ \mathrm{kW_{thermal}}
\]

A fully usable 300 kWh-thermal store would therefore support approximately:

\[
t=\frac{300}{88.9}=3.38\ \mathrm{hours}
\]

at that assumed continuous operating point, before accounting for storage losses, heat-transfer limits, reserve margins, and changing efficiency.

This is an illustrative calculation, not a measured LM-STX result.

It demonstrates why the thermal reservoir, engine output, solar replenishment, and vehicle consumption must be modeled as one system.

The approximately 300 kWh-thermal store does not equal 300 kWh of electrical energy.

Likewise, the battery cannot be assumed to receive enough surplus generator power to remain fully charged during every driving condition.

## 44. Final design statement

Lumens Motion 6.1 is a solar-assisted thermal-electric series-hybrid vehicle.

Its defining feature is the custom LM-STX sealed-helium free-piston Stirling generator.

The LM-STX is thermally supplied by the SiC-based thermal storage architecture and electrically coupled to the vehicle 
through a linear alternator, active rectifier, and controlled DC/DC converter.

The resulting electricity joins a shared high-voltage DC bus. The battery, photovoltaic system, generator, and
regenerative braking system all interact with this bus through appropriately controlled power electronics.

Four electric traction motors provide propulsion.

The thermal recovery system uses ATEG and the proposed LM-H2C cooling stage to extract additional value from suitable residual heat before final rejection.

EL-60 supervises the entire system.

**The final engineering direction is therefore:**

**SOLAR COLLECTION → THERMAL STORAGE → LM-STX STIRLING → LINEAR ELECTRICAL GENERATION → HIGH-VOLTAGE DC BUS → 
BATTERY BUFFER / FOUR ELECTRIC MOTORS → WHEELS → REGENERATIVE RECOVERY.**

With parallel photovoltaic charging, thermal replenishment, heat recovery, and controlled cooling.

**LUMENS MOTION 6.1 — ONE INTEGRATED THERMAL-ELECTRIC POWERTRAIN.**
see legal page Conceptual Development.md
Development of Lumens Motion has been supported by AI-assisted research, analysis, brainstorming, engineering exploration, technical organization, drafting, visualization, and iterative design review. AI systems, including OpenAI's ChatGPT

Lumens Motion 7.0 remains a conceptual engineering and prototype-development project. Its proposed efficiencies, range, thermal storage performance, and generator output must be established through thermodynamic calculations, component testing, and physical prototype validation.
