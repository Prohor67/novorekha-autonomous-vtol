```markdown
# NovoRekha V1 — Reconfigurable Autonomous VTOL UAV

**A hybrid VTOL UAV concept for GPS-based autonomous navigation and ArUco-assisted precision landing.**

NovoRekha V1 is a student-built aerial robotics project developed by **Group 03** for **CSE461: Introduction to Robotics** at the Department of Computer Science and Engineering, BRAC University.

The project explores a hybrid fixed-wing VTOL platform that combines vertical lift with forward fixed-wing flight. Its intended mission is to support emergency medical logistics, particularly the delivery of medicine and blood to locations affected by traffic congestion or limited infrastructure.

The system design combines a Pixhawk flight controller, GPS navigation, MAVLink telemetry, and a Raspberry Pi companion computer with a camera-based ArUco landing subsystem.

---

## Project Overview

| Attribute | Project Information |
| :--- | :--- |
| **Project name** | NovoRekha V1 |
| **Project title** | Reconfigurable Autonomous VTOL Robot with Vision Assisted Precision Landing |
| **Platform** | Hybrid VTOL fixed-wing UAV |
| **Primary mission concept** | Emergency medicine and blood delivery |
| **Navigation concept** | GPS waypoint navigation |
| **Landing assistance** | Camera-based ArUco marker detection |
| **Flight controller** | Pixhawk 2.4.8 |
| **Companion computer** | Raspberry Pi 5 (4 GB) |
| **Telemetry** | 3DR X7, 915 MHz |
| **Ground station** | Mission Planner |
| **Course** | CSE461: Introduction to Robotics |
| **Section / Group** | Section 08 / Group 03 |
| **Institution** | BRAC University, Department of CSE |
| **Report date** | 1 May 2026 |

---

## Gallery

<p align="center">
  <img src="assets/images/Drone_01.jpg" alt="NovoRekha V1 aircraft photograph 1" width="48%">
  <img src="assets/images/Drone_02.jpg" alt="NovoRekha V1 aircraft photograph 2" width="48%">
  <img src="assets/images/Drone_03.jpg" alt="NovoRekha V1 aircraft photograph 2" width="48%">
</p>
<p align="center">
  <em>NovoRekha V1 — aircraft photographs</em>
</p>

## System Diagrams

<p align="center">
  <img src="assets/diagrams/Workflow.png" alt="Mission workflow diagram" width="85%">
  <br>
  <em>Figure 1 — Mission workflow</em>
</p>

<p align="center">
  <img src="assets/diagrams/NovoRekha%20V1%20Ckt%20Diagram.png" alt="Electrical circuit diagram" width="85%">
  <br>
  <em>Figure 2 — Electrical and communication architecture</em>
</p>


---

## 1. Motivation

Traffic congestion in urban areas and limited healthcare infrastructure in rural areas can both delay access to emergency medical supplies. NovoRekha V1 explores an aerial logistics approach that could reduce dependence on ground transportation for selected emergency deliveries.

The project takes inspiration from autonomous medical-delivery UAV systems such as Zipline. Its design explores a different delivery approach: a hybrid VTOL aircraft intended to take off and land vertically at designated locations rather than depending on a conventional runway or a dedicated catching system.

The project also emphasizes a modular, relatively low-cost platform that can serve as a student research system for other UAV applications.

---

## 2. Objectives

- Explore a hybrid architecture combining multirotor vertical lift and fixed-wing forward flight.
- Develop a GPS-based autonomous waypoint-navigation concept.
- Integrate a Pixhawk flight controller with a Raspberry Pi companion computer.
- Develop a camera-based ArUco marker detection subsystem for landing assistance.
- Establish communication between the flight controller and companion computer using MAVLink.
- Investigate a modular UAV platform for emergency logistics, surveying, and disaster-response research.

---

## 3. Technical Approach

NovoRekha V1 follows a hybrid VTOL architecture with:

- **Four dedicated lift motors** for vertical flight.
- **One pusher motor** for forward fixed-wing flight.
- **Pixhawk 2.4.8** flight controller.
- **GPS module** for positioning.
- **3DR X7 915 MHz** telemetry link.
- **Raspberry Pi 5** and **Camera Module 2** for the vision subsystem.

### High-Level Architecture

```text
                 Mission Planner
                       |
                 3DR X7 Telemetry
                    (915 MHz)
                       |
                 Pixhawk 2.4.8
                       |
        +--------------+--------------+
        |              |              |
       ESCs            GPS         Receiver
        |                             |
   Propulsion system                Control

                 MAVLink interface
                       |
                 Raspberry Pi 5
                       |
                Camera Module 2
                       |
               ArUco marker detection
                       |
             Vision-assisted landing

