# AgroTimer
### Intelligent Plant Monitoring and Automated Irrigation System

<p align="center">
  <img src="./Images/01-project-overview.jpg" alt="AgroTimer Project Overview" width="90%">
</p>

<p align="center">
  **ARM7 LPC2148 &nbsp; | &nbsp; Embedded C &nbsp; | &nbsp; Sensor Interfacing &nbsp; | &nbsp; RTC Scheduling**
</p>

<p align="center">
  An embedded systems prototype for plant monitoring and configurable irrigation control.
</p>

---

## Project Overview

| Attribute | Details |
|---|---|
| Project | AgroTimer |
| Domain | Embedded Systems |
| Microcontroller | ARM7 LPC2148 |
| Programming Language | Embedded C |
| Firmware IDE | Keil µVision |
| Simulation Tool | Proteus |
| Display | 16x2 LCD |
| User Input | 4x4 Keypad |
| Sensors | Soil Moisture Sensor, LM35 |
| Time Management | RTC |
| Operating Modes | Automatic and Manual |
| Output Indicator | LED representing pump/motor status |

## About the Project

AgroTimer is a microcontroller-based plant-monitoring and irrigation-control prototype developed using the ARM7 LPC2148.

The system integrates soil-moisture monitoring, temperature sensing, RTC functionality, and keypad-based configuration. Embedded C firmware coordinates the connected interfaces and displays system information through a 16x2 LCD.

### Key Features

- Soil-moisture monitoring.
- LM35 temperature sensor interface.
- Automatic and manual operating modes.
- Configurable soil dry-limit setting.
- RTC-based time and schedule configuration.
- Maximum-runtime configuration.
- Keypad-based user interaction.
- Emergency-stop functionality.

---

## System Architecture

```mermaid
flowchart TB
    A[Soil Moisture Sensor] --> M[ARM7 LPC2148]
    B[LM35 Temperature Sensor] --> M
    C[4x4 Keypad] --> M
    D[RTC] <--> M
    M --> E[16x2 LCD]
    M --> F[Control Logic]
    F --> G[LED Pump Status Indicator]
    H[Emergency Stop Command] --> F
```

*Functional system architecture; not a pin-level wiring diagram.*

## Hardware and Interface Design

| Component | Purpose |
|---|---|
| LPC2148 | Main processing and control |
| Soil Moisture Sensor | Soil-condition input |
| LM35 | Temperature-related input |
| 16x2 LCD | System information and status |
| 4x4 Keypad | User commands and settings |
| RTC | Timekeeping and scheduling |
| LED | Simulated pump/motor status |

## Firmware Features

| Module | Function |
|---|---|
| GPIO | Digital input/output handling |
| LCD Driver | Display initialization and output |
| Keypad Driver | Key scanning and command input |
| Sensor Interface | Sensor input acquisition |
| Temperature Monitoring | LM35 input processing |
| Automatic Control | Soil-threshold-based operation |
| Manual Control | Keypad-controlled operation |
| RTC | Time and schedule functionality |
| Configuration | Dry-limit and maximum-runtime settings |
| Emergency Stop | User-triggered stop control |

## Operating Modes

**Automatic Mode**

Uses soil-moisture information and the configured dry-limit value to determine the pump-indicator state according to the implemented control logic.

**Manual Mode**

Allows user-controlled operation through keypad commands.

**Configuration and Safety**

Supports dry-limit adjustment, RTC scheduling, maximum-runtime configuration, and emergency-stop handling.

---

## Project Implementation Gallery

Project photographs showing the hardware setup, sensor interfaces, operating modes, and configuration screens.

### 01 — Hardware and System Setup

<table>
  <tr>
    <td width="50%">
      <img src="./Images/01-project-overview.jpg" alt="Project Overview" width="100%">
      <p align="center"><strong>Project Overview</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/02-hardware-connections.jpg" alt="Hardware Connections" width="100%">
      <p align="center"><strong>Hardware Connections</strong></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="./Images/03-keypad-operation.jpg" alt="Keypad Operation" width="70%">
      <p align="center"><strong>Keypad Operation</strong></p>
    </td>
  </tr>
</table>

### 02 — Sensor Interfacing

<table>
  <tr>
    <td width="50%">
      <img src="./Images/04-soil-moisture-sensor1.jpg" alt="Soil Moisture Sensor Setup" width="100%">
      <p align="center"><strong>Soil Moisture Sensor</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/05-soil-moisture-sensor.jpg" alt="Soil Moisture Sensor Interface" width="100%">
      <p align="center"><strong>Sensor Interface</strong></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="./Images/06-lm35-temperature-sensor.jpg" alt="LM35 Temperature Sensor" width="70%">
      <p align="center"><strong>LM35 Temperature Interface</strong></p>
    </td>
  </tr>
</table>

### 03 — Automatic Operation

<table>
  <tr>
    <td width="50%">
      <img src="./Images/07-automated-mode-off.jpg" alt="Automatic Mode Off" width="100%">
      <p align="center"><strong>Automatic Mode — OFF</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/08-automated-mode-on.jpg" alt="Automatic Mode On" width="100%">
      <p align="center"><strong>Automatic Mode — ON</strong></p>
    </td>
  </tr>
</table>

### 04 — Dry-Limit Configuration

<table>
  <tr>
    <td width="50%">
      <img src="./Images/09-Dry-limit-set.jpg" alt="Dry Limit Setting" width="100%">
      <p align="center"><strong>Dry-Limit Setting</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/10-Dry-limit-set1.jpg" alt="Configured Dry Limit" width="100%">
      <p align="center"><strong>Configured Value</strong></p>
    </td>
  </tr>
</table>

### 05 — Manual Operation

