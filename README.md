# AgroTimer
### Intelligent Plant Monitoring and Automated Irrigation System

<p align="center">
  **ARM7 LPC2148 | Embedded C | Sensor Interfacing | Real-Time Scheduling**
</p>

<p align="center">
  An embedded systems prototype for intelligent plant monitoring and configurable irrigation control.
</p>

<p align="center">
  <img src="Images/01-project-overview.jpg" alt="AgroTimer Project Overview" width="85%">
</p>

---

## Project Profile

| Attribute | Details |
|---|---|
| Project Name | AgroTimer |
| Project Category | Embedded Systems |
| Controller | ARM7 LPC2148 |
| Programming Language | Embedded C |
| Development Environment | Keil µVision |
| Simulation Platform | Proteus |
| User Interface | 16x2 LCD and 4x4 Keypad |
| Sensor Interfaces | Soil Moisture Sensor and LM35 |
| Time Management | RTC |
| Control Modes | Automatic and Manual |

---

## 01. Executive Summary

AgroTimer is an ARM7 LPC2148-based embedded systems project designed to demonstrate plant-condition monitoring and automated irrigation-control concepts.

The prototype combines soil-moisture monitoring, temperature sensing, RTC-based scheduling, and keypad-driven configuration within a microcontroller-based control system.

The firmware processes sensor inputs and user commands, evaluates configurable operating conditions, and presents system information through a 16x2 LCD.

The design includes automatic and manual operating modes, dry-limit configuration, maximum-runtime settings, scheduled operation, and an emergency-stop function.

**Engineering focus:** Microcontroller programming, peripheral interfacing, sensor integration, embedded control logic, and hardware simulation.

---

## 02. Engineering Objective

The objective is to develop a configurable plant-monitoring and irrigation-control prototype that demonstrates how a microcontroller can coordinate multiple input devices, user-interface peripherals, and control outputs.

### Design Goals

- Monitor soil-moisture conditions.
- Interface an LM35 temperature sensor.
- Implement automatic and manual control modes.
- Provide configurable soil-moisture threshold settings.
- Support RTC-based scheduling.
- Configure maximum operating duration.
- Display operating information through an LCD.
- Accept user commands through a keypad.
- Provide an emergency-stop facility.

---

## 03. System Architecture

The LPC2148 functions as the central processing unit. It coordinates sensor inputs, user-interface operations, time-based functions, and the pump-indicator output.

### Architecture Overview

```text
                INPUT INTERFACES
        +-----------------------------+
        |                             |
  Soil Moisture Sensor          LM35 Sensor
        |                             |
        +--------------+--------------+
                       |
                       v
             +------------------+
             |                  |
             |   ARM7 LPC2148   |
             |  Microcontroller |
             |                  |
             +--------+---------+
                      |
             +--------+---------+
             |        |         |
             v        v         v
          16x2 LCD  4x4 Keypad  RTC
             |        |         |
             +--------+---------+
                      |
                      v
              CONTROL LOGIC
                      |
             +--------+---------+
             |                  |
             v                  v
       Pump Indicator       Emergency
             LED              Stop
```

*The diagram represents the functional architecture of the prototype, not a verified electrical pin-level schematic.*

### Functional Data Flow

1. Sensors provide environmental and soil-condition inputs.
2. The LPC2148 processes available inputs.
3. Keypad commands configure operating parameters.
4. RTC functionality supports scheduled operation.
5. The control logic evaluates the selected operating mode.
6. The LCD presents system information.
7. The LED represents the pump/motor operating state.

---

## 04. Hardware Architecture

| Hardware Component | Engineering Role |
|---|---|
| ARM7 LPC2148 | Central control and processing |
| Soil Moisture Sensor | Soil-condition input |
| LM35 | Temperature measurement |
| 16x2 LCD | Display interface |
| 4x4 Keypad | User input interface |
| RTC | Timekeeping and scheduling |
| LED | Pump/motor state indication |

### Controller: ARM7 LPC2148

The LPC2148 is the main controller responsible for executing the embedded C firmware and coordinating the connected peripherals.

### Sensor Interfaces

