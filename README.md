# Drone-Swarm-Mapping
| ![OSHE Centauri Drone Prototype — View 1](docs/DroneImage1.JPG) | ![OSHE Centauri Drone Prototype — View 2](docs/DroneImage2.JPG) |
| :---: | :---: |

## Summary
**OSHE Drone Swarm Mapping** is a system of drones, mapping software, and communication technology aiming to become a low-cost alternative to commercial drone swarm mapping services. It uses the Centauri drone as a base, allowing users to build affordable, reusable drones specialized for drone swarm mapping that is compliant with FAA regulations. Data is then processed by the PyODM library, constructing an orthomosaic map for applications such as surveying large forests or farms.

## Bill of Materials (BOM)

**Platform:** Centauri Open-Source Quadcopter (Configuration D — Extended Antenna Mast)  
**Scope:** Onboard airframe electronics, propulsion, power conditioning, and FPV payload (USD)

### Component Schedule

| ID | Component | Specification / Role | Qty Req. | Order Qty | Pack Cost | Unit Cost | Ext. Cost | Notes |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **AV-01** | Raspberry Pi Pico | Main flight controller MCU (MicroPython) | 1 | 2 | $13.13 | $6.57 | $6.57 | Spare unit covers ground transceiver |
| **AV-02** | MPU-6050 IMU | 6-axis gyro/accelerometer (3.3V, CG mount) | 1 | 3 | $11.79 | $3.93 | $3.93 | 2 spares remaining from 3-pack |
| **AV-03** | HC-12 Wireless Module | 433 MHz UART telemetry & control radio (5V) | 1 | 1 | $9.49 | $9.49 | $9.49 | 2nd module needed for ground station |
| **AV-04** | TI.10.0111 Antenna | Taoglas 433 MHz mast antenna | 1 | 1 | $7.19 | $7.19 | $7.19 | Config D mast mount |
| **AV-05** | U.FL to SMA Coax Cable | 12" RF pigtail (HC-12 U.FL to mast antenna) | 1 | TBD | $7.99 | ≤ $7.99 | $7.99 | Pack qty TBD; billed at full pack cost |
| **PR-01** | Brushless Motors | 2300 KV quadcopter motors (4-pack) | 4 | 4 | $36.99 | $9.25 | $36.99 | Exact 1-build pack |
| **PR-02** | Propellers (2 CW, 2 CCW) | 5" tri-blade propellers | 4 | 8 | $18.99 | $2.37 | $9.50 | 8-pack yields 2 full flight sets |
| **PR-03** | ESCs | 2S–4S brushless Electronic Speed Controllers | 4 | 4 | $37.99 | $9.50 | $37.99 | Exact 1-build pack |
| **PW-01** | 4S LiPo Battery | 2S–4S flight pack (ref: 4S 3,300 mAh) | 1 | 1 | TBD | TBD | TBD | Price & capacity TBD |
| **PW-02** | XT60 Connector | Main battery discharge pigtail / connector | 1 | TBD | $7.99 | ≤ $7.99 | $7.99 | Pack qty TBD; billed at full pack cost |
| **PW-03** | LM2596 Buck Converter | Step-down regulator tuned to 5.0V | 1 | 10 | $12.99 | $1.30 | $1.30 | 9 spares remaining from 10-pack |
| **PW-04** | Decoupling Capacitors | 1× **10 µF** + 1× **0.1 µF** on 5V rail | 2 | TBD | TBD | TBD | TBD | Per Centauri power schematic |
| **PW-05** | Ferrite Beads | Inline EMI filter on 5V feed to HC-12 | 1–2 | TBD | TBD | TBD | TBD | Suppresses ESC/buck switching noise |
| **PS-01** | Voltage-Divider Resistors | 1× **100 kΩ** + 1× **22 kΩ** for VBAT ADC sense | 2 | TBD | TBD | TBD | TBD | Scales battery voltage for Pico ADC |
| **FP-01A** | AKK BA3 AIO *(Option 1)* | 5.8 GHz All-in-One FPV camera + VTX | 1 | 1 | $26.99 | $26.99 | $26.99 | Optional FPV payload (pick 01A or 01B) |
| **FP-01B** | Wolfwhoop WT03 *(Option 2)* | 5.8 GHz All-in-One FPV camera + VTX | 1 | 1 | TBD | TBD | TBD | Optional FPV payload (pick 01A or 01B) |