<table>
  <tr>
    <td width="50%">
      <img src="./Images/11-manual-mode-off.jpg" alt="Manual Mode Off" width="100%">
      <p align="center"><strong>Manual Mode — OFF</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/12-manual-mode-on.jpg" alt="Manual Mode On" width="100%">
      <p align="center"><strong>Manual Mode — ON</strong></p>
    </td>
  </tr>
</table>

### 06 — RTC and Schedule Configuration

<table>
  <tr>
    <td width="50%">
      <img src="./Images/13-schedule-time.jpg" alt="Schedule Time" width="100%">
      <p align="center"><strong>Schedule Configuration</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/14-schedule-time-set.jpg" alt="Schedule Time Set" width="100%">
      <p align="center"><strong>Configured Schedule</strong></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./Images/15-set-time.jpg" alt="Set Time" width="100%">
      <p align="center"><strong>Time Setting</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/16-set-time1.jpg" alt="Configured Time" width="100%">
      <p align="center"><strong>Configured Time</strong></p>
    </td>
  </tr>
</table>

### 07 — Maximum Runtime

<table>
  <tr>
    <td width="50%">
      <img src="./Images/17-Max-Runtime.jpg" alt="Maximum Runtime Setting" width="100%">
      <p align="center"><strong>Maximum Runtime</strong></p>
    </td>
    <td width="50%">
      <img src="./Images/18-Max-Runtime-set.jpg" alt="Maximum Runtime Configured" width="100%">
      <p align="center"><strong>Configured Runtime</strong></p>
    </td>
  </tr>
</table>

### 08 — Emergency Stop

<p align="center">
  <img src="./Images/19-Emergency-stop.jpg" alt="Emergency Stop Interface" width="75%">
</p>

<p align="center"><strong>Emergency Stop Interface</strong></p>

---

## Development Environment

| Tool | Usage |
|---|---|
| Keil µVision | Embedded C development and firmware compilation |
| Proteus | Circuit design and microcontroller simulation |

### Development Workflow

```mermaid
flowchart LR
    A[Embedded C Development] --> B[Keil µVision]
    B --> C[Firmware Build]
    C --> D[Proteus Circuit]
    D --> E[Simulation]
    E --> F[Functional Observation]
```

## Functional Verification

| Area | Observation Focus |
|---|---|
| LCD | Display and status information |
| Keypad | User input and configuration |
| Soil Sensor | Sensor input monitoring |
| LM35 | Temperature-related input |
| Automatic Mode | Threshold-based behaviour |
| Manual Mode | Keypad-controlled operation |
| Dry Limit | Threshold configuration |
| RTC | Time configuration and scheduling |
| Maximum Runtime | Runtime configuration |
| Emergency Stop | Stop-control behaviour |

These are the functional areas represented in the implementation. No unmeasured calibration, accuracy, response-time, or field-performance figures are claimed.

## Repository Structure

```text
AgroTimer-Embedded-Irrigation-System/
│
├── Images/
│   ├── 01-project-overview.jpg
│   ├── 02-hardware-connections.jpg
│   ├── 03-keypad-operation.jpg
│   ├── 04-soil-moisture-sensor1.jpg
│   ├── 05-soil-moisture-sensor.jpg
│   ├── 06-lm35-temperature-sensor.jpg
│   ├── 07-automated-mode-off.jpg
│   ├── 08-automated-mode-on.jpg
│   ├── 09-Dry-limit-set.jpg
│   ├── 10-Dry-limit-set1.jpg
│   ├── 11-manual-mode-off.jpg
│   ├── 12-manual-mode-on.jpg
│   ├── 13-schedule-time.jpg
│   ├── 14-schedule-time-set.jpg
│   ├── 15-set-time.jpg
│   ├── 16-set-time1.jpg
│   ├── 17-Max-Runtime.jpg
│   ├── 18-Max-Runtime-set.jpg
│   └── 19-Emergency-stop.jpg
│
├── Documentation/
├── Keil_Project/
├── Proteus/
├── .gitignore
└── README.md
```

## Technical Limitations

- The LED represents the pump/motor operating state.
- A physical water pump is not connected to the prototype.
- Actual water delivery and irrigation performance have not been demonstrated.
- Sensor accuracy depends on sensor characteristics, interfacing, and calibration.
- Practical deployment requires additional hardware integration and validation.

## Future Enhancements

- Physical pump integration through a suitable driver circuit.
- Wireless monitoring and remote configuration.
- Mobile application interface.
- Sensor-data logging and analysis.
- Improved sensor calibration.
- Cloud-connected monitoring.
- Field testing with a complete irrigation installation.

## Engineering Outcomes

The project provides practical experience with:

- ARM7 LPC2148 microcontroller programming.
- Embedded C development.
- GPIO and peripheral interfacing.
- LCD and keypad communication.
- Sensor-input monitoring.
- RTC-based scheduling concepts.
- Configurable control logic.
- Keil firmware development and Proteus simulation.

---

## Author

**Vaishnavi Anchala**

Embedded Systems Project

**Project:** AgroTimer – Intelligent Plant Monitoring and Automated Irrigation System

**Microcontroller:** ARM7 LPC2148

**Programming Language:** Embedded C

**Development Tools:** Keil µVision and Proteus

**GitHub Profile:** [@vaishnavianchela21-alt](https://github.com/vaishnavianchela21-alt)

**Project Repository:** [AgroTimer-Embedded-Irrigation-System](https://github.com/vaishnavianchela21-alt/AgroTimer-Embedded-Irrigation-System)

---

<p align="center">
  **AgroTimer**<br>
  Intelligent Plant Monitoring and Automated Irrigation System<br>
  <i>ARM7 LPC2148 | Embedded C | Embedded Systems</i>
</p>