**Soil Moisture Sensor**

Provides soil-condition information to the control system for threshold-based decision-making.

**LM35 Temperature Sensor**

Provides temperature-related input for monitoring through the microcontroller interface.

### User Interface

**16x2 LCD:** Displays operating modes, readings, settings, and status information.

**4x4 Keypad:** Allows the user to enter commands and configure system parameters.

---

## 05. Firmware Architecture

The firmware is developed in Embedded C using Keil µVision.

The application is organized around the following functional modules.

| Firmware Module | Responsibility |
|---|---|
| GPIO Interface | Digital input/output control |
| LCD Driver | Display initialization and data output |
| Keypad Driver | Key scanning and input processing |
| Sensor Interface | Sensor input acquisition |
| Temperature Monitoring | LM35-related temperature processing |
| Control Logic | Automatic and manual operation |
| RTC Interface | Time and scheduling functions |
| Configuration Logic | Dry-limit and runtime settings |
| Emergency Stop | Stop-control handling |

*This table describes the functional responsibilities of the system; it does not claim a particular source-code file structure.*

---

## 06. Operating Modes and Functional Modules

### 6.1 Automatic Mode

Automatic mode evaluates soil-moisture information against the configured dry-limit setting and uses the programmed control logic to determine the pump-indicator state.

### 6.2 Manual Mode

Manual mode provides user-controlled operation through keypad commands.

### 6.3 Dry-Limit Configuration

The user can configure a soil-moisture threshold. The configured value is used by the automatic control logic.

### 6.4 Temperature Monitoring

The LM35 interface provides temperature-related information for system monitoring.

### 6.5 RTC-Based Scheduling

The RTC functionality supports time-based configuration and scheduled operating behaviour.

### 6.6 Maximum Runtime Configuration

The user can configure a maximum operating duration to support runtime control.

### 6.7 Emergency Stop

The emergency-stop facility provides a user-triggered mechanism to stop the operating process.

### 6.8 LCD and Keypad Interaction

The LCD provides visual feedback, while the keypad supports operating-mode selection and parameter configuration.

---

## 07. System Execution Workflow

```text
       SYSTEM INITIALIZATION
                 |
                 v
       PERIPHERAL INITIALIZATION
                 |
                 v
       SENSOR INPUT MONITORING
                 |
                 v
       DISPLAY SYSTEM INFORMATION
                 |
                 v
       USER MODE SELECTION
                 |
          +------+------+
          |             |
          v             v
     AUTOMATIC        MANUAL
       MODE            MODE
          |             |
          v             v
     Evaluate        Keypad-Based
     Soil Limit       Control
          |             |
          +------+------+
                 |
                 v
       CHECK RUNTIME / SCHEDULE
                 |
                 v
       UPDATE INDICATOR OUTPUT
                 |
                 v
       EMERGENCY STOP CHECK
                 |
                 v
         CONTINUE OPERATION
```

*Conceptual workflow illustrating the intended functional sequence.*

---

## 08. Hardware Implementation Gallery

The following images document the implementation, sensor interfaces, user interaction, operating modes, and configuration screens.

### 8.1 System Overview and Hardware Setup

![Project Overview](Images/01-project-overview.jpg)

![Hardware Connections](Images/02-hardware-connections.jpg)

![Keypad Operation](Images/03-keypad-operation.jpg)

### 8.2 Sensor Interfacing

![Soil Moisture Sensor](Images/04-soil-moisture-sensor1.jpg)

![Soil Moisture Sensor Interface](Images/05-soil-moisture-sensor.jpg)

![LM35 Temperature Sensor](Images/06-lm35-temperature-sensor.jpg)

### 8.3 Automatic Operating Mode

![Automatic Mode OFF](Images/07-automated-mode-off.jpg)

![Automatic Mode ON](Images/08-automated-mode-on.jpg)

### 8.4 Soil Dry-Limit Configuration

![Dry Limit Configuration](Images/09-Dry-limit-set.jpg)

![Configured Dry Limit](Images/10-Dry-limit-set1.jpg)

### 8.5 Manual Operating Mode

![Manual Mode OFF](Images/11-manual-mode-off.jpg)

