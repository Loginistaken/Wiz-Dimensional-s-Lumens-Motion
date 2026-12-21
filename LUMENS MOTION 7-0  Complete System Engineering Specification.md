# LUMENS MOTION 7.0
## Complete System Engineering Specification
### Integrated Vehicle Architecture, Thermal-Electric Powertrain, Energy Management, Control Systems, Structural Engineering, and Prototype Development

**Development Version:** 7.0  
**Program:** Lumens Motion  
**Document Classification:** Conceptual Engineering and Prototype Development Specification  
**Development Objective:** Engineering Completion  
**Architecture:** Solar-Assisted Thermal-Electric Extended-Range Electric Vehicle  
**Primary Propulsion:** Four Electric Traction Motors  
**Primary Thermal Generator:** LM-STX Sealed-Helium Free-Piston Stirling Engine  
**Supervisory Controller:** EL-60

Introduction — LUMENS MOTION 7.0
A Hybrid Solar-Thermal Battery: Converting Heat into Motion
Lumens Motion is an early-stage engineering concept for a hybrid solar-thermal-electric vehicle that explores a different way of storing and using energy. Instead of depending entirely on a conventional battery, the proposed system combines solar energy collection, thermal energy storage, a Stirling engine, and electrical battery storage to provide power for vehicle propulsion. Its central idea is to capture energy from the Sun, preserve a portion of that energy as heat, and later convert the stored heat into electricity that can help drive the vehicle.

The process begins with a solar collection system that gathers sunlight and directs energy into two possible pathways: photovoltaic panels convert sunlight directly into electricity, while a solar-thermal receiver captures heat and transfers it into an insulated thermal storage unit. This creates a thermal energy reserve that can be used even when sunlight is no longer available. Unlike a conventional electrical battery, which stores energy electrochemically, this part of the system stores energy as heat.

When additional electrical power is needed, the LM-STX sealed-helium free-piston Stirling engine uses the stored heat to create a temperature difference between its hot and cold sides. This temperature difference causes the sealed helium working gas to expand and contract, producing controlled reciprocating piston movement. That mechanical movement drives a linear alternator, which converts the motion into electricity. In simple terms, the system follows a thermal-to-kinetic-to-electrical process: stored heat produces mechanical motion, and mechanical motion produces electrical power.

The electrical battery works alongside the thermal generator rather than being replaced by it. It stores electricity for acceleration, high-demand situations, and periods when the generator cannot supply enough power. Electricity from the Stirling generator and solar photovoltaic system can also contribute to the vehicle's electrical supply and battery charging when conditions permit. Four electric traction motors then use the available electricity to propel the vehicle, while regenerative braking can recover a portion of the energy normally lost during deceleration.

The proposed architecture also explores recovering otherwise wasted heat through an ATEG system and investigating an additional cooling approach through LM-H2C. An EL-60 supervisory controller is intended to coordinate solar collection, thermal storage, generator output, battery operation, cooling, and propulsion so that each subsystem operates within its engineering limits.

The central concept behind Lumens Motion 7.0 is to combine two forms of energy storage — thermal and electrical — into one coordinated vehicle powertrain. Solar energy is collected and stored, heat is converted into mechanical motion, mechanical motion becomes electricity, and electricity drives the wheels. The objective is to investigate whether this combination can extend electric-vehicle operating range, reduce dependence on battery discharge alone, and provide a practical alternative approach to hybrid vehicle energy management.

Lumens Motion 7.0 remains a conceptual engineering and prototype-development project. Its proposed efficiencies, range, thermal storage performance, and generator output must be established through thermodynamic calculations, component testing, and physical prototype validation.
---

# PROGRAM OVERVIEW

## 1. Purpose and Engineering Direction

Lumens Motion 7 represents the engineering-completion phase of the Lumens Motion vehicle architecture.

The objective of Version 7 is not to introduce another cycle of performance upgrades, increase the vehicle's claimed range, or add components without establishing their engineering purpose. Instead, this version consolidates the existing design into a technically coherent system with defined interfaces, energy pathways, component requirements, operating limits, control responsibilities, and a realistic route toward physical prototyping.

Lumens Motion is designed around an electric propulsion system supported by an integrated thermal-electric energy architecture. Rather than relying exclusively on conventional battery storage, the proposed vehicle combines solar collection, thermal energy storage, a sealed-helium Stirling conversion system, electrical energy storage, regenerative braking, and supplementary heat recovery.

The central design principle is that the vehicle's wheels are driven electrically. The thermal generator supplies electrical power to the high-voltage system, while the battery provides stored electrical energy for acceleration, transient loads, regenerative energy capture, and periods when generator output is insufficient.

The vehicle therefore requires two separate but coordinated energy systems:

1. A thermal-energy system that collects, stores, transports, and converts heat into electricity.
2. An electrical-energy system that stores, distributes, converts, and delivers electricity to the traction motors and auxiliary equipment.

The EL-60 supervisory controller coordinates these systems, ensuring that thermal generation, battery operation, propulsion demand, solar contribution, cooling, and energy recovery operate within defined engineering limits.

The 6.1 development program must establish whether the proposed architecture can meet its intended performance targets under realistic operating conditions.

No range, efficiency, power, or battery-life claim is considered demonstrated until supported by calculations and appropriate testing.

## 2. Established Lumens Motion 7.0 Design Baseline

The following values are retained as existing design targets for engineering evaluation.

| Parameter | Design baseline |
|---|---:|
| Thermal energy storage | Approximately 300 kWh-thermal |
| Usable electrical battery capacity | Approximately 90 kWh |
| LM-STX electrical output | 35–45 kWe target |
| Solar collection canopy area | Approximately 130 m² |
| Propulsion configuration | Four electric traction motors |
| Thermal generator | Sealed-helium free-piston Stirling |
| Electrical conversion | Linear alternator |
| Heat recovery | ATEG |
| Thermal management | LM-H2C |
| Supervisory control | EL-60 |
| Propulsion energy distribution | High-voltage DC bus |

These figures are development targets, not verified component specifications. In particular, the actual mass, volume, insulation requirements, operating temperatures, solar collection efficiency, and continuous generator output must be established before the design can be considered physically feasible.

The approximately 130 m² solar collection area is a major packaging and vehicle-integration constraint. It must be treated as a deployable or otherwise externally supported collection system unless a full vehicle geometry demonstrates that this area can be accommodated on the vehicle itself.

## 3. Existing Range Targets

The following original performance targets are retained for investigation.

| Vehicle speed | Intended range target |
|---|---:|
| 30 mph | 900 miles |
| 50 mph | 625 miles |
| 70 mph | 350 miles |

These targets require validation against aerodynamic drag, rolling resistance, drivetrain efficiency, auxiliary consumption, available thermal energy, solar contribution, and battery discharge.

The range model must not assume that the thermal generator operates continuously at maximum output unless its thermal source, heat-transfer capacity, cooling system, and fuel-free energy supply can sustain that operation.

The engineering program must also distinguish between:

- Battery-only range.
- Range supported by thermal-electric generation.
- Range supported by solar-electric contribution.
- Range supported by combined thermal, solar, and battery energy.
- Range under different environmental and driving conditions.

A valid range prediction must account for the total energy available to the vehicle rather than simply adding the nominal capacities of its energy-storage components.

---

# UPGRADE 1 — COMPLETE SYSTEM ENGINEERING SPECIFICATION

## 1.1 Integrated System Architecture

The first requirement of Lumens Motion 7.0 is a complete system-level engineering definition.

The vehicle must be treated as one integrated energy-conversion and propulsion system rather than a collection of independent inventions.

The primary architecture is:

Solar Collection System  
→ Solar-Thermal Receiver  
→ SiC Thermal Interface  
→ Thermal Energy Storage  
→ LM-STX Stirling Conversion System  
→ Linear Alternator  
→ High-Voltage DC Bus  
→ Inverters  
→ Four Electric Traction Motors  
→ Vehicle Wheels

The electrical battery connects to the high-voltage DC bus through an appropriately rated battery management and power-conversion system.

The photovoltaic portion of the solar collection system can supply electrical energy independently of the thermal conversion pathway.

Regenerative braking allows the traction motors to operate as generators during deceleration, returning recoverable electrical energy to the battery or another permitted DC-bus destination.

The thermal management architecture operates alongside the energy system:

LM-STX Heat Rejection  
→ Thermal Recovery Interface  
→ ATEG  
→ Supplementary Electrical Contribution

The remaining usable intermediate-temperature heat may be evaluated for use by the LM-H2C cooling architecture.

## 1.2 System Energy Domains

Lumens Motion contains four principal engineering domains.

**Thermal domain:** Solar heat collection, thermal transfer, heat storage, Stirling expansion and compression, regenerator operation, and heat rejection.

**Electrical domain:** Linear alternator output, rectification, DC-bus regulation, battery charging and discharging, inverter operation, and traction-motor power.

**Mechanical domain:** Free-piston movement, vibration isolation, thermal-system mounting, motor torque transmission, suspension, wheels, and vehicle structure.

**Control domain:** Sensor acquisition, thermal regulation, power scheduling, battery management, motor control, fault detection, and system coordination.

Each domain must have clearly defined interfaces with the others.

## 1.3 Engineering Interface Requirements

Every subsystem must have an interface specification identifying:

- Physical connections.
- Electrical connections.
- Thermal connections.
- Mechanical loads.
- Operating voltage and current.
- Operating temperature range.
- Maximum pressure and allowable pressure variation where applicable.
- Control signals.
- Sensor requirements.
- Failure conditions.
- Isolation and emergency shutdown requirements.
- Maintenance and inspection requirements.

No subsystem should be approved for integration until its interface requirements are sufficiently defined.

## 1.4 Energy Accounting

The energy model must track thermal and electrical energy separately.

For the electrical system:

\[
E_{\mathrm{electrical,out}}
=
E_{\mathrm{battery}}
+
E_{\mathrm{solar,PV}}
+
E_{\mathrm{generator}}
+
E_{\mathrm{regen}}
-
E_{\mathrm{losses}}
\]

Where:

- \(E_{\mathrm{electrical,out}}\) = electrical energy available for vehicle operation.
- \(E_{\mathrm{battery}}\) = energy supplied by the battery.
- \(E_{\mathrm{solar,PV}}\) = direct photovoltaic contribution.
- \(E_{\mathrm{generator}}\) = electrical energy supplied by the LM-STX and other electrical recovery systems.
- \(E_{\mathrm{regen}}\) = recovered braking energy.
- \(E_{\mathrm{losses}}\) = conversion, wiring, thermal, and distribution losses.

This equation represents an energy-accounting relationship. It does not imply that every source is simultaneously available or that all energy can be recovered.

The thermal system requires its own balance:

\[
Q_{\mathrm{in}}
=
Q_{\mathrm{stored}}
+
Q_{\mathrm{converted}}
+
Q_{\mathrm{rejected}}
+
Q_{\mathrm{losses}}
\]

Where:

- \(Q_{\mathrm{in}}\) = incoming thermal energy.
- \(Q_{\mathrm{stored}}\) = thermal energy retained in storage.
- \(Q_{\mathrm{converted}}\) = thermal energy transferred into the Stirling conversion process.
- \(Q_{\mathrm{rejected}}\) = heat intentionally rejected by cooling systems.
- \(Q_{\mathrm{losses}}\) = unavoidable thermal leakage and transfer losses.

The energy model must prevent double-counting. Heat cannot be counted as stored energy and then counted again as new energy when it is converted into electricity.

## 1.5 Required Engineering Deliverables

The completion of Upgrade 1 requires:

1. A master system block diagram.
2. A subsystem interface register.
3. A thermal-flow diagram.
4. An electrical power-distribution diagram.
5. A mechanical packaging diagram.
6. An operating-state definition.
7. A complete energy-accounting model.
8. A list of unverified engineering assumptions.
9. A subsystem verification plan.

**Completion criterion:** The entire Lumens Motion architecture can be described through consistent system boundaries, defined energy flows, and measurable subsystem requirements.

---

# UPGRADE 2 — LM-STX 7.0 ENGINE ENGINEERING

## 2.1 Engine Purpose

The LM-STX is the primary thermal-to-electrical conversion unit.

It is designed around a sealed-helium, free-piston Stirling configuration that converts an externally supplied temperature difference into mechanical oscillation and subsequently into electricity through a linear alternator.

Unlike a conventional internal-combustion engine, the proposed Stirling system does not require combustion inside the working chamber.

Its working gas is sealed inside the engine's pressure boundary.

The heat source is external to the helium working space, allowing the system to receive heat from the thermal storage architecture without burning fuel within the engine.

The engine must nevertheless maintain pressure integrity, temperature stability, controlled piston movement, and adequate heat-transfer capacity.

## 2.2 Working Gas and Pressure Boundary

The selected working gas is helium.

Helium is considered because of its favorable thermal conductivity and suitability for high-frequency gas-cycle machinery.

The final operating pressure must be determined through thermodynamic modeling, pressure-vessel analysis, fatigue assessment, seal design, and experimental testing.

The engine must include:

- A sealed working-gas enclosure.
- Pressure-rated expansion and compression spaces.
- Gas-compatible sealing surfaces.
- Controlled piston clearances.
- Thermal expansion allowances.
- Pressure and temperature monitoring.
- A safe depressurization or containment strategy where required.

The helium circuit must be designed to minimize leakage and maintain predictable thermodynamic behavior throughout the intended service life.

## 2.3 Free-Piston Configuration

The LM-STX uses a free-piston arrangement rather than a conventional crankshaft-driven piston system.

The principal moving components are:

**Power piston:** Responds to the pressure and temperature changes of the working gas and provides the primary oscillatory mechanical output.

**Displacer:** Moves working gas between the hot and cold regions, helping establish the required thermal cycle.

**Gas springs and mechanical springs:** Establish restoring forces and influence the natural operating frequency.

**Linear alternator interface:** Converts reciprocating movement into electrical energy.

The precise configuration, piston masses, stroke, spring rates, clearances, and resonant frequency remain engineering design variables.

Free-piston operation removes the conventional crankshaft and connecting-rod arrangement, but it does not remove the need for moving pistons, dynamic seals or clearances, vibration control, and fatigue-resistant mechanical components.

## 2.4 Stirling Thermodynamic Cycle

The Stirling cycle consists of four idealized processes:

1. Isothermal expansion at the hot-side temperature.
2. Constant-volume cooling through the regenerator.
3. Isothermal compression at the cold-side temperature.
4. Constant-volume heating through the regenerator.

The actual LM-STX cycle will depart from the ideal model because of pressure losses, imperfect heat transfer, regenerator inefficiency, mechanical friction, dead volume, and finite operating frequency.

The idealized thermal efficiency is:

\[
\eta_{\mathrm{Carnot}}
=
1-\frac{T_c}{T_h}
\]

Where:

- \(\eta_{\mathrm{Carnot}}\) = theoretical maximum heat-engine efficiency.
- \(T_c\) = absolute cold-side temperature in kelvin.
- \(T_h\) = absolute hot-side temperature in kelvin.

This is an upper thermodynamic limit, not the expected real engine efficiency.

Actual engine efficiency will be lower.

The engineering model must account for the temperature difference available across the engine, the effectiveness of the regenerator, gas-side heat transfer, and the mechanical and electrical conversion losses.

## 2.5 Heater Head and Hot-Side Assembly

The hot-side assembly transfers energy from the thermal storage system into the sealed helium working gas.

Candidate materials include:

- Silicon carbide for suitable high-temperature receiver and heat-exchange structures.
- Inconel-family alloys for pressure-bearing or high-temperature metallic components where appropriate.
- High-temperature ceramic insulation.
- Compatible joining and sealing materials.

The design must account for thermal shock, oxidation, material creep, differential expansion, pressure stress, and cyclic fatigue.

The SiC receiver should not be treated as automatically suitable for every pressure-bearing or structural application. Each material must be assigned a specific engineering role.

## 2.6 Regenerator

The regenerator is one of the most important efficiency-related components in the LM-STX.

It temporarily stores heat from the working gas during one portion of the cycle and returns that heat during the opposite portion.

Its design must balance:

- Thermal storage capacity.
- Heat-transfer surface area.
- Flow resistance.
- Pressure drop.
- Material stability.
- Thermal cycling durability.
- Gas compatibility.

The regenerator must be evaluated using transient thermal and fluid-flow modeling.

A regenerator that transfers more heat but produces excessive flow resistance may reduce overall engine performance.

## 2.7 Cold-Side Heat Exchanger

The cold-side assembly removes heat from the working gas to maintain the temperature difference required by the Stirling cycle.

It must be designed around the actual expected thermal load, coolant conditions, radiator performance, and environmental operating range.

The cold-side exchanger requires:

- Defined coolant flow.
- Pressure-drop limits.
- Temperature sensors.
- Leak detection.
- Thermal isolation.
- Service access.
- Protection against overheating.

The cold-side system is not an optional accessory. Its performance directly affects the engine's ability to sustain power.

## 2.8 Linear Alternator

The linear alternator converts reciprocating piston movement into electrical output.

Its design must establish:

- Magnetic circuit geometry.
- Coil configuration.
- Winding temperature limits.
- Magnet or magnetic-material selection.
- Air-gap tolerances.
- Electromagnetic force characteristics.
- Electrical insulation.
- Output voltage and frequency.
- Power electronics interface.

The alternator's electrical loading influences piston dynamics. Consequently, electrical control cannot be designed independently of the mechanical oscillator.

The engine controller must regulate electrical loading to prevent unstable movement, excessive stroke, or operation outside the intended resonant region.

## 2.9 Electromagnetic and Mechanical Control

The LM-STX must include an active control strategy for piston position and oscillation.

Required measurements include:

- Piston displacement.
- Oscillation frequency.
- Alternator voltage.
- Alternator current.
- Working-gas pressure.
- Hot-side temperature.
- Cold-side temperature.
- Engine vibration.
- Electrical output power.

The controller must be capable of limiting stroke, managing electrical loading, detecting abnormal motion, and shutting down or unloading the generator when necessary.

## 2.10 LM-STX Output Target

The existing 35–45 kWe target remains the design objective.

The required thermal input can be estimated using:

\[
Q_{\mathrm{in}}
=
\frac{P_e}{\eta_e}
\]

Where:

- \(Q_{\mathrm{in}}\) = required thermal input power.
- \(P_e\) = desired electrical output power.
- \(\eta_e\) = overall heat-to-electricity efficiency.

For example, if the electrical output target is 40 kW and the assumed overall conversion efficiency is 25%:

\[
Q_{\mathrm{in}}
=
\frac{40}{0.25}
=
160\ \mathrm{kW_{thermal}}
\]

This is an illustrative engineering assumption, not a measured LM-STX efficiency.

The actual efficiency must be determined through a realistic Stirling model and prototype testing.

**Completion criterion:** The LM-STX has a sufficiently detailed thermodynamic, mechanical, thermal, electrical, and control specification to support component-level design and fabrication planning.

---

# UPGRADE 3 — ENERGY-BALANCE AND PERFORMANCE MODEL

## 3.1 Purpose

The energy model determines whether the proposed vehicle architecture can support its intended operating range and performance.

This is the central validation activity of Lumens Motion 6.1.

The model must include all major energy sources, storage components, conversion stages, and loads.

The model must also distinguish between energy capacity and power capability.

Energy capacity determines how long a system can supply energy.

Power capability determines how quickly it can deliver energy.

A large thermal store does not automatically guarantee sufficient generator power. Likewise, a large battery does not guarantee that its inverter, wiring, or motors can deliver the required acceleration performance.

## 3.2 Thermal Storage

The current design includes approximately 300 kWh-thermal of thermal storage.

The stored energy is not directly equivalent to 300 kWh of electricity.

The electrical energy obtainable from thermal storage depends on the available temperature range, thermal conversion efficiency, generator power, heat-transfer limitations, and operating losses.

The basic storage relationship is:

\[
Q=mc_p\Delta T
\]

Where:

- \(Q\) = stored thermal energy.
- \(m\) = storage-medium mass.
- \(c_p\) = specific heat capacity.
- \(\Delta T\) = usable temperature change.

For a phase-change or other non-sensible-heat storage design, the energy model must include the appropriate latent heat or reaction enthalpy terms.

The storage system must be evaluated for:

- Mass.
- Volume.
- Operating temperature.
- Thermal conductivity.
- Insulation.
- Heat leakage.
- Charging time.
- Discharge rate.
- Thermal cycling.
- Containment and fire safety.
- Mechanical integration.

## 3.3 Battery Energy

The battery target remains approximately 90 kWh usable.

The battery must be sized and specified using:

- Cell chemistry.
- Nominal voltage.
- Maximum and minimum voltage.
- Usable state-of-charge window.
- Continuous discharge power.
- Peak discharge power.
- Charge acceptance.
- Thermal limits.
- Cycle life.
- Calendar life.
- Pack mass.
- Pack volume.
- Cooling requirements.

Battery capacity alone cannot establish vehicle range when the vehicle also uses a thermal-electric generator.

The battery is the electrical buffer, not an unlimited source of energy.

## 3.4 Vehicle Energy Consumption

The energy required to move the vehicle depends on road load.

The principal road-load components are:

- Aerodynamic drag.
- Rolling resistance.
- Grade resistance.
- Acceleration.
- Auxiliary loads.

Aerodynamic drag is estimated using:

\[
F_d=
\frac{1}{2}\rho C_d A v^2
\]

Where:

- \(F_d\) = aerodynamic drag force.
- \(\rho\) = air density.
- \(C_d\) = aerodynamic drag coefficient.
- \(A\) = vehicle frontal area.
- \(v\) = vehicle speed relative to the air.

Rolling resistance can be approximated by:

\[
F_r=C_{rr}mg
\]

Where:

- \(F_r\) = rolling-resistance force.
- \(C_{rr}\) = rolling-resistance coefficient.
- \(m\) = vehicle mass.
- \(g\) = gravitational acceleration.

The mechanical power required to overcome road load at constant speed is:

\[
P_{\mathrm{road}}=(F_d+F_r+F_g)v
\]

Where:

- \(P_{\mathrm{road}}\) = mechanical road-load power.
- \(F_g\) = grade-resistance force.
- \(v\) = vehicle speed.

The electrical system must supply additional power to account for motor, inverter, transmission, wiring, and auxiliary-system losses.

## 3.5 Total Electrical Demand

The traction and auxiliary demand must be calculated separately.

\[
P_{\mathrm{total}}
=
P_{\mathrm{traction}}
+
P_{\mathrm{auxiliary}}
+
P_{\mathrm{thermal}}
+
P_{\mathrm{control}}
\]

Where:

- \(P_{\mathrm{total}}\) = total electrical demand.
- \(P_{\mathrm{traction}}\) = electrical power required by the motors.
- \(P_{\mathrm{auxiliary}}\) = lighting, pumps, compressors, electronics, and other auxiliary loads.
- \(P_{\mathrm{thermal}}\) = electrical power consumed by thermal-management equipment.
- \(P_{\mathrm{control}}\) = control and monitoring-system demand.

The thermal term must not include the thermal energy entering the Stirling engine. It represents electrical loads associated with operating the thermal system.

## 3.6 Electrical Energy Available

The usable electrical energy over a driving interval is determined by:

\[
E_{\mathrm{available}}
=
E_{\mathrm{battery,usable}}
+
E_{\mathrm{generator}}
+
E_{\mathrm{PV}}
+
E_{\mathrm{recovery}}
\]

Where:

- \(E_{\mathrm{available}}\) = available electrical energy.
- \(E_{\mathrm{battery,usable}}\) = usable battery energy.
- \(E_{\mathrm{generator}}\) = electrical energy produced by the LM-STX.
- \(E_{\mathrm{PV}}\) = photovoltaic energy contribution.
- \(E_{\mathrm{recovery}}\) = additional recoverable electrical energy.

The calculation must deduct conversion and distribution losses and must respect the operating limits of each component.

The generator's energy contribution is:

\[
E_{\mathrm{generator}}=P_e t
\]

Where:

- \(E_{\mathrm{generator}}\) = generated electrical energy.
- \(P_e\) = generator electrical output.
- \(t\) = operating time.

At 40 kW of continuous electrical output, one hour of operation produces 40 kWh before downstream distribution losses.

That output is only available while sufficient thermal input and adequate cooling are maintained.

## 3.7 Range Calculation

A simplified range calculation is:

\[
R=\frac{E_{\mathrm{usable}}}{e_{\mathrm{mile}}}
\]

Where:

- \(R\) = predicted driving range in miles.
- \(E_{\mathrm{usable}}\) = usable electrical energy available in kWh.
- \(e_{\mathrm{mile}}\) = average electrical energy consumption in kWh per mile.

This equation is useful for preliminary range modeling but must be expanded to include changing generator output, solar contribution, road conditions, battery state of charge, temperature, and driving patterns.

## 3.8 The Three Range Cases

The engineering team must calculate at least three operating cases.

**Case A: Battery-only**

The vehicle operates from the usable battery without LM-STX contribution.

This determines the independent battery range.

**Case B: Thermal-electric operation**

The LM-STX supplies electricity from thermal storage while the battery buffers transient demand.

This determines the contribution of the thermal-electric system.

**Case C: Combined energy operation**

Solar-electric contribution, thermal-electric generation, battery energy, and regenerative braking operate together.

This determines the integrated vehicle range under specified environmental and driving conditions.

Each case must be evaluated at the three retained target speeds: 30 mph, 50 mph, and 70 mph.

## 3.9 Battery Life and Service Life

Battery life must be evaluated separately from driving range.

The battery's expected service life depends on:

- Cell chemistry.
- Average state of charge.
- Depth of discharge.
- Temperature.
- Charge and discharge rate.
- Calendar aging.
- Cycle aging.
- Cooling-system performance.
- Charging strategy.

The LM-STX may reduce battery cycling if it supplies a substantial portion of the average vehicle load.

However, this benefit cannot be assumed without a simulated and measured battery duty cycle.

**Completion criterion:** The energy model can predict power demand, thermal consumption, electrical production, battery state of charge, and range under defined operating conditions, with all assumptions and uncertainties documented.

---

# UPGRADE 4 — THERMAL MANAGEMENT AND COOLING

## 4.1 Purpose

The thermal architecture must collect, store, transfer, convert, recover, and reject heat safely.

Lumens Motion depends on maintaining a temperature difference across the LM-STX engine.

The thermal management system must therefore be designed as a central part of the powertrain.

The system cannot simply collect as much heat as possible. It must deliver heat at the correct temperature and rate while preventing excessive component temperatures.

## 4.2 Solar-Thermal Receiver

The solar receiver is the thermal interface between the collection system and thermal storage.

The existing architecture identifies silicon carbide as a candidate receiver material.

Its intended engineering role is to absorb concentrated solar energy and transfer heat into the storage system through an appropriately designed heat-transfer interface.

The receiver must be evaluated for:

- Solar absorptance.
- Thermal conductivity.
- Thermal shock resistance.
- Operating temperature.
- Surface degradation.
- Thermal expansion.
- Mounting stress.
- Optical concentration.
- Heat-transfer uniformity.

A receiver must also have an engineered method for limiting temperature during excessive solar input or low storage demand.

## 4.3 Thermal Energy Storage

The approximately 300 kWh-thermal storage target requires a complete storage-medium selection and containment design.

The final system must establish:

- Storage material.
- Operating temperature range.
- Storage mass.
- Storage volume.
- Thermal conductivity.
- Insulation thickness.
- Charging and discharge rates.
- Pressure requirements, if applicable.
- Thermal expansion allowances.
- Emergency temperature limits.

The storage system must be thermally isolated from the passenger compartment, battery, wiring, and combustible materials.

The final design must also account for crash loads, vibration, and containment integrity.

## 4.4 ATEG Heat Recovery

The ATEG system is intended to recover a portion of otherwise rejected heat and convert it into supplementary electrical energy.

The ATEG must be connected only where a useful temperature difference is available.

Its output depends on:

- Hot-side temperature.
- Cold-side temperature.
- Thermal contact resistance.
- Module characteristics.
- Electrical loading.
- Cooling capacity.
- Temperature stability.

The ATEG should be treated as a supplementary recovery system.

It must not be counted as an independent source of energy because its output originates from heat already entering or leaving another part of the vehicle.

Its contribution must be recorded as recovered energy within the overall energy balance.

## 4.5 LM-H2C Elastocaloric Cooling

The LM-H2C concept is intended to provide an additional thermal-management pathway.

The proposed architecture uses a shape-memory-alloy actuator, identified as TiNi, and a separate elastocaloric refrigerant element, identified as TiNiFe in the concept.

The actuator supplies mechanical strain to the active refrigerant element.

The refrigerant undergoes a temperature change associated with its elastocaloric response.

The cooling system must be engineered around the actual material response rather than assuming that every TiNi or TiNiFe alloy provides suitable cooling performance.

The materials require experimental characterization for:

- Stress-strain behavior.
- Transformation temperature.
- Elastocaloric temperature change.
- Fatigue resistance.
- Thermal conductivity.
- Actuation force.
- Required mechanical work.
- Cycle frequency.
- Long-term degradation.

The design must also quantify the electrical or mechanical energy required to operate the actuator.

The system must not be described as producing free cooling.

Its net cooling performance must account for the energy consumed by actuation, pumps, controls, and heat rejection.

## 4.6 Cooling Applications

Potential cooling applications include:

- Battery pack temperature regulation.
- Inverter and power-electronics cooling.
- Generator cold-side support.
- Electronics temperature stabilization.
- Cabin thermal assistance.

These are proposed applications, not established performance capabilities.

The LM-H2C system must be evaluated against conventional liquid cooling and refrigeration alternatives to determine where it provides a genuine engineering advantage.

## 4.7 Radiator and Final Heat Rejection

All heat that cannot be recovered or retained must ultimately be rejected.

The cooling system requires appropriately sized heat exchangers, radiators, coolant passages, fans or pumps where needed, and airflow paths.

The final radiator system must be evaluated under:

- High ambient temperatures.
- Low vehicle speed.
- High generator output.
- Long-duration operation.
- Climbing conditions.
- High battery demand.
- Restricted airflow.

The thermal system must remain stable even when the vehicle is stationary or operating at low speed.

## 4.8 Thermal Safety

Required protection includes:

- Independent overtemperature monitoring.
- Thermal runaway detection where relevant.
- Pressure monitoring.
- Coolant leak detection.
- Thermal isolation.
- Emergency shutdown.
- Safe heat-dump capability.
- Failure-resistant control behavior.

**Completion criterion:** All major thermal pathways have defined temperature limits, heat-transfer requirements, cooling loads, and safe heat-rejection strategies.

---

# UPGRADE 5 — ELECTRICAL PROPULSION AND POWER DISTRIBUTION

## 5.1 Electric Propulsion Architecture

Lumens Motion uses four electric traction motors.

The vehicle is designed to deliver propulsion torque electrically rather than mechanically coupling the LM-STX to the wheels.

This architecture allows the thermal generator and battery to operate as coordinated electrical sources.

The motors receive power through inverters connected to the high-voltage DC bus.

The final motor arrangement must be determined through vehicle packaging, traction requirements, suspension design, and control strategy.

## 5.2 High-Voltage DC Bus

The high-voltage DC bus is the central electrical distribution system.

It connects:

- Battery system.
- LM-STX linear alternator conversion electronics.
- Solar photovoltaic power electronics.
- Traction inverters.
- Auxiliary DC converters.
- Regenerative braking pathways.
- Electrical protection and isolation equipment.

The bus must be designed around the maximum continuous and transient electrical power requirements.

The final voltage must be selected after motor, inverter, battery, and generator specifications are established.

The design must include:

- Main contactors.
- Precharge circuit.
- Current monitoring.
- Voltage monitoring.
- Isolation monitoring.
- Overcurrent protection.
- DC fault protection.
- Service disconnect.
- Emergency shutdown.
- High-voltage interlock.

## 5.3 Battery System

The approximately 90 kWh usable battery remains the baseline.

The battery should be designed as a managed energy buffer that supplies power when demand exceeds generator output and accepts recovered energy when charging conditions permit.

The battery management system must monitor:

- Cell voltage.
- Cell temperature.
- Pack current.
- State of charge.
- State of health.
- Insulation condition.
- Cell imbalance.
- Charging limits.
- Discharge limits.

The battery must have a thermal management system independent of assumptions about the LM-H2C concept until the latter has been experimentally validated.

## 5.4 Four-Motor Traction System

The four motors provide the vehicle's propulsion.

The engineering model must define:

- Continuous power per motor.
- Peak power per motor.
- Continuous torque.
- Peak torque.
- Operating speed.
- Efficiency map.
- Cooling requirements.
- Inverter compatibility.
- Wheel torque distribution.
- Regenerative braking capability.

The motors must be evaluated as a coordinated system.

The total peak motor power must not exceed the combined electrical supply capability without a clearly defined battery-buffer strategy.

## 5.5 Regenerative Braking

During deceleration, the traction motors can operate as generators.

The recovered electrical energy is routed through the inverter and braking-control architecture toward the DC bus and battery.

The amount recovered depends on:

- Vehicle speed.
- Vehicle mass.
- Deceleration rate.
- Motor operating efficiency.
- Battery state of charge.
- Battery charge acceptance.
- Tire-road traction.
- Brake-system limitations.

Regenerative braking cannot recover all of the vehicle's kinetic energy.

Mechanical braking remains necessary for emergency stops, low-speed stopping, high braking demand, and conditions where regenerative braking is unavailable.

## 5.6 Power Management

The DC bus must be capable of supporting changing power demands.

During acceleration, the battery can supplement LM-STX output.

During steady cruising, the controller can schedule generator output to meet average electrical demand and maintain battery reserve.

During braking, recovered energy can charge the battery if its state of charge and temperature permit.

During low-demand operation, generator output may be reduced or suspended if the engine and thermal system support that operating mode.

## 5.7 Electrical Protection

The electrical architecture must include:

- High-voltage isolation.
- Ground-fault detection.
- Arc-fault risk assessment.
- Overcurrent protection.
- Short-circuit protection.
- Thermal protection.
- Emergency isolation.
- Safe maintenance procedures.
- Appropriate cable shielding and routing.

The electrical system must also be designed to avoid electromagnetic interference with sensors, control electronics, communications, and motor feedback systems.

**Completion criterion:** The battery, DC bus, alternators, inverters, traction motors, and regenerative braking architecture have coordinated electrical ratings and protection requirements.

---

# UPGRADE 6 — EL-60 SUPERVISORY CONTROL SYSTEM

## 6.1 Purpose

EL-60 is the supervisory control architecture responsible for coordinating the vehicle's energy systems.

Its role is not to replace the specialized controllers inside the battery, motors, inverters, or engine.

Instead, EL-60 coordinates their operation through defined interfaces.

The system must monitor energy availability, propulsion demand, thermal conditions, battery state, solar contribution, and component health.

## 6.2 Control Architecture

The EL-60 architecture should be organized into functional layers.

**Layer 1 — Sensor Acquisition**

Collects measurements from the vehicle's electrical, thermal, mechanical, and environmental sensors.

**Layer 2 — State Estimation**

Estimates battery state of charge, thermal storage state, available generator capacity, energy consumption, and system condition.

**Layer 3 — Energy Management**

Determines how much energy should be supplied by the battery, LM-STX, photovoltaic system, and recoverable energy pathways.

**Layer 4 — Component Control**

Issues operating requests to the battery management system, generator controller, cooling controller, and motor-control systems.

**Layer 5 — Safety Supervision**

Monitors abnormal conditions and applies protective responses.

## 6.3 Required Sensors

The system requires appropriate monitoring of:

- Battery voltage.
- Battery current.
- Cell temperatures.
- Battery state of charge.
- DC-bus voltage.
- DC-bus current.
- Motor temperatures.
- Motor speed.
- Motor torque estimates.
- Inverter temperatures.
- LM-STX piston position.
- LM-STX oscillation frequency.
- Helium working-gas pressure.
- Hot-side temperature.
- Cold-side temperature.
- Thermal-storage temperature distribution.
- Coolant temperatures.
- Coolant flow.
- Solar receiver temperature.
- Ambient temperature.
- Vehicle speed.
- Acceleration.
- Wheel speed.
- Brake demand.

Sensor accuracy, update rate, redundancy, and failure detection must be specified for each measurement.

## 6.4 Operating Modes

EL-60 must support defined operating modes.

**Startup mode:** Checks system condition, establishes electrical readiness, verifies safety interlocks, and determines whether generator operation is permitted.

**Solar collection mode:** Monitors available solar energy and directs thermal and photovoltaic energy through their respective pathways.

**Thermal charging mode:** Transfers available solar heat into thermal storage while maintaining temperature limits.

**Generator operation mode:** Commands the LM-STX to produce electricity within its allowable thermal and mechanical operating envelope.

**Cruising mode:** Coordinates generator output and battery contribution to meet average vehicle demand.

**Acceleration mode:** Allows the battery to supplement generator output when additional power is required.

**Regenerative braking mode:** Coordinates motor generation and battery charge acceptance.

**Low-energy mode:** Protects the battery reserve and adjusts nonessential loads where appropriate.

**Thermal protection mode:** Reduces or stops heat input and generator operation when thermal limits are approached.

**Emergency mode:** Isolates affected high-voltage or thermal systems according to the safety design.

## 6.5 Energy Scheduling

EL-60 must schedule generator operation based on predicted demand and available thermal energy.

The control strategy should avoid unnecessary generator cycling while preventing the battery from being depleted below its protected reserve.

A simplified battery energy relationship is:

\[
\frac{dE_b}{dt}
=
P_{\mathrm{charge}}
-
P_{\mathrm{discharge}}
-
P_{\mathrm{loss}}
\]

Where:

- \(E_b\) = stored battery energy.
- \(P_{\mathrm{charge}}\) = electrical power entering the battery.
- \(P_{\mathrm{discharge}}\) = electrical power leaving the battery.
- \(P_{\mathrm{loss}}\) = battery-related losses.

The actual control model must account for charge and discharge efficiency, state-of-charge limits, and temperature-dependent restrictions.

## 6.6 Predictive Control

A future development objective is predictive energy management.

EL-60 may use route information, elevation data, vehicle speed, and historical consumption to estimate upcoming demand.

For example, if the vehicle is approaching a long uphill section, the controller may maintain sufficient battery reserve to provide the additional transient power.

If the vehicle is approaching a long descent, it may adjust the energy schedule to preserve battery charge acceptance for regenerative braking.

Predictive control must operate within the safety limits of the component controllers.

## 6.7 Fault Management

The controller must identify and classify faults.

Fault categories include:

- Sensor failure.
- Thermal overtemperature.
- Pressure abnormality.
- Battery abnormality.
- Electrical isolation fault.
- Motor or inverter fault.
- Cooling-system failure.
- Generator instability.
- Communication failure.

Each fault must have a defined response, including warning, power reduction, subsystem isolation, or controlled shutdown.

Critical safety functions should not depend solely on a single general-purpose supervisory computer.

Independent hardware protection and component-level safety controllers are required where appropriate.

**Completion criterion:** EL-60 can monitor system condition, coordinate normal operation, manage energy flow, and respond safely to foreseeable faults.

---

# UPGRADE 7 — SOLAR CANOPY AND COLLECTION SYSTEM

## 7.1 Purpose

The solar system provides two possible energy pathways:

1. Solar-thermal energy for the thermal storage system.
2. Photovoltaic electricity for the DC bus and battery.

The architecture must distinguish these pathways because they use different conversion processes and have different efficiency, temperature, and packaging requirements.

## 7.2 Solar Collection Area

The existing design target is approximately 130 m² of solar collection area.

This is a substantial collection area and must be treated as a major vehicle-design requirement.

The 6.1 engineering program must determine whether the area is provided by:

- A deployable canopy.
- A vehicle-integrated external collection structure.
- A stationary or parking collection arrangement.
- A combination of vehicle-mounted and external collection surfaces.

The system must not assume that 130 m² of collection surface fits on a conventional passenger-car body.

A deployable structure introduces additional mechanical mass, wind loading, structural requirements, stability concerns, and deployment constraints.

## 7.3 Solar-Thermal Collection

The thermal collection pathway uses solar radiation to deliver heat to the receiver.

The receiver transfers thermal energy into the storage system.

The engineering model must account for:

- Incident solar irradiance.
- Collection area.
- Optical efficiency.
- Absorptance.
- Reflective losses.
- Receiver temperature.
- Thermal transfer efficiency.
- Environmental heat losses.
- Shading.
- Orientation.
- Solar angle.

The theoretical incident solar power is:

\[
P_{\mathrm{solar}}=G A
\]

Where:

- \(P_{\mathrm{solar}}\) = incident solar power.
- \(G\) = solar irradiance.
- \(A\) = collection area.

The useful thermal power is lower:

\[
P_{\mathrm{thermal,useful}}
=
G A \eta_{\mathrm{opt}}\eta_{\mathrm{thermal}}
\]

Where:

- \(\eta_{\mathrm{opt}}\) = optical collection efficiency.
- \(\eta_{\mathrm{thermal}}\) = thermal transfer efficiency.

Both efficiencies must be measured or modeled for the final collection design.

## 7.4 Photovoltaic Contribution

The photovoltaic portion supplies electrical power directly.

Its contribution depends on:

- Cell technology.
- Active cell area.
- Solar irradiance.
- Cell temperature.
- Orientation.
- Shading.
- Conversion electronics.
- Wiring losses.

Photovoltaic output must be calculated separately from thermal collection.

The system must not count the same incident solar energy as both fully available thermal energy and fully available photovoltaic energy.

The allocation of solar collection area between the two technologies must be specified.

## 7.5 Collection Control

The collection system must include controls for:

- Orientation.
- Deployment.
- Retraction.
- Solar tracking where justified.
- Thermal overload protection.
- Wind protection.
- Emergency stow.
- Receiver temperature regulation.

The collection system must be designed for real-world weather conditions.

A high-wind condition, heavy precipitation, snow accumulation, or mechanical deployment fault must not create an unsafe vehicle condition.

## 7.6 Environmental Performance

Solar collection must be modeled for different conditions:

- Direct sunlight.
- Cloud cover.
- Seasonal changes.
- Different geographic latitudes.
- Morning and evening collection.
- Parking orientation.
- Vehicle movement.
- Shade from surrounding structures.

The system's energy contribution must be reported in kWh per day or kWh per operating interval under clearly defined conditions.

A collection area alone does not establish daily energy production.

**Completion criterion:** The solar architecture has defined collection geometry, optical and electrical pathways, thermal interfaces, deployment strategy, environmental limits, and realistic energy-production estimates.

---

# UPGRADE 8 — CHASSIS, PACKAGING, STRUCTURAL ENGINEERING, AND SAFETY

## 8.1 Purpose

The vehicle must be physically engineered to accommodate its energy systems.

The thermal storage, engine, battery, cooling equipment, power electronics, solar collection structure, and four traction motors create substantial packaging and structural requirements.

A design that is thermodynamically feasible may still be unsuitable as a vehicle if its mass, dimensions, center of gravity, crash structure, or thermal isolation requirements cannot be satisfied.

## 8.2 Vehicle Layout

The vehicle layout must account for:

- Passenger compartment.
- Battery pack.
- LM-STX generator.
- Thermal energy storage.
- Solar receiver.
- Thermal insulation.
- Radiator and cooling equipment.
- Inverters.
- DC-bus distribution.
- Four traction motors.
- Suspension.
- Brakes.
- Steering.
- Structural members.
- Service access.

The thermal storage and generator must be mounted with appropriate structural support and vibration isolation.

The battery must be protected from high-temperature components.

The cooling system must have sufficient airflow and service access.

## 8.3 Mass Distribution

The vehicle's total mass must include every major component.

A preliminary mass register must be established for:

- Chassis.
- Body panels.
- Glass.
- Passenger seating.
- Battery.
- Thermal storage.
- Storage containment.
- LM-STX assembly.
- Alternator and power electronics.
- Solar collection structure.
- Motors.
- Inverters.
- Cooling system.
- Suspension.
- Wheels and tires.
- Wiring and coolant.
- Safety equipment.

The total mass must be used in the vehicle road-load model.

The design must also establish axle loads and center-of-gravity position.

## 8.4 Thermal Isolation

The thermal storage system and heater assembly must be isolated from the passenger compartment and temperature-sensitive electronics.

The isolation design must consider:

- Heat conduction.
- Radiant heat.
- Airflow.
- Insulation degradation.
- Thermal expansion.
- Fire resistance.
- Structural mounting.
- Crash damage.

A failure of the thermal enclosure must not create an uncontrolled hazard for occupants.

## 8.5 Structural Integration

The chassis must support the mass and loads generated by the powertrain and collection system.

The engineering analysis must include:

- Static loading.
- Dynamic loading.
- Road vibration.
- Suspension loads.
- Braking loads.
- Cornering loads.
- Thermal expansion.
- Fatigue.
- Mounting stresses.
- Crash loads.

The deployable solar structure requires a separate structural and stability analysis.

It must not be assumed that a lightweight canopy can safely support large collection surfaces without accounting for wind forces and deployment geometry.

## 8.6 Vehicle Safety

The safety architecture must include:

- Occupant protection.
- High-voltage isolation.
- Battery containment.
- Thermal containment.
- Fire detection and mitigation.
- Emergency shutdown.
- Mechanical braking.
- Steering integrity.
- Crash-compatible component mounting.
- Electrical service isolation.
- Safe maintenance access.

The vehicle must retain conventional safety-critical functions even if the advanced energy system becomes unavailable.

The vehicle must be able to enter a safe state after a fault.

## 8.7 Serviceability

The design should permit inspection and replacement of major components without requiring complete vehicle disassembly.

Service access must be provided for:

- Battery modules.
- Power electronics.
- Cooling equipment.
- Stirling engine assembly.
- Pressure monitoring.
- Thermal storage interfaces.
- Solar collection mechanisms.
- Electrical protection equipment.

**Completion criterion:** The full vehicle packaging concept has a mass budget, structural layout, thermal isolation strategy, safety plan, and maintenance strategy.

---

# UPGRADE 9 — PROTOTYPE DEVELOPMENT AND TESTING ROADMAP

## 9.1 Purpose

The final upgrade converts the conceptual architecture into a staged engineering development program.

Lumens Motion 6.1 must not attempt to build the entire vehicle before its major subsystems have been validated.

The preferred development sequence is to test components individually, integrate compatible subsystems, and gradually progress toward a complete vehicle.

## 9.2 Stage 1 — Engineering Simulation

Before fabrication, complete the following:

- LM-STX thermodynamic model.
- Thermal storage model.
- Heat-transfer model.
- Linear alternator model.
- Battery energy model.
- Motor and inverter model.
- Solar collection model.
- Vehicle road-load model.
- Thermal-management model.
- EL-60 control simulation.
- Vehicle mass and packaging model.

The simulation must identify the most uncertain assumptions and the components most likely to limit performance.

## 9.3 Stage 2 — Component-Level Testing

Individual components should be tested before integration.

**LM-STX component testing**

Evaluate the heater head, regenerator, cold-side exchanger, piston dynamics, pressure integrity, and linear alternator.

**Thermal storage testing**

Measure storage capacity, heat leakage, charging rate, discharge rate, and thermal cycling behavior.

**ATEG testing**

Measure electrical output under defined hot-side and cold-side conditions.

**LM-H2C testing**

Measure actual elastocaloric temperature change, cooling capacity, mechanical input, electrical consumption, and fatigue behavior.

**Battery and power electronics testing**

Verify safe voltage, current, thermal behavior, charging, discharge, and protection functions.

**Solar system testing**

Measure optical collection, thermal output, photovoltaic output, and environmental response.

## 9.4 Stage 3 — LM-STX Bench Prototype

The first integrated prototype should be a stationary LM-STX test rig.

It should include:

- Sealed helium working circuit.
- Hot-side heat exchanger.
- Regenerator.
- Cold-side heat exchanger.
- Free-piston assembly.
- Linear alternator.
- Mechanical support.
- Pressure monitoring.
- Temperature monitoring.
- Electrical load bank.
- Independent emergency shutdown.

The initial objective is to establish stable operation and measure actual thermal-to-electrical conversion performance.

The 35–45 kWe target should be treated as a later performance milestone, not a required first-test result.

The first prototype should establish safe and repeatable operation at lower power before progressing toward the full target.

## 9.5 Stage 4 — Integrated Thermal-Electric Test Rig

After the LM-STX has demonstrated stable operation, integrate it with the thermal storage and power electronics.

This test rig must demonstrate:

- Thermal storage charging.
- Thermal storage discharge.
- Stable heat transfer.
- Generator output control.
- Electrical conversion.
- Heat rejection.
- Battery charging.
- System shutdown.
- Fault response.

The objective is to prove that the thermal and electrical systems can operate together.

## 9.6 Stage 5 — Electrical Propulsion Test Platform

The battery, DC bus, inverters, and four motors should be tested on an electrical propulsion platform.

The platform must establish:

- Motor torque.
- Motor efficiency.
- Power demand.
- Inverter temperature.
- Regenerative braking.
- Battery behavior.
- DC-bus stability.
- Control response.
- Fault handling.

The traction system should be validated independently of the LM-STX.

This makes it possible to establish the actual electrical demand of the vehicle before combining it with the thermal generator.

## 9.7 Stage 6 — EL-60 Hardware Integration

The EL-60 supervisory controller should be introduced after the component controllers and communication interfaces have been defined.

