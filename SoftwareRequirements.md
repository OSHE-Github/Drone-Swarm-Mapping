# Swarm Robotics Autopiloting Software Requirements

## General Swarm Infrastructure & Communications

The following requirements address the baseline architectural upgrades needed to transition the single-agent Centauri flight controller (MicroPython on RP2040) and Ground Control Station (GCS) into a multi-agent system.

REQ_1 Agent Identification (Mandatory)
The custom 433MHz RF protocol shall be modified to include a unique digital identifier (Agent ID) in the header of every command and telemetry packet to distinguish between individual drones in the swarm.

REQ_2 RF Protocol Multiplexing (Mandatory)
The air interface shall implement Time Division Multiple Access (TDMA) or a similar multiplexing strategy on the 433MHz band to prevent packet collisions and signal jamming when multiple drones transmit telemetry simultaneously.

REQ_3 Command Routing (Mandatory)
The Python-based Ground Control Station (GCS) application shall support both global broadcasts (commands applied to all drones, such as "Land All") and agent-specific targeting (commands sent to a specific Agent ID).

REQ_4 Telemetry Aggregation and Segregation (Mandatory)
The GCS Telemetry Log Extractor shall simultaneously receive, parse, and segregate binary telemetry streams from multiple drones, saving them into distinct, human-readable `.csv` logs categorized by Agent ID.

REQ_5 Clock Synchronization (Mandatory)
The flight software on each Raspberry Pi Pico shall synchronize its internal microsecond clock with the GCS during the pre-flight arming sequence to ensure time-aligned telemetry logs and coordinated swarm maneuvers.

REQ_6 Formation Maintenance (Mandatory)
The swarm control algorithm shall utilize relative positioning data to maintain a cohesive formation geometry based on a central setpoint broadcasted by the GCS.

## Primary Swarm Navigation & Control

REQ_7 Swarm Spacing and Collision Avoidance (Mandatory)
The swarm control algorithm shall enforce generous spacing constraints between each drone to mitigate the risk of inter-drone collisions caused by latency or sensor drift.

REQ_8 Geofencing for Visual Constraints (Mandatory)
Because Centauri is a custom-built drone without built-in Remote ID, it will be nearly impossible to get approval for Beyond Visual Line Of Sight (BVLOS) operations. Therefore, the software shall enforce a strict geofence that limits flight testing ranges to within the unmodified sight of the pilot in command and a designated observer.

REQ_9 Waiver Protocol Support (Mandatory)
Operations of multiple drones by a single user require a waiver for FAA Part 107.35. The software must support a "Waiver Mode" that allows multi-agent control from the GCS only when authorized, falling back to single-drone operation if waiver conditions cannot be met.

## Contingency & Failsafe Behaviors

These requirements ensure safe failure states, as derived from safety-critical conditions in the Failure Modes documentation.

REQ_10 GCS Link Loss (Mandatory)
If the communication link to the Ground Control Station is lost due to long range, terrain occlusion, or interference, the affected drone shall immediately stop horizontal motion. If the connection is not regained, the drone shall perform a slow vertical descent.

REQ_11 Tracking and Optical Loss (Mandatory)
In the event that the optical tracking system loses tracking points over featureless terrain, the system must freeze the drone's horizontal motion. It must then execute a slow, straight-down vertical descent rather than attempting to guess its position.

REQ_12 Lens Contamination (Mandatory)
If photogrammetry or tracking data is compromised by dust, dirt, water drops, lens flare, or motion blur blocking the camera lens, the software shall freeze horizontal motion and initiate a slow descent if the blockage persists.

REQ_13 Accelerated Battery Depletion (Mandatory)
The software shall monitor battery discharge rates against expected flight times. If the battery is being depleted at an unexpectedly high rate due to wind or turbulence and the drone cannot return, it shall prematurely abort the flight and descend to avoid crashing from total power loss.

REQ_14 Motor/ESC Failure (Mandatory)
To mitigate unrecoverable crashes, the flight controller shall implement complicated software spin-descent failure algorithms capable of safely bringing the drone down if a motor is rendered inoperable in flight.

## Advanced Perception & Hardware Augmentation

These are recommended additions to improve robustness against environmental conditions and regulatory needs.

REQ_15 Sensor Redundancy Integration (Desirable)
To decrease the chance of tracking errors over low-textured surfaces, the software should support integrations with downward-facing Time-of-Flight distance sensors, optical flow sensors, active IR pattern projectors, or fallback magnetic/barometric measurements.

REQ_16 Drift Mitigation via EKF (Desirable)
To combat IMU bias and thermal drift, the software should utilize an Extended Kalman Filter to run real-time bias estimations and support the loading of factory temperature-calibration matrices during initial boot.

REQ_17 Remote ID Module Compatibility (Desirable)
Since the drone must comply with Part 107 Remote ID regulations, the physical payload and power distribution software should be designed to accommodate an attached Remote ID broadcast module, unless operations are strictly limited to an FAA-Recognized Identification Area (FRIA) such as Foix Field.

REQ_18 GPS Swarm Constraints (Desirable)
The integration of additional sensors, such as GPS, should be used to further reduce the risk of inter-drone collisions.

## Ecological & Ethical Mitigation Behaviors

These address environmental impacts, ensuring responsible field deployment.

REQ_19 Acoustic & Altitude Profiling (Desirable)
The swarm routing algorithms should prioritize flight paths that avoid low-altitude canopy mapping in known nesting zones to minimize the risk of parent animals abandoning nests due to acute stress.

REQ_20 Crash Location Telemetry Logging (Desirable)
To prevent hazardous materials from corroding and leaching toxic electrolytes into soil and watersheds, the GCS must log the exact final telemetry coordinates of any downed drone to ensure physical recovery.

REQ_21 Swarm Acoustic Staggering (Desirable)
The software should allow for staggered or distributed flight patterns to prevent the combined soundscape of the swarm from overpowering natural bioacoustics.

REQ_22 Data Encryption & Privacy (Desirable)
All spatial data sets and high-resolution photogrammetry logged by the swarm must be encrypted to prevent unauthorized parties from pinpointing the exact locations of rare flora, megafauna, or endangered species.