![Manual Mode ON](Images/12-manual-mode-on.jpg)

### 8.6 RTC and Schedule Configuration

![Schedule Time](Images/13-schedule-time.jpg)

![Configured Schedule](Images/14-schedule-time-set.jpg)

![Set Time](Images/15-set-time.jpg)

![Configured Time](Images/16-set-time1.jpg)

### 8.7 Maximum Runtime Configuration

![Maximum Runtime](Images/17-Max-Runtime.jpg)

![Configured Maximum Runtime](Images/18-Max-Runtime-set.jpg)

### 8.8 Emergency Stop

![Emergency Stop](Images/19-Emergency-stop.jpg)

---

## 09. Development and Simulation Environment

### Firmware Development — Keil µVision

Keil µVision is used for:

- Embedded C source-code development.
- LPC2148 project configuration.
- Firmware compilation.
- Generation of the microcontroller firmware output.

### Circuit Design — Proteus

Proteus is used for:

- Circuit design and component interfacing.
- Microcontroller-based simulation.
- Observing the system's display and indicator behaviour.

### Development Workflow

```text
Embedded C Development
          |
          v
     Keil µVision
          |
          v
   Firmware Compilation
          |
          v
     Proteus Design
          |
          v
  Simulation and Observation
```

---

## 10. Verification and Test Observations

The project implementation includes the following functional areas for observation.

| Test Area | Verification Focus |
|---|---|
| LCD Interface | Display and status information |
| Keypad Interface | Key input and configuration |
| Soil Moisture Sensor | Sensor input monitoring |
| LM35 Interface | Temperature input |
| Automatic Mode | Threshold-based control behaviour |
| Manual Mode | User-controlled operation |
| Dry-Limit Setting | Threshold configuration |
| RTC Scheduling | Time configuration |
| Maximum Runtime | Runtime setting |
| Emergency Stop | Stop-control behaviour |

These observations describe the implemented functional areas. No unsupported numerical accuracy, calibration, response-time, or irrigation-performance results are claimed.

---

## 11. Repository Structure

```text
AgroTimer-Embedded-Irrigation-System/
│
├── Documentation/
│   └── Project_Report.docx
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
├── Keil_Project/
│   └── Keil firmware and project files
│
├── Proteus/
│   └── Circuit design and simulation files
│
├── .gitignore
└── README.md
```

---

## 12. Technical Limitations

- The LED represents the pump/motor operating state.
- A physical water pump is not connected to the prototype.
- Actual water delivery and irrigation performance have not been demonstrated.
- Sensor accuracy depends on the sensor characteristics, interfacing, and calibration.
- Additional hardware validation is necessary before practical field deployment.

---

## 13. Future Engineering Enhancements

Potential future development opportunities include:

- Physical pump integration using an appropriate driver circuit.
- Wireless connectivity for remote system monitoring.
- Mobile application-based control and configuration.
- Sensor-data logging and historical analysis.
- Improved sensor calibration.
- Cloud-based plant-monitoring capabilities.
- Field testing with a complete irrigation installation.

---

## 14. Engineering Outcome

AgroTimer demonstrates practical exposure to ARM7 microcontroller programming and embedded-system integration.

The project brings together:

- Embedded C firmware development.
- Sensor interfacing.
- LCD and keypad communication.
- RTC-based time management.
- Configurable control logic.
- Hardware design and simulation.

It provides a foundation for further development of microcontroller-based monitoring and automation applications.

---

## 15. Author Information

**Vaishnavi Anchala**

Embedded Systems Project

**Project:** AgroTimer – Intelligent Plant Monitoring and Automated Irrigation System

**Microcontroller:** ARM7 LPC2148

**Programming Language:** Embedded C

**Development Tools:** Keil µVision and Proteus

**GitHub:** [@vaishnavianchela21-alt](https://github.com/vaishnavianchela21-alt)

---

<p align="center">
  **AgroTimer**
  <br>
  Intelligent Plant Monitoring and Automated Irrigation System
  <br>
  <i>Embedded Systems | ARM7 LPC2148 | Embedded C</i>
</p>