```

*This is a conceptual representation of the architecture described in the project report, not a wiring or configuration guide.*

### Mission Workflow

The report's workflow diagram (page 4) describes the following mission stages:

1. System power-on and Pixhawk initialization.
2. Sensor calibration, including GPS and IMU.
3. Mission upload.
4. Vertical takeoff in VTOL mode.
5. Transition to cruise mode.
6. Autonomous GPS navigation.
7. ArUco marker detection.
8. Transition back to VTOL mode.
9. Landing-position adjustment and vertical landing.
10. Payload delivery.

*The report presents this as the intended mission workflow. Individual stages should not be interpreted as independently verified flight-test results.*

---

## 4. Airframe and Engineering Specifications

The following values are taken from the report's *Results & Discussion* section (pages 9–10).

| Parameter | Reported Value |
| --- | --- |
| **Maximum takeoff weight (MTOW)** | 5.0 kg |
| **Weight** | 49.05 N |
| **Wing area** | 0.37 m² |
| **Wing loading** | 132 N/m² |
| **Wingspan** | 1.65 m |
| **Mean chord** | 0.22 m |
| **Taper ratio** | 0.5–0.6 |
| **Dihedral** | 3–5° |
| **Wing incidence** | 2° |
| **Aspect ratio** | 7.36 |
| **Root chord** | 299 mm |
| **Tip chord** | 150 mm |
| **True mean aerodynamic chord (MAC)** | 233 mm |

### Forward-Flight and Transition Estimates

| Parameter | Reported Value |
| --- | --- |
| **Cruise speed** | 20 m/s |
| **Dynamic pressure** | 245 N/m² |
| **Cruise lift coefficient ($C_l$)** | Approximately 0.54 |
| **Lift-to-drag ratio ($L/D$)** | Approximately 14 |
| **Forward drag force** | 3.5 N |
| **3D stall speed** | 12.7 m/s |
| **Transition window** | 16–20 m/s |

*These are report-stated design calculations and estimates, not independently validated performance measurements.*

---

## 5. Hardware and Software

### Hardware Inventory

| Component | Model / Specification | Intended Role |
| --- | --- | --- |
| **Flight controller** | Pixhawk 2.4.8 | Flight control |
| **Power module** | Pixhawk Power Module | Power distribution and voltage sensing |
| **GPS** | Neo Blox GPS Module | Positioning |
| **Companion computer** | Raspberry Pi 5 (4 GB) | Vision processing |
| **Camera** | Raspberry Pi Camera Module 2 | Visual input |
| **Storage** | SanDisk Ultra A1 64 GB | Raspberry Pi storage |
| **Telemetry** | 3DR X7, 915 MHz, 1000 mW | Wireless telemetry |
| **RC transmitter** | FS-i6 | Manual control interface |
| **ESCs** | Hobbywing 40A Xrotor Opto | Motor control |
| **Lift motors** | BDUAV 5010, 360 KV × 4 | Vertical propulsion |
| **Cruise motor** | JMT 3508, 700 KV × 1 | Forward propulsion |
| **Servos** | MG996R metal gear | Aileron actuation |
| **Power regulation** | DC buck converter | Raspberry Pi power regulation |
| **Power regulation** | UBEC 5V 3A × 2 | Regulated 5V supply |
| **Lift propellers** | 14 × 5.5 inch carbon-fiber propellers | Lift propulsion |
| **Cruise propeller** | 10 × 4.5 inch nylon propeller | Forward propulsion |
| **Battery** | Tiger 6S 5600 mAh, 22.2 V | Main power source |

### Software and Communication

| Technology | Role |
| --- | --- |
| **Mission Planner** | Mission planning and Pixhawk configuration |
| **ArduPilot** | Flight-control ecosystem referenced in the report |
| **MAVLink** | Communication protocol |
| **Raspberry Pi OS** | Companion-computer environment |
| **ArUco** | Visual marker detection for landing assistance |
| **GPS** | Positioning and waypoint navigation |

The report describes MAVLink communication between the Pixhawk and Raspberry Pi, with the camera-based vision subsystem intended to assist during landing.

---

## 6. Power-System Analysis

The report includes an energy-budget calculation on page 10:

| Mission Phase | Assumption in Report | Estimated Energy |
| --- | --- | --- |
| **Hover (takeoff and landing)** | 580 W for 4 minutes | 38.6 Wh |
| **Cruise** | 96 W for 28 minutes | 44.8 Wh |
| **Total** | — | **83.4 Wh** |
| **Target with 20% reserve** | — | **Approximately 100 Wh** |

### Battery Specifications Discussed in the Report

* **Configuration:** 6S LiPo, 22.2 V nominal.
* **Capacity considered:** 5000–6000 mAh.
* **Energy range stated:** 111–133 Wh.
* **Discharge rating discussed:** 45C or higher.
* **Installed battery listed in hardware inventory:** Tiger 6S 5600 mAh.

*These figures are the report's estimates and recommendations. Actual endurance and power consumption require measurement under the aircraft's real operating conditions.*

---

## 7. Project Cost

The report's component cost breakdown (pages 5–7) records a total project expenditure of:

The report records purchases from local suppliers and online shops in Bangladesh.

*This is the total recorded in the submitted report, not a current market-price estimate.*

---

## 8. Engineering Challenges and Lessons

The report documents several practical challenges encountered during development:

| Challenge | Reported Response |
| --- | --- |
| **Airframe damage while working with Depron** | Reinforced the structure using fiberglass tape |
| **Raspberry Pi power instability** | Used a more stable step-down buck converter |
| **Motor calibration difficulties** | Worked through calibration using Mission Planner |
| **Motor bullet-pin soldering problems** | Improved the wiring connection and insulation |
| **Motor-mount bolt mismatch** | Replaced the bolts to fit the booms |

The report also identifies aerodynamic calculation and propulsion selection as significant design challenges. These experiences highlight the importance of mechanical reinforcement, power stability, electrical integration, and iterative prototyping in aerial robotics.

---

## 9. Sustainability and Potential Applications

### Sustainability Considerations

* Rechargeable LiPo battery-based electric propulsion.
* A modular architecture intended to make component replacement easier.
* Reusable or recyclable airframe materials.
* Reduced dependence on fuel-based ground transportation for potential delivery missions.

*These are the project's design intentions; a full environmental impact assessment has not been presented.*

### Intended Applications

* Emergency medicine and blood delivery.
* Long-distance delivery research.
* Surveying.
* Disaster-response support.
* Modular UAV research and experimentation.

---

## 10. Limitations Identified in the Report

* The 5600 mAh battery is considered insufficient for the intended longer-endurance missions.
* The stock 3DR X7 915 MHz telemetry setup is reported to have a maximum range of approximately 5 km in clear-sky conditions.
* The Depron airframe is vulnerable to severe weather and impact damage.
* The aerodynamic design has a relatively high error margin and may be inefficient in some scenarios.
* The report identifies the need for improved telemetry antenna performance.

*These are limitations recorded by the project team, not universal specifications of the listed components.*

---

## 11. Future Development

* Explore a carbon-fiber and 3D-printed airframe.
* Improve airframe durability and aerodynamic precision.
* Investigate higher-capacity battery options.
* Improve GPS and long-range telemetry.
* Explore video transmission.
* Develop object-avoidance capabilities.
* Investigate scenario-based landing-zone detection.
* Explore collaborative multi-UAV fleet operations.

---

## 12. Team and Individual Contributions

Department of Computer Science and Engineering, BRAC University

| Team Member | Reported Responsibilities |
| --- | --- |
| **Md. Sybeen Abrar Prohor** | Aerodynamic and power calculations, circuit design, Mission Planner setup, and Pixhawk calibration |
| **Md. Abid Ali** | Raspberry Pi OS preparation, ArUco-based landing algorithm, and MAVLink integration |
| **Samia Bhuiyan** | Airframe and wing construction, integration with carbon-fiber tubes, aerodynamic work, and servo-rail soldering |
| **Mushfirat Chowdhury** | Pixhawk sensor setup, ESC and motor connections, and aileron actuator integration |
| **Dipra Kamal** | Power distribution system, ESC/buck converter/UBEC integration, Pixhawk and Raspberry Pi power connections |

> **Note:** The report's contribution table contains an apparent ID typo for Md. Abid Ali. The team member list on the cover page identifies his ID as `22299505`; verify the final details with the team before publishing personal identifiers.

---

## 13. Repository Structure

A suggested structure for this GitHub repository:

```text
novorekha-autonomous-vtol/
│
├── README.md
│
├── assets/
│   ├── images/
│   │   ├── novorekha-aircraft-1.jpg
│   │   └── novorekha-aircraft-2.jpg
│   │
│   └── diagrams/
│       ├── block-diagram.png
│       ├── workflow.png
│       ├── circuit-diagram.png
│       └── vision-landing.png
│
├── docs/
│   ├── project-report.pdf
│   ├── project-poster.png
│   └── design-notes/
│
├── software/
│   ├── companion-computer/
│   ├── vision/
│   └── interfaces/
│
└── LICENSE


## 14. Academic Reference

* **Course:** CSE461 — Introduction to Robotics
* **Institution:** BRAC University
* **Department:** Computer Science and Engineering
* **Section:** 08
* **Group:** 03
* **Report Date:** 1 May 2026

**Cited Literature:**

* Anderson, J. D., Jr. (2017). *Fundamentals of Aerodynamics* (6th ed.). McGraw-Hill Education.

---

## Disclaimer

NovoRekha V1 is an academic robotics project. The navigation, landing, and delivery capabilities described in this README represent the project's design and intended functionality. They should not be interpreted as aviation certification, guaranteed autonomous performance, or authorization for operational delivery flights. Any real-world testing or deployment requires appropriate permissions, supervision, risk assessment, and compliance with applicable aviation regulations.

## Acknowledgements

Developed by **Group 03** as part of **CSE461: Introduction to Robotics**, Department of Computer Science and Engineering, BRAC University.

```

```
