# AgroTimer
### Intelligent Plant Monitoring and Automated Irrigation System

**An ARM7 LPC2148-Based Embedded Systems Project**

---

## Project Overview

AgroTimer is an embedded systems prototype developed using the ARM7 LPC2148 microcontroller. It demonstrates intelligent plant monitoring and irrigation-control concepts by combining soil-moisture sensing, temperature monitoring, real-time clock scheduling, and user-configurable operating modes.

The system provides an LCD-based interface for displaying information and a keypad for configuring operating parameters. It supports automatic and manual modes, dry-limit configuration, maximum-runtime settings, scheduled operation, and emergency-stop functionality.

## Table of Contents

1. [Project Objectives](#1-project-objectives)
2. [Problem Statement](#2-problem-statement)
3. [System Architecture](#3-system-architecture)
4. [Hardware Requirements](#4-hardware-requirements)
5. [Software Requirements](#5-software-requirements)
6. [Functional Modules](#6-functional-modules)
7. [System Working Principle](#7-system-working-principle)
8. [Project Implementation Gallery](#8-project-implementation-gallery)
9. [Development and Simulation](#9-development-and-simulation)
10. [Repository Structure](#10-repository-structure)
11. [Testing and Observations](#11-testing-and-observations)
12. [Project Limitations](#12-project-limitations)
13. [Future Enhancements](#13-future-enhancements)
14. [Conclusion](#14-conclusion)
15. [Author Information](#15-author-information)

---

## 1. Project Objectives

The primary objectives of AgroTimer are:

- Monitor soil-moisture conditions using a soil-moisture sensor.
- Measure environmental temperature using an LM35 sensor.
- Implement automatic and manual operating modes.
- Allow users to configure soil-moisture dry limits.
- Provide RTC-based scheduling functionality.
- Configure maximum operating duration.
- Display sensor readings and system status on a 16x2 LCD.
- Provide keypad-based user interaction.
- Implement an emergency-stop function.

## 2. Problem Statement

Plant maintenance requires regular monitoring of soil conditions and appropriate irrigation management. Manual monitoring can require continuous attention and may not provide consistent scheduling.

AgroTimer demonstrates an embedded control approach that monitors sensor inputs and uses configurable conditions and scheduling logic to manage an irrigation-control prototype.

## 3. System Architecture

The LPC2148 acts as the central controller. It receives sensor inputs, processes user commands, manages operating conditions, and updates the LCD.

### System Block Diagram

```text
       Soil Moisture Sensor
                |
                v
          ARM7 LPC2148
                ^
                |
          LM35 Sensor

                |
       +--------+---------+
       |        |         |
       v        v         v
      LCD     Keypad     RTC
       |        |         |
       +--------+---------+
                |
          Control Logic
                |
       +--------+---------+
       |                  |
       v                  v
  Pump Indicator      Emergency Stop
       LED
```

*Note: This is a conceptual representation of the system architecture.*

## 4. Hardware Requirements

| Component | Function |
|---|---|
| ARM7 LPC2148 | Main processing and control unit |
| Soil Moisture Sensor | Soil-condition monitoring |
| LM35 Sensor | Temperature sensing |
| 16x2 LCD | Display and user feedback |
| 4x4 Keypad | User input and configuration |
| RTC | Time-based scheduling |
| LED | Pump/motor operating-state indication |

## 5. Software Requirements

| Software / Language | Purpose |
|---|---|
| Keil µVision | Embedded C development and compilation |
| Proteus | Circuit design and simulation |
| Embedded C | Firmware development |
| LPC2148 device support | Microcontroller development environment |

## 6. Functional Modules

### 6.1 Soil-Moisture Monitoring

The soil-moisture sensor provides input representing the soil condition. The controller uses the sensor information in its irrigation-control logic.

### 6.2 Temperature Monitoring

The LM35 sensor provides temperature-related input for monitoring through the microcontroller.

### 6.3 Automatic Mode

In automatic mode, the controller evaluates the soil-moisture condition against the configured dry limit and controls the pump-indicator output according to the programmed logic.

### 6.4 Manual Mode

Manual mode allows the user to control the operating state using keypad commands.

### 6.5 Dry-Limit Configuration

The user can configure the dry-limit threshold through the keypad. This setting is used by the automatic control logic.

### 6.6 RTC Scheduling

The RTC functionality supports time-based scheduling. The user can configure the required schedule through the keypad interface.

### 6.7 Maximum Runtime

The maximum-runtime setting provides a configurable operating-duration limit for the control logic.

### 6.8 Emergency Stop

The emergency-stop function allows the user to stop the operating process when required.

### 6.9 LCD and Keypad Interface

The LCD displays relevant sensor information, operating modes, and configuration details. The keypad allows the user to interact with the system.

## 7. System Working Principle

The system operates through the following general workflow:

1. The LPC2148 initializes the connected peripherals.
2. Sensor inputs are monitored by the controller.
3. Temperature and soil-moisture information are processed.
4. The LCD displays relevant information.
5. The user selects automatic or manual operation.
6. In automatic mode, the controller evaluates the configured soil-moisture limit.
7. RTC scheduling and maximum-runtime settings support the control process.
8. The LED indicates the pump/motor operating state.
9. The emergency-stop function can interrupt operation.

## 8. Project Implementation Gallery

The following photographs document the project setup, sensor interfaces, operating modes, configuration screens, and control functions.

### 8.1 Hardware Setup and User Interface

![Project Overview](Images/01-project-overview.jpg)

![Hardware Connections](Images/02-hardware-connections.jpg)

![Keypad Operation](Images/03-keypad-operation.jpg)

### 8.2 Sensor Interfacing

![Soil Moisture Sensor](Images/04-soil-moisture-sensor1.jpg)

![Soil Moisture Sensor Details](Images/05-soil-moisture-sensor.jpg)

![LM35 Temperature Sensor](Images/06-lm35-temperature-sensor.jpg)

### 8.3 Automatic Operating Mode

![Automatic Mode OFF](Images/07-automated-mode-off.jpg)

![Automatic Mode ON](Images/08-automated-mode-on.jpg)

### 8.4 Dry-Limit Configuration

![Dry Limit Setting](Images/09-Dry-limit-set.jpg)

![Configured Dry Limit](Images/10-Dry-limit-set1.jpg)

### 8.5 Manual Operating Mode

![Manual Mode OFF](Images/11-manual-mode-off.jpg)

![Manual Mode ON](Images/12-manual-mode-on.jpg)

### 8.6 RTC and Time Scheduling

![Schedule Time](Images/13-schedule-time.jpg)

![Configured Schedule Time](Images/14-schedule-time-set.jpg)

![Set Time](Images/15-set-time.jpg)

![Configured Time](Images/16-set-time1.jpg)

### 8.7 Maximum Runtime Configuration

![Maximum Runtime](Images/17-Max-Runtime.jpg)

![Configured Maximum Runtime](Images/18-Max-Runtime-set.jpg)

### 8.8 Emergency Stop

![Emergency Stop](Images/19-Emergency-stop.jpg)

## 9. Development and Simulation

The project development workflow uses Keil µVision and Proteus.

**Firmware Development**
- Embedded C is used to develop the microcontroller firmware.
- Keil µVision is used for project development and compilation.
- The generated firmware output is used in the simulation workflow.

**Circuit Design and Simulation**
- Proteus is used to design and simulate the system.
- The microcontroller and interfacing components are represented in the simulation environment.
- Functional behaviour can be observed through the display and indicator outputs.

## 10. Repository Structure

```text
AgroTimer-Embedded-Irrigation-System/
│
├── Documentation/
│   └── Project Report (.docx)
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
│   └── Keil project and source files
│
├── Proteus/
│   └── Proteus design and simulation files
│
├── .gitignore
└── README.md
```

## 11. Testing and Observations

The project provides implementation screens and operating-state observations for the following functions:

| Test Area | Observation |
|---|---|
| LCD Interface | Display and status information |
| Keypad Interface | User input and configuration |
| Soil-Moisture Monitoring | Sensor input monitoring |
| Temperature Monitoring | LM35 interface |
| Automatic Mode | Automatic control logic |
| Manual Mode | Manual operating control |
| Dry-Limit Setting | Threshold configuration |
| RTC Scheduling | Time configuration |
| Maximum Runtime | Runtime configuration |
| Emergency Stop | Stop-control functionality |

*These are functional areas represented in the project. No numerical accuracy, calibration results, or water-delivery performance claims are made.*

## 12. Project Limitations

- The LED is used as an indicator to represent the pump or motor operating state.
- A physical water pump is not connected in this prototype.
- Actual water flow and irrigation performance are therefore not demonstrated.
- Sensor accuracy depends on the sensor setup and calibration.
- Further hardware validation is required before practical field deployment.

## 13. Future Enhancements

Potential improvements include:

- Connecting a physical water pump through an appropriate driver circuit.
- Adding wireless communication for remote monitoring.
- Developing a mobile application for system control.
- Implementing sensor-data logging.
- Improving sensor calibration and monitoring accuracy.
- Adding cloud-based plant-monitoring features.
- Developing a practical outdoor irrigation installation.

## 14. Conclusion

AgroTimer demonstrates the application of ARM7 LPC2148-based embedded systems in plant monitoring and irrigation-control concepts.

By integrating sensor interfacing, LCD and keypad communication, RTC scheduling, and configurable control functions, the project provides practical exposure to embedded C programming and microcontroller-based system development.

The prototype also provides a foundation for future enhancements involving physical irrigation hardware and remote monitoring.

## 15. Author Information

**Author:** Vaishnavi Anchala

**GitHub:** [vaishnavianchela21-alt](https://github.com/vaishnavianchela21-alt)

**Project Title:** AgroTimer – Intelligent Plant Monitoring and Automated Irrigation System

**Project Domain:** Embedded Systems

**Microcontroller:** ARM7 LPC2148

**Programming Language:** Embedded C

---

*Project developed using Keil µVision and Proteus.*