### Cost Summary

| Build Configuration | Single-Drone BOM Cost | Total Upfront Order Outlay | Notes |
| :--- | :---: | :---: | :--- |
| **Core Drone (Known Unit Splits)** | **$112.96** | $148.56 | Excludes U.FL cable, XT60, camera, and TBD items |
| **Core Drone (+ U.FL & XT60 Packs)** | **$128.94** | **$164.54** | Allocates full $7.99 pack cost to AV-05 & PW-02 |
| **Complete Build w/ Camera 1 (AKK BA3)** | **$155.93** | **$191.53** | Total priced hardware outlay |
| **Unpriced / TBD Allowances** | *+$35–$65 est.* | *+$35–$65 est.* | 4S LiPo battery, resistor/capacitor kits, ferrite beads |

### Additional Build Requirements (Not Listed Above)

- **3D-Printed Airframe:** ~164 g of PLA across 12 printed parts (Centauri Configuration D).
- **Wiring & Consumables:** 16 AWG silicone wire (battery/ESC power distribution), 22 AWG hookup wire (avionics/signals), 2.54 mm pin headers, double-sided foam tape (IMU vibration isolation), and zip ties.
- **FPV Power Lead:** JST-PH 2.0 pigtail to power the 5.8 GHz AIO camera/VTX from the regulated 5V rail.
- **Ground Control Transceiver:** 1× Raspberry Pi Pico (covered by the 2-pack in `AV-01`), 1× additional HC-12 433 MHz module, 1× CP2102 USB-to-UART adapter, and a PC with an Xbox controller.

## Methodologies

Our architecture follows a phased, open-source engineering approach—validating a single-drone prototype against quantitative hardware, mapping, safety, and regulatory targets before scaling to multi-drone swarm operations.

### 1. Airframe & Endurance Sizing
* **Platform Selection:** Evaluated candidate platforms against a **<$250** per-unit budget and outdoor survey capability. Rejected the **ESP-Fly** ($59.99; insufficient payload and expansion capacity) and **Crazyflie 2.1+** ($240.00; geared toward indoor micro-development) in favor of the open-source **Centauri** quadcopter ($191.53 upfront / ~$132.75 per-unit build cost), which provides a customizable 3D-printed frame and full FPV payload support.
* **Power & Flight-Time Validation:** Paired four **RS2205 2300 KV** brushless motors (~10 A nominal cruise draw per motor; 40 A total) with a **4S 3,300 mAh (14.8 V)** LiPo battery. This yields a theoretical endurance of **4.95 minutes** and a safe operational flight time of **4.21 minutes** (at 85% depth of discharge), satisfying our **≥ 4-minute** mission duration target.

### 2. Navigation & Photogrammetry Pipeline
* **Decoupled VINS and SfM Architecture:** Separated real-time flight navigation from high-resolution map generation. **Visual-Inertial Navigation Systems (VINS)** handle low-latency, short-term sparse localization for reactive pathfinding, while **Structure-from-Motion (SfM)** runs offline on recorded aerial footage to avoid onboard compute bottlenecks.
* **PyODM Selection & Verification:** Initially benchmarked `pyCOLMAP` for Python workflow simplicity, but transitioned to **PyODM (OpenDroneMap)** after `pyCOLMAP` produced sparse, low-accuracy reconstructions on single-camera aerial video. In bench validation, the PyODM pipeline exceeded project targets, achieving **0.17 pts/pixel** map clarity (vs. **0.01 pts/pixel** spec) and a mapping rate exceeding **10 m²/minute**.

### 3. Failure-Mode Mitigation & Swarm Reliability
* **Inertial & Optical Resilience:** Mitigated IMU bias and thermal drift using physical vibration-damping mounts alongside software calibration. To prevent flyaways over featureless terrain or during camera lens occlusion/motion blur, control logic freezes horizontal velocity and initiates a slow vertical descent.
* **Link, Power & Collision Safeguards:** Configured an automatic hover-and-slow-descent fail-safe upon Ground Control Station (GCS) signal loss, early landing triggers when high winds cause accelerated battery depletion, and generous spatial separation buffers (with future GPS integration) to prevent inter-drone collisions caused by telemetry latency.

