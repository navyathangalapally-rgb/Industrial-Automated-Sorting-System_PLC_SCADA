# Industrial Vision-Guided Sorting System (PLC/SCADA)
### Professional Project | Automation & Control Systems

This project highlights a high-fidelity industrial automation pipeline designed for intelligent material handling. The system integrates a pneumatic robotic manipulator with PLC-based control logic to execute complex sorting tasks based on real-time visual feedback.

### System Architecture & Control Logic
The project was built on an industrial **"Sense-Think-Act"** framework, prioritizing process stability and error handling:

### 1. Programmable Logic Controller (PLC) Integration
The "brain" of the system utilized a PLC to manage the I/O signals from various sensors and actuators.
* **Sequential Function Charts (SFC):** I developed a state-machine that ensures the robot only moves when all safety interlocks are met.
* **Safety Interlocks:** Implemented logic to prevent "dry runs"—the arm will not attempt a pick if the color sensor fails to return a valid signature.

### 2. Pneumatic Actuation & Multi-Stage Logic
Instead of standard DC motors, this system used **Pneumatic Cylinders** for high-torque, rapid-response movement.
* **Color-Based Task Branching:** The system identifies Red vs. Blue objects using optical sensors and branches the execution path accordingly.
* **Wait-State Logic:** A key feature of the system is its **Conditional Dropping Protocol**. If the target container is not detected in the drop zone, the system enters a 'Hold' state, preventing material loss until the SCADA interface confirms the zone is clear.

### 3. SCADA Supervisory Control
* **HMI Monitoring:** Integrated a SCADA interface to track throughput (number of items sorted) and system status.
* **Manual Overrides:** Provided the capability to manually pause or reset the pneumatic cycle from a remote terminal.

##  Tech Stack & Components
* **Controller:** Industrial PLC (Ladder Logic / Structured Text)
* **Actuators:** Pneumatic Cylinders & Solenoid Valves
* **Vision:** Optical Color Sensors / Vision System
* **Supervision:** SCADA (Supervisory Control and Data Acquisition)
* **End-Effector:** Vacuum or Mechanical Gripper


*Note: Due to the physical/proprietary nature of this project, the source code and schematics are not hosted in this repository. This documentation serves as an overview of the system architecture and engineering logic.*# Industrial-Automated-Sorting-System-PLC-SCADA-
