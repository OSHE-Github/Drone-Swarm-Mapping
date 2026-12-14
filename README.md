# Drone-Swarm-Mapping

| ![OSHE Centauri Drone Prototype — View 1](docs/DroneImage1.JPG) | ![OSHE Centauri Drone Prototype — View 2](docs/DroneImage2.JPG) |
| :---: | :---: |

## Table of Contents
1. [Project Description](#project-description)
2. [Methodology in Brief](#methodology-in-brief)
3. [Bill of Materials (BOM)](#bill-of-materials-bom)
4. [Tools Used](#tools-used)
5. [Assembly Instructions](#assembly-instructions)
6. [Characterization Data](#characterization-data)
7. [Sponsors & Acknowledgements](#sponsors--acknowledgements)
8. [References](#references)

---

## Project Description
**OSHE Drone Swarm Mapping** is an open-source aerial mapping platform integrating low-cost quadcopter hardware, long-range telemetry, and automated photogrammetry software to serve as an accessible alternative to expensive commercial drone-swarm surveying services. Built on the 3D-printable **Centauri** quadcopter architecture, the system enables users to construct affordable, modular, and reusable survey drones designed with FAA Part 107 operational compliance in mind. Aerial video captured during flight is processed locally through a Docker-backed **PyODM (OpenDroneMap)** pipeline to reconstruct high-density 3D point clouds and 2D orthomosaic maps for agricultural, forestry, and land-surveying applications.

---

## Methodology in Brief

Our engineering process followed a phased, open-source development methodology—validating a single-drone prototype against quantitative cost, endurance, mapping-quality, safety, and regulatory specifications before scaling to multi-drone swarm operations.

### 1. Airframe Selection & Endurance Sizing
* **Platform Selection:** Candidate airframes were evaluated against a **<$250** per-unit budget and outdoor payload capability. We rejected the **ESP-Fly** ($59.99; insufficient payload and expansion capacity) and **Crazyflie 2.1+** ($240.00; geared toward indoor micro-development) in favor of the open-source **Centauri** quadcopter, which offers a customizable 3D-printed airframe, MicroPython flight controller, and full FPV payload support.
* **Power & Flight-Time Validation:** Pairing four **RS2205 2300 KV** brushless motors (~10 A nominal cruise draw per motor; 40 A total) with a **4S 3,300 mAh (14.8 V)** LiPo battery yields a theoretical maximum endurance of **4.95 minutes** and a safe operational flight time of **4.21 minutes** (at 85% depth of discharge), meeting our **≥ 4.0-minute** flight-time requirement.

### 2. Decoupled Navigation & Photogrammetry Architecture
* **VINS vs. SfM Split:** To avoid onboard compute bottlenecks on the Raspberry Pi Pico microcontroller, real-time localization and high-resolution mapping are decoupled. **Visual-Inertial Navigation Systems (VINS)** are designated for low-latency, short-term pathfinding, while **Structure-from-Motion (SfM)** runs offline on recorded aerial video.
* **Photogrammetry Engine Selection:** We initially benchmarked `pyCOLMAP` for Python workflow simplicity, but transitioned to **PyODM (OpenDroneMap)** after `pyCOLMAP` generated sparse, low-accuracy point clouds from single-camera aerial video.

### 3. Failure-Mode Mitigation & Swarm Reliability
* **Inertial & Optical Resilience:** Physical vibration-damping mounts and startup calibration routines mitigate MPU-6050 IMU bias and thermal drift. To prevent flyaways over low-texture terrain or during lens occlusion/motion blur, control logic freezes horizontal velocity and executes a controlled vertical descent.
* **Link, Power & Collision Safeguards:** Designed fail-safes include automatic hover-and-descent upon 433 MHz Ground Control Station (GCS) link loss, early landing triggers during accelerated battery depletion in high winds, and generous inter-drone spatial buffers (with planned GPS integration) to prevent collisions caused by telemetry latency.

### 4. Regulatory & Environmental Compliance
* **FAA Part 107 & Remote ID:** Non-recreational mapping operations fall under FAA Part 107, requiring aircraft registration (§107.13), Visual Line of Sight (VLOS) operation with a visual observer (§107.31, §107.33), and operational waivers (§107.205) to fly multiple drones per pilot (§107.35). Because the custom Centauri lacks built-in Remote ID (precluding BVLOS waivers), testing is conducted within VLOS using either an external Remote ID broadcast module or an FAA-Recognized Identification Area (FRIA) such as Foix Field.
* **Ecological & Data Stewardship:** Flight planning and fail-safes minimize acoustic and rotor-downwash disturbance to canopy wildlife, prevent unrecoverable crashes that could leach LiPo battery contaminants into soil or watersheds, and restrict access to high-resolution spatial maps that could expose sensitive habitats or private activity.

### 5. Overview of BOM & Tooling Costs
* **Hardware BOM Outlay:** Core priced electronics and propulsion components total **$128.94** per drone (**$155.93** with the AKK BA3 FPV camera/VTX), with an upfront multi-pack purchase outlay of **$191.53** plus an estimated **$35–$65** allowance for the 4S LiPo battery and passive components.
* **Tooling Outlay:** Assembly and testing rely on standard prototyping equipment (FDM 3D printer, soldering iron, wire strippers, multimeter, and hex key) provided by the OSHE lab, alongside free, open-source software tools (MicroPython, Docker Desktop, Python, and OpenDroneMap).

---

## Bill of Materials (BOM)

**Platform:** Centauri Open-Source Quadcopter (Configuration D — Extended Antenna Mast)  
**Scope:** Onboard airframe electronics, propulsion, power conditioning, and FPV payload (USD)

### Component Schedule

| ID | Component | Part / Model # | Specification / Role | Qty Req. | Order Qty | Pack Cost | Unit Cost | Ext. Cost | Notes |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **AV-01** | Raspberry Pi Pico | RP2040 | Main flight controller MCU (MicroPython) | 1 | 2 | $13.13 | $6.57 | $6.57 | Spare unit covers ground transceiver |
| **AV-02** | MPU-6050 IMU | MPU-6050 | 6-axis gyro/accelerometer (3.3V, CG mount) | 1 | 3 | $11.79 | $3.93 | $3.93 | 2 spares remaining from 3-pack |
| **AV-03** | HC-12 Wireless Module | HC-12 (SI4463) | 433 MHz UART telemetry & control radio (5V) | 1 | 1 | $9.49 | $9.49 | $9.49 | 2nd module needed for ground station |
| **AV-04** | Taoglas 433 MHz Antenna | `TI.10.0111` | 433 MHz mast antenna (Config D) | 1 | 1 | $7.19 | $7.19 | $7.19 | Config D mast mount |
| **AV-05** | U.FL to SMA Coax Cable | `[TBD]` | 12" RF pigtail (HC-12 U.FL to mast antenna) | 1 | TBD | $7.99 | ≤ $7.99 | $7.99 | Pack qty TBD; billed at full pack cost |
| **PR-01** | Brushless Motors | `RS2205` (2300 KV) | 2300 KV quadcopter motors (4-pack) | 4 | 4 | $36.99 | $9.25 | $36.99 | Exact 1-build pack |
| **PR-02** | Propellers (2 CW, 2 CCW) | `[TBD]` | 5" tri-blade propellers | 4 | 8 | $18.99 | $2.37 | $9.50 | 8-pack yields 2 full flight sets |
| **PR-03** | Electronic Speed Controllers | `[TBD]` | 2S–4S brushless ESCs (4-pack) | 4 | 4 | $37.99 | $9.50 | $37.99 | Exact 1-build pack |
| **PW-01** | 4S LiPo Battery | `[TBD]` | 4S 3,300 mAh (14.8 V) flight pack | 1 | 1 | TBD | TBD | TBD | Price & vendor SKU TBD |
| **PW-02** | XT60 Connector | `XT60` | Main battery discharge pigtail / connector | 1 | TBD | $7.99 | ≤ $7.99 | $7.99 | Pack qty TBD; billed at full pack cost |
| **PW-03** | LM2596 Buck Converter | `LM2596` | Step-down voltage regulator tuned to 5.0V | 1 | 10 | $12.99 | $1.30 | $1.30 | 9 spares remaining from 10-pack |
| **PW-04** | Decoupling Capacitors | `[TBD]` | 1× **10 µF** + 1× **0.1 µF** on 5V rail | 2 | TBD | TBD | TBD | TBD | Per Centauri power schematic |
| **PW-05** | Ferrite Beads | `[TBD]` | Inline EMI filter on 5V feed to HC-12 | 1–2 | TBD | TBD | TBD | TBD | Suppresses ESC/buck switching noise |
| **PS-01** | Voltage-Divider Resistors | `[TBD]` | 1× **100 kΩ** + 1× **22 kΩ** for VBAT ADC sense | 2 | TBD | TBD | TBD | TBD | Scales battery voltage for Pico ADC |
| **FP-01A** | AKK BA3 AIO *(Option 1)* | `AKK BA3` | 5.8 GHz All-in-One FPV camera + VTX | 1 | 1 | $26.99 | $26.99 | $26.99 | Primary FPV payload option |
| **FP-01B** | Wolfwhoop WT03 *(Option 2)* | `WT03` | 5.8 GHz All-in-One FPV camera + VTX | 1 | 1 | TBD | TBD | TBD | Alternate FPV payload option |

### Cost Summary

| Build Configuration | Single-Drone BOM Cost | Total Upfront Order Outlay | Notes |
| :--- | :---: | :---: | :--- |
| **Core Drone (Known Unit Splits)** | **$112.96** | $148.56 | Excludes U.FL cable, XT60, camera, and TBD items |
| **Core Drone (+ U.FL & XT60 Packs)** | **$128.94** | **$164.54** | Allocates full $7.99 pack cost to AV-05 & PW-02 |
| **Complete Build w/ Camera 1 (AKK BA3)** | **$155.93** | **$191.53** | Total priced hardware outlay |
| **Unpriced / TBD Allowances** | *+$35–$65 est.* | *+$35–$65 est.* | 4S LiPo battery, resistor/capacitor kits, ferrite beads |

### Additional Build Consumables & Ground Station Parts
* **3D-Printed Airframe:** ~164 g of PLA filament across 12 printed parts (Centauri Configuration D).
* **Wiring & Hardware:** 16 AWG silicone wire (battery/ESC power distribution), 22 AWG hookup wire (avionics/signals), 2.54 mm pin headers, double-sided foam tape (IMU vibration isolation), zip ties, and a JST-PH 2.0 pigtail (5V FPV camera power).
* **Ground Control Transceiver:** 1× Raspberry Pi Pico (covered by the 2-pack in `AV-01`), 1× additional HC-12 433 MHz module, 1× CP2102 USB-to-UART adapter, and a PC with an Xbox controller.

---

## Tools Used

| Tool / Equipment | Purpose | Qty | Cost / Source |
| :--- | :--- | :---: | :--- |
| **FDM 3D Printer** | Printing the 12-piece Centauri Configuration D PLA airframe | 1 | OSHE Lab Provided |
| **Soldering Iron & Solder** | Soldering ESC power leads, XT60 connector, buck converter, and Pico headers | 1 | OSHE Lab Provided |
| **Wire Strippers & Flush Cutters** | Preparing 16 AWG power wires and 22 AWG avionics signal leads | 1 | OSHE Lab Provided |
| **Digital Multimeter** | Tuning LM2596 buck converter output to 5.0 V and continuity testing | 1 | OSHE Lab Provided |
| **Hex Key** | Mounting RS2205 motors and assembling 3D-printed frame fasteners | 1 | OSHE Lab Provided |
| **Docker Desktop & WSL 2** | Running the local `opendronemap/nodeodm` photogrammetry container | 1 | $0.00 (Open-Source) |
| **Python 3.8+ & PyODM Toolchain** | Running frame extraction, Open3D point clouds, and Rasterio orthomosaics | 1 | $0.00 (Open-Source) |

---

## Assembly Instructions

Deploying this system requires assembling and flashing the physical quadcopter hardware, followed by setting up the ground-station photogrammetry pipeline.

### Step 1: Drone Airframe & Flight Controller Assembly
* **Detailed Hardware Guide:** [Centauri Open-Source Quadcopter Repository](https://github.com/TimHanewich/Centauri)
* **Instructions & Overview:**
  1. **3D Print the Airframe:** Print the 12 Configuration D airframe components in PLA (~164 g total), including the main chassis, motor arms, and extended 433 MHz antenna mast.
  2. **Assemble Propulsion & Power Distribution:** Mount the four RS2205 2300 KV brushless motors and ESCs to the arms. Solder the ESC power leads and main XT60 battery pigtail using 16 AWG silicone wire. Tune the **LM2596 buck converter** to **5.0 V** before connecting avionics.
  3. **Wire Avionics & Sensors:** Mount the **MPU-6050 IMU** near the aircraft's center of gravity using double-sided foam tape for vibration isolation. Wire the IMU (I2C, 3.3 V), **HC-12 433 MHz transceiver** (UART, 5 V via inline ferrite bead), **100 kΩ / 22 kΩ voltage divider** (ADC battery sense), **10 µF / 0.1 µF decoupling capacitors**, and four ESC PWM signal leads to the **Raspberry Pi Pico** following the Centauri wiring schematic.
  4. **Mount Payload & Ground Station:** Connect the 5.8 GHz AIO camera/VTX (`AKK BA3`) to the regulated 5 V rail via a JST-PH 2.0 lead and secure it to the frame for downward/forward survey capture. Assemble the USB ground transceiver using the spare Raspberry Pi Pico, second HC-12 module, and CP2102 USB-to-UART adapter.
  5. **Flash Firmware:** Flash MicroPython onto both Raspberry Pi Pico boards and upload the Centauri flight-controller and ground-transceiver scripts from the upstream repository.

### Step 2: Flight Control Software Architecture
The onboard flight software (developed by the Centauri project in **MicroPython** on the **RP2040**) stabilizes the quadcopter and manages radio telemetry:

#### Component & Module Diagram
Illustrates how the core flight-controller firmware interfaces with onboard hardware drivers and PID stabilization controllers—connecting the RP2040 to the **MPU-6050 IMU** (I2C attitude sensing), **HC-12 transceiver** (UART command/telemetry link), **ADC battery sense circuit**, and **four brushless ESCs** (250 Hz PWM outputs).

![Centauri Flight Controller Component and Module Diagram](docs/ComponentAndModuleDiagram.png)

#### Flight Controller Activity Diagram
Details real-time execution from power-on through active flight:
1. **Boot & Calibration Sequence:** Immediately sets motor PWM outputs to 0% throttle for safety and ESC arming, calibrates the MPU-6050 IMU while stationary, and pre-allocates reusable memory buffers to prevent MicroPython garbage-collection pauses mid-flight.
2. **250 Hz Control Loop (4 ms cycle):** Continuously reads incoming UART control packets, samples 6-axis gyroscope/accelerometer data, computes PID stabilization adjustments, mixes throttle and attitude outputs into per-motor PWM signals, transmits telemetry, and pads remaining cycle time to maintain a deterministic 250 Hz loop rate.

![Flight Controller Main Loop Activity Diagram](docs/ActivityDiagram.png)

### Step 3: Photogrammetry & Video-to-Map Pipeline Setup
* **Detailed Software Guide:** [PyODM Video-to-Map Pipeline (`photogrammetry/README.md`)](./photogrammetry/README.md)
* **Instructions & Overview:**
  1. **Configure Docker Backend:** Enable CPU virtualization (VT-x / AMD-V), install Docker Desktop (with WSL 2 on Windows), and start the local OpenDroneMap processing node:
     ```bash
     docker run -ti -p 3000:3000 opendronemap/nodeodm
     ```
  2. **Set Up Python Environment:** Create a virtual environment in the repository root and install dependencies (`pyodm`, `opencv-python`, `open3d`, `laspy[lazrs]`, `matplotlib`, `rasterio`).
  3. **Generate Maps from Survey Video:** Place recorded aerial footage into `photogrammetry/video_file/` and run `python process.py` (for 3D `.laz`/`.ply` point clouds) or `python orthomap/process_orthomap.py` (for 2D `.tif` orthomosaics).

---

## Characterization Data

### System Specification Verification
The prototype hardware and photogrammetry pipeline were evaluated against the primary engineering design specifications:

| Specification ID | Parameter | Target Requirement | Measured / Calculated Performance | Status |
| :--- | :--- | :---: | :---: | :---: |
| **Cost Spec** | Per-Drone Hardware Cost | `< $250.00` | **$128.94 – $155.93** (core priced BOM) | **Met** |
| **Endurance Spec** | Operational Flight Time | `≥ 4.00 min` | **4.21 min** (at 85% DoD) / **4.95 min** (max) | **Met** |
| **Spec 12** | Rendered Map Clarity | `≥ 0.01 pts/pixel` | **0.17 pts/pixel** (1.2M pts / 7.26M px) | **Met** |
| **Spec 13** | Reconstruction Accuracy | Usable for spatial analysis | Verified via PyODM 2D orthomosaic & 3D mesh | **Met** |
| **Spec 15** | Aerial Mapping Speed | `≥ 10 m²/min` | **> 10 m²/min** (`> 0.5 m²` mapped in 3 s) | **Met** |

### Photogrammetry Pipeline Benchmarks (`pyCOLMAP` vs. `PyODM`)
* **Library Comparison:** Initial testing with `pyCOLMAP` yielded sparse, fragmented point clouds unsuitable for quantitative terrain analysis on single-camera video feeds. Switching to **PyODM (NodeODM)** produced dense, geometrically coherent reconstructions.
* **Bench Mapping Validation:** Processing a 3-second survey pass over a `1.0 m × 0.5 m` (`0.5 m²`) test target generated **1.2 million 3D points** across an effective `1920 × 3780` (`7,257,600` pixel) frame span, achieving **0.17 points/pixel** (17× above the `0.01 pts/pixel` threshold) at an equivalent coverage rate exceeding **10 m²/minute**.

### Photogrammetry Reconstruction Results

#### 2D Orthomosaic Map Output
![PyODM 2D Orthomosaic Map Test Result](docs/OrthomosaicMapTest.png)

#### 3D Point Cloud Reconstruction Views

| Top-Down Isometric View | Side Elevation View |
| :---: | :---: |
| ![PyODM 3D Point Cloud Reconstruction — View 1](docs/PointmapTest1.png) | ![PyODM 3D Point Cloud Reconstruction — View 2](docs/PointmapTest2.png) |

---

## Sponsors & Acknowledgements

* **Project Team (Michigan Technological University — Open Source Hardware Enterprise):** Caleb Miller, Casey Lambert, and Keegan Henderson.
* **Faculty Advisor:** Dr. Shane (OSHE Enterprise Advisor, Michigan Technological University).
* **Open-Source Upstream Projects:**
  * **Tim Hanewich** for creating and open-sourcing the [Centauri](https://github.com/TimHanewich/centauri) quadcopter airframe, MicroPython flight controller, and telemetry ecosystem.
  * **OpenDroneMap Contributors** for maintaining [NodeODM and PyODM](https://github.com/OpenDroneMap/PyODM).

---

## References

1. T. Hanewich, *Centauri: A Complete, Custom-Built Quadcopter System*, GitHub repository, 2026. [Online]. Available: https://github.com/TimHanewich/centauri
2. OpenDroneMap, *PyODM: A Python SDK for Adding Aerial Image Processing Capabilities to Your Applications*, GitHub repository. [Online]. Available: https://github.com/OpenDroneMap/PyODM
3. Federal Aviation Administration, *Small Unmanned Aircraft Systems*, Title 14, Code of Federal Regulations, Part 107, U.S. Department of Transportation. [Online]. Available: https://www.ecfr.gov/current/title-14/chapter-I/subchapter-F/part-107
4. Federal Aviation Administration, "UAS Remote Identification," U.S. Department of Transportation. [Online]. Available: https://www.faa.gov/uas/getting_started/remote_id
5. Federal Aviation Administration, "FAA-Recognized Identification Areas (FRIA) & UAS Data Delivery System Map," ArcGIS Web Application. [Online]. Available: https://faa.maps.arcgis.com/apps/webappviewer/index.html?id=8f274117010f4eb1a50f64c1719be12b
6. Everglades University, "FAA Drone License: The Part 107 Remote Pilot Certificate Step-by-Step." [Online]. Available: https://www.evergladesuniversity.edu/blog/faa-drone-license-the-part-107-remote-pilot-certificate-step-by-step/
