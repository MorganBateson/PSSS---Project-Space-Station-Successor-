# Space Station Successor
## Functional Design — 1985 Concept

**Version:** 0.1 · reconstruction and new design  
**Intended audience:** computer simulation developer  
**Premise:** a standalone space station management game designed with the knowledge and computing capabilities of 1985.

### About this document

This is a fictional development brief, not a rediscovered original design document for Project: Space Station. The earlier limited static analysis of the D64 disk image provided clues about research, crew management, power, heat dissipation, space operations and system failures. The design below develops these into an independent game concept. The exact historical formulas, values, staffing requirements and rules have not been established. The copyright status of the source game has not been established either. No original code, screen layouts, text or artwork are reproduced.

## 1. Game objective

The player is the director of a national space programme. Working with limited financial resources, the player must build, crew and maintain an operational modular space station. The station serves as a platform for scientific experiments, technological development and commercial applications.

Success depends not only on the size of the station, but also on its safety, scientific output, reliability and financial viability. The player must continually make decisions about expansion, maintenance, transportation and research.

## 2. General gameplay flow

1. **Plan the mission:** define the objectives, available resources and desired research areas.
2. **Design the station:** select the required station modules, equipment and crew.
3. **Prepare transportation:** schedule launches and assemble payloads within mass and volume constraints.
4. **Build the station:** deliver components into Earth orbit, connect them and commission their systems.
5. **Operate the station:** manage power, cooling, life support, supplies and personnel capacity.
6. **Conduct research:** select projects, assign scientists and equipment, and monitor results.
7. **Resolve problems:** respond to equipment failures, space weather, shortages and medical incidents.
8. **Evaluate results:** assess scientific progress, financial performance and safety. Then plan the next expansion or resupply mission.

This cycle repeats throughout the mission. The player can pause simulation time to make decisions.

## 3. Space station construction

A station consists of physically connected components. Each component has a specific mass, purchase price, power requirement, heat output and operational purpose.

| Component | Purpose | Key dependencies |
|---|---|---|
| Docking module | Docking and connecting other components | Available docking port |
| Habitation module | Crew accommodation and daily living facilities | Power, life support |
| Laboratory | Conducting scientific research | Power, cooling, equipment and personnel |
| Emergency module | Temporary safe refuge during system failures | Independent limited reserves, accessibility |
| Communications module | Communication with ground control and data transmission | Power, communications link |
| Workshop | Repairs and maintenance | Tools, spare parts and personnel |
| Power module | Electricity generation using solar panels | Sunlight availability, technical condition |
| Radiator module | Dissipation of excess heat | Operational cooling system |
| Storage module | Storage of consumables and spare parts | Available storage capacity |

A module in Earth orbit does not automatically function as part of the station. Assembly, connection and commissioning are required.

## 4. Technical simulation

### 4.1 Electricity and solar panels

Solar panels generate electricity when they receive sufficient sunlight. Output varies with sunlight availability and the condition of the panels.

- Batteries provide power during periods in Earth's shadow and temporary reductions in output.
- Every operational module consumes electricity.
- When insufficient power is available, the player shuts down non-essential systems, such as experiments.
- Life support and emergency communications take priority.
- Adding laboratories generally increases power demand.

General calculation:

    Energy balance = energy generated + available battery energy − energy consumed

### 4.2 Heat and radiators

Electrical equipment and the crew generate heat. In the vacuum of space, excess heat must ultimately be radiated away through radiators.

    Excess heat = heat generated − heat dissipated

When excess heat persists, the temperature rises. Experiments must initially be curtailed; severe overheating may cause systems to fail. The player can add radiator capacity or temporarily reduce power consumption.

### 4.3 Life support and emergency facilities

The crew consumes oxygen, water and food. A habitable environment requires air circulation, carbon dioxide removal, temperature regulation and sufficient electrical power.

An emergency module provides additional protection when part of the station becomes uninhabitable. This module has limited capacity, emergency power and survival supplies. It gives the crew time to repair a fault or prepare for evacuation, but is not a permanent replacement for normal habitation facilities.

### 4.4 Earth orbit