### 4. Regulatory & Environmental Compliance
* **FAA Part 107 & Remote ID:** Because non-recreational mapping falls under FAA Part 107, each aircraft requires FAA registration (§107.13), Visual Line of Sight (VLOS) operation with a visual observer (§107.31, §107.33), and operational waivers (§107.205) to exceed the one-drone-per-pilot limit (§107.35) during swarm flights. Since the custom Centauri lacks built-in Remote ID (precluding BVLOS approval), flight testing is restricted to VLOS using either an external Remote ID broadcast module or an FAA-Recognized Identification Area (FRIA) such as Foix Field.
* **Ecological & Data Stewardship:** Designed mission parameters and fail-safes to minimize acoustic disturbance and rotor-downwash impact on canopy wildlife, prevent unrecoverable crashes that could leach LiPo battery contaminants into soil or waterways, and restrict access to high-resolution geospatial outputs that could expose sensitive habitats or private activity.

## Build & Setup Instructions

Deploying this system requires assembling the physical quadcopter hardware and configuring the ground-station photogrammetry pipeline. Follow the two guides below in order:

### 1. Drone Airframe & Flight Controller Assembly
- **Reference Guide:** [Centauri Open-Source Quadcopter Repository](https://github.com/TimHanewich/Centauri)
- **Overview & Purpose:** Our drone hardware is based on the Centauri flight platform (Configuration D). Follow this repository for the 3D-printable airframe STL files, mechanical assembly instructions, Raspberry Pi Pico wiring schematics, MicroPython flight firmware, and PC ground-transceiver setup. Complete this guide first to assemble, wire, and flash the quadcopter so it is flight-ready for aerial video capture.

### 2. Photogrammetry & Video-to-Map Pipeline
- **Reference Guide:** [PyODM Video-to-Map Pipeline (`photogrammetry/README.md`)](./photogrammetry/README.md)
- **Overview & Purpose:** Once survey footage is captured from the drone, use this pipeline to turn raw video into 3D point clouds (`.laz`, `.las`, `.ply`) and 2D orthomosaics (`.tif`). Follow this guide to set up Docker (and WSL 2 on Windows), start the local OpenDroneMap (`NodeODM`) processing container, install the Python environment (`pyodm`, `open3d`, `rasterio`), and run the frame-extraction, map-generation, and visualization scripts.

## Architecture & Diagrams

The diagrams below illustrate the onboard flight control software developed by the Centauri project, which runs in **MicroPython** on the **Raspberry Pi Pico (RP2040)** to stabilize the airframe and execute flight commands.

### Component & Module Diagram
Illustrates how the main flight-controller firmware interfaces with onboard hardware drivers and control modules—connecting the RP2040 core logic and PID stabilization controllers to the **MPU-6050 IMU** (I2C attitude sensing), **HC-12 transceiver** (UART command/telemetry link), **ADC battery sense circuit**, and **four brushless ESCs** (250 Hz PWM outputs).

![Centauri Flight Controller Component and Module Diagram](docs/ComponentAndModuleDiagram.png)

### Flight Controller Activity Diagram
Details the real-time execution flow from power-on through active flight:
1. **Boot & Calibration Sequence:** Immediately initializes motor PWM outputs to 0% throttle for safety and ESC arming, calibrates the MPU-6050 IMU while stationary, and pre-allocates reusable memory buffers to prevent MicroPython garbage-collection pauses in flight.
2. **250 Hz Control Loop (4 ms cycle):** Continuously reads incoming UART control packets, samples 6-axis gyroscope/accelerometer data, computes PID stabilization adjustments, mixes throttle and attitude outputs into per-motor PWM signals, transmits telemetry, and pads any remaining cycle time to maintain a deterministic 250 Hz loop rate.

![Flight Controller Main Loop Activity Diagram](docs/ActivityDiagram.png)
