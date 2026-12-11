# STM32-Based Flight Controller PCB Design

A custom flight controller PCB designed from scratch using **KiCad**, built around the **STM32F722RETx** microcontroller. The project focuses on integrating motion sensing, altitude measurement, data logging, power management, and external connectivity into a single compact PCB.

The objective is to develop a functional flight controller hardware platform while gaining practical experience in circuit design, component selection, datasheet analysis, schematic development, PCB layout, routing, and hardware integration.

**Project Status: Work in Progress (WIP)**

The complete schematic has been designed, and all component footprints and 3D models have been assigned. The PCB layout and routing are currently undergoing refinement, with final board details and design verification still remaining.

---

## Project Overview

The flight controller is designed around an STM32 microcontroller that interfaces with multiple sensors and peripherals to provide the hardware foundation for flight-related data acquisition and control applications.

The design incorporates:

- An inertial measurement unit (IMU) for acceleration and gyroscope measurements.
- A barometric pressure sensor for altitude estimation.
- A microSD card interface for flight data logging and storage.
- Battery charging and power management circuitry.
- Separate 5V and 3.3V power regulation.
- USB Type-C connectivity for programming and communication.
- External connectors for interfacing with additional peripherals.

The project involves designing the complete electronic system, from the power supply circuitry to the microcontroller and sensor interfaces, followed by the development of a compact PCB layout.

---

## Hardware Components

The following are the primary components used in the design:

| Component | Part Number | Purpose |
|---|---|---|
| Microcontroller | STM32F722RETx | Main processing unit |
| IMU | ICM-20602 | Accelerometer and gyroscope measurements |
| Barometer | BMP280 | Atmospheric pressure and altitude estimation |
| Battery Charger | BQ25895RTW | Battery charging and management |
| 5V Regulator | TPS63060 | 5V power regulation |
| 3.3V Regulator | LMR51430 | 3.3V power regulation |
| Storage | MicroSD Card | Flight data logging |
| USB Connector | USB Type-C | Programming and communication |
| Crystal X1 | HC18 Vertical | External clock circuitry |
| Crystal X2 | Generic Crystal | External clock circuitry |

The design also includes supporting passive components such as resistors, capacitors, and inductors, along with reset and boot buttons, screw terminals, and external pin headers.

---

## Schematic Design

The complete circuit schematic has been developed in KiCad, with individual sections organized around their respective functions.

### Major Circuit Sections

- **Microcontroller Circuit:** STM32F722RETx with its power connections, decoupling capacitors, clock circuitry, reset, and boot configuration.
- **Power Management:** Battery charging circuitry and voltage regulation for the 5V and 3.3V supply rails.
- **Sensor Interfaces:** IMU and barometric pressure sensor connections to the microcontroller.
- **Data Storage:** MicroSD card interface for storing collected sensor and flight data.
- **USB Interface:** USB Type-C connector for programming and communication.
- **External Connections:** Headers and connectors for additional hardware interfaces.

The component connections and circuit implementation were developed with reference to individual component datasheets and recommended application circuits.

**Schematic Status: Complete**

---

## PCB Design & Layout

The schematic components have been transferred into the PCB editor, and the initial board layout has been developed.

### PCB Design Process

- Component footprint assignment and verification.
- Assignment of corresponding 3D models for PCB visualization.
- Initial component placement based on functional blocks.
- Placement optimization for better routing accessibility.
- Signal and power trace routing.
- PCB layer organization and ground plane planning.
- 3D visualization to inspect the physical arrangement of components.

All components currently have their respective footprints and 3D models assigned properly.

However, the PCB is still undergoing layout and routing refinement.

---

## Current Development Status

The project is not finalized yet. Most of the schematic and component preparation work is complete, while PCB layout and routing are still in progress.

### Completed

- Complete electrical schematic design.
- Component selection and integration.
- Datasheet-based circuit implementation.
- Footprint assignment for all components.
- 3D model assignment for all components.
- Initial PCB component placement.
- Initial PCB routing.

### Remaining Work

- Further refinement of component placement and overall PCB layout.
- Optimization and completion of signal and power routing.
- Resolution of the remaining **41 unrouted connections (ratsnest)**.
- Copper zone creation and filling.
- Ground plane refinement and connectivity verification.
- Final PCB outline design with curved edges.
- Addition of mounting holes.
- Custom PCB silkscreen design, including a personal logo.
- Final 3D inspection and design-rule checks (DRC).
- Preparation of manufacturing files (Gerber, BOM, and CPL).

---

The project is still in progress.