The game uses a simplified orbital model. The selected orbit influences factors such as periods of sunlight, communications, exposure to space weather and transportation opportunities. A fully physics-based orbital model is not required. However, orbital manoeuvres and corrections consume propellant.

## 5. Launches and resupply

Spacecraft transport modules, crew, experiments and supplies. Every flight is subject to constraints involving mass, capacity, cost and available scheduling time.

A typical flight consists of preparation, launch, approach, docking, transfer and return. Adverse weather or technical problems may cause delays.

Extravehicular activities (EVAs) are required for certain assembly and repair tasks. The crew members performing them need suitable equipment, sufficient oxygen and adequate time. Interrupted tasks must be able to resume later.

## 6. Crew

Personnel have individual areas of expertise, such as aerospace engineering, biology, medicine, physics, materials science and communications.

The player allocates available working time to research, maintenance and station operations. Fatigue, illness, unavailable specialists and equipment failures reduce available capacity. A technician is not automatically qualified to lead every scientific experiment.

## 7. Scientific research programme

The scientific system is the central gameplay component. Research consists of projects with clearly defined objectives and predetermined requirements.

| Research field | Example | Potential requirements |
|---|---|---|
| Life sciences | Plant growth in microgravity | Biologist, growth chamber, laboratory |
| Medicine | Changes in the human body | Physician, measurement equipment, test subjects |
| Materials science | Crystal growth and materials formation | Materials scientist, experimental furnace, cooling |
| Astronomy | Observation of stars and the Sun | Astronomer, instruments, observation time |
| Earth observation | Studying oceans and vegetation | Imaging sensors, communications and processing capacity |
| Energy | Solar cell efficiency and degradation | Physicist, measurement equipment, power supply |
| Space technology | Reliability of mechanical systems | Engineer, workshop, measurement equipment |

### Research process

- Select a project.
- Provide suitable research facilities, equipment and specialists.
- Allocate funding, electrical energy and working time.
- Collect measurement data throughout the simulation period.
- Analyse the data and evaluate the outcome.
- Report the results and decide whether to pursue follow-up research.

Progress depends on available working time, expertise, equipment condition and the suitability of the operating environment. If resources are insufficient, the project is delayed or suspended. An experiment may also produce negative or inconclusive results. Scientific progress must not be based solely on random rewards.

Research findings may lead to improved technical systems, follow-up projects, publications or additional funding. Not every result has immediate commercial value.

## 8. Funding and risks

The player has a finite budget covering procurement, launches, salaries, operations, research and reserves. Every expansion also creates ongoing costs.

Possible incidents include:

- Failure of power generation, batteries or cooling systems.
- Damage caused by space debris or adverse space weather.
- Faulty research equipment and supply shortages.
- Medical problems and resupply delays.

The consequences depend on the player's preparedness, including available reserves, maintenance, redundant systems and qualified personnel. Whenever possible, warnings give the player time to intervene.

## 9. Development brief

Build the simulation as an integrated whole, with separate subsystems for time, financial management, station modules, power, heat, life support, transportation, personnel and research.

Use property tables for experiments and equipment. Gameplay should emerge from the relationships between these data structures. Avoid creating a separate, complex program for each experiment.

At every simulation time step:

1. Update orbital conditions and power generation.
2. Calculate system consumption, heat and supplies.
3. Check operational requirements and perform scheduled tasks.
4. Process research progress, events and costs.
5. Update the status and display relevant warnings.

Given the limited memory capacity of the Commodore 64, a step-based simulation with compact tables and simple calculation models is desirable. Simulation rules should remain independent of graphical presentation.

### Minimum deliverable

A playable mission in which the player can build a small station, balance power and heat, resupply the crew, conduct a scientific experiment and recover from a system failure.

## 10. To be determined

The exact simulation time scale, module capacities, prices, research durations, safety margins, power and heat values, incident probabilities, research requirements and success criteria remain open design decisions. These must be defined, tested and balanced before implementation. The desired level of scientific depth must also be determined without making the game unnecessarily complicated.

For Space Station Successor, this document provides a starting point for designing original, scientifically grounded subsystems. It is not a specification for recreating the original game.