Testing must verify:

- Sensor acquisition.
- State estimation.
- Energy scheduling.
- Operating-mode transitions.
- Battery protection.
- Thermal protection.
- Generator control.
- Emergency response.
- Communication failure handling.

Safety-critical functions must remain protected by independent controls where required.

## 9.8 Stage 7 — Vehicle Integration

The first vehicle integration should use validated components and a conservative operating envelope.

The initial vehicle must prioritize:

- Structural integrity.
- Electrical safety.
- Thermal safety.
- Cooling.
- Braking.
- Steering.
- Low-speed operation.
- Controlled propulsion testing.

The solar collection system should be integrated only after its structural and deployment design has been validated.

## 9.9 Stage 8 — Controlled Road Testing

Road testing must begin in a controlled environment.

Testing should progress through:

1. Stationary electrical checks.
2. Low-speed propulsion.
3. Low-speed braking and regeneration.
4. Thermal generator operation.
5. Integrated energy management.
6. Moderate-speed testing.
7. Extended-duration operation.
8. Controlled range testing.

The vehicle must not enter public-road testing until applicable safety, registration, and regulatory requirements have been satisfied.

## 9.10 Stage 9 — Performance Validation

The original range targets must be evaluated using measured data.

The validation program must record:

- Vehicle speed.
- Distance.
- Battery energy consumption.
- Battery state of charge.
- LM-STX electrical output.
- Thermal storage state.
- Solar electrical contribution.
- Solar thermal contribution.
- Regenerative energy.
- Auxiliary consumption.
- Ambient temperature.
- Vehicle mass.
- Elevation changes.
- Road conditions.

The results must be used to calculate actual energy consumption per mile.

The 30 mph, 50 mph, and 70 mph range targets should only be considered achieved when supported by repeatable tests or a validated model based on measured subsystem performance.

## 9.11 Prototype Milestone Definitions

**Milestone A — Component Feasibility**

Individual components demonstrate safe operation within their intended operating conditions.

**Milestone B — LM-STX Functional Prototype**

The Stirling engine demonstrates controlled and repeatable thermal-to-electrical conversion.

**Milestone C — Integrated Energy System**

Thermal storage, LM-STX, battery, power electronics, and cooling operate together.

**Milestone D — Propulsion Integration**

The electrical powertrain operates as a coordinated four-motor system.

**Milestone E — Vehicle Demonstrator**

A complete vehicle platform operates under controlled testing conditions.

**Milestone F — Performance Validation**

The vehicle's range, efficiency, power, reliability, and service-life characteristics are measured and compared with the design targets.

**Completion criterion:** Lumens Motion has a documented and achievable path from engineering simulation through component validation, integrated testing, vehicle demonstration, and performance verification.

---

# FINAL SYSTEM INTEGRATION — LUMENS MOTION 6.1

## A. Complete Energy Architecture

The complete proposed architecture is organized into the following sequence.

**Solar Energy Collection**

The collection system receives solar radiation and separates the available energy into thermal and photovoltaic pathways.

**Thermal Conversion and Storage**

The thermal receiver transfers collected heat into the approximately 300 kWh-thermal storage system.

**Thermal-to-Electric Conversion**

The LM-STX converts stored thermal energy into reciprocating mechanical energy and then electrical output through its linear alternator.

**Electrical Distribution**

The high-voltage DC bus receives energy from the generator, battery, photovoltaic system, and regenerative braking pathway.

**Electrical Propulsion**

The inverters distribute electrical power to four traction motors.

**Energy Recovery**

Regenerative braking returns a portion of the vehicle's kinetic energy to the battery. ATEG recovery converts a portion of suitable rejected heat into additional electricity.

**Thermal Regulation**

The LM-H2C concept is evaluated as a supplementary cooling technology, while conventional engineered cooling and heat rejection remain necessary design provisions.

**Supervisory Coordination**

EL-60 monitors and coordinates the complete architecture, including operating modes, energy scheduling, component limits, and fault response.

## B. Critical Engineering Questions That Must Be Resolved

The following questions define the most important remaining technical work.

1. Can the approximately 300 kWh-thermal storage system be packaged within an acceptable vehicle mass and volume?
2. Can the LM-STX produce 35–45 kWe continuously at a realistic thermal input and cooling load?
3. Can the solar collection system deliver sufficient daily energy under real environmental conditions?
4. Is the approximately 130 m² collection system physically practical as a vehicle-mounted or deployable structure?
5. Can the 90 kWh usable battery meet transient propulsion demand without excessive discharge or thermal stress?
6. Can the four motors meet the intended acceleration, cruising, and regenerative-braking requirements?
7. Can ATEG recovery provide a useful net electrical contribution after accounting for heat-transfer and cooling requirements?
8. Can LM-H2C achieve a useful net cooling capacity after actuator energy and heat rejection are included?
9. Can the complete vehicle meet the original range targets after accounting for mass, aerodynamic drag, road load, conversion losses, and auxiliary consumption?

These questions are not reasons to abandon the architecture. They are the engineering questions that must be answered before its performance can be established.

## C. Design Integrity Rules

Lumens Motion 6.1 must follow these rules throughout development:

- Do not increase the battery capacity simply to preserve an unsupported range estimate.
- Do not count stored thermal energy as if it were stored electrical energy.
- Do not count recovered heat as a new independent energy source.
- Do not assume perfect Stirling conversion efficiency.
- Do not assume solar collection operates at peak output continuously.
- Do not treat regenerative braking as complete energy recovery.
- Do not describe untested LM-H2C cooling performance as established.
- Do not represent the 35–45 kWe LM-STX target as measured output.
- Do not represent the 30, 50, and 70 mph range figures as demonstrated results.
- Do not introduce additional components without defining their engineering purpose, energy cost, mass, and interfaces.

Every major engineering claim must have a calculation, a documented assumption, a component specification, or an experimental result supporting it.

---

# LUMENS MOTION 6.1 — FINAL DEVELOPMENT OBJECTIVE

The purpose of Version 6.1 is to bring the entire Lumens Motion architecture into engineering alignment.

The solar collection system, thermal storage, LM-STX Stirling engine, linear alternator, ATEG recovery, LM-H2C cooling concept, 90 kWh battery, high-voltage DC bus, four electric motors, regenerative braking, and EL-60 supervisory controller must operate as a coordinated system.

The most important result of this development phase will not be another theoretical range increase or a larger collection of advanced components.

It will be a complete engineering specification capable of being examined, calculated, simulated, fabricated in stages, and tested against measurable requirements.

The original performance targets remain part of the development program. They will be retained until the energy model and physical tests establish which targets are achievable.

**Lumens Motion 6.1 is the engineering-completion version: one integrated vehicle architecture, nine coordinated engineering-development areas, and one measurable path toward a working prototype.**

### DEVELOPMENT PRINCIPLE

**The best engineering upgrade is the one that turns a proposed capability into a measurable, testable, and reproducible result.**

### LUMENS MOTION
**Engineering Completion — Version 6.1**

Development of Lumens Motion has been supported by AI-assisted research, analysis, brainstorming, engineering exploration, technical organization, drafting, visualization, and iterative design review. AI systems, including OpenAI's ChatGPT AND Eric Lindau
