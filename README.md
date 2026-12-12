# AgroTimer
## Intelligent Plant Monitoring and Automated Irrigation System

An ARM7 LPC2148-based embedded systems project designed to monitor plant conditions and demonstrate automated irrigation control using sensor inputs, scheduled operation, and user-configurable settings.

## 1. Project Overview

AgroTimer is an intelligent plant-monitoring and irrigation-control prototype developed using the ARM7 LPC2148 microcontroller. It integrates soil-moisture monitoring, temperature sensing, keypad-based configuration, LCD status display, and automatic/manual operating modes.

The system is designed to demonstrate how embedded controllers can support plant-care automation.

## 2. Project Objectives

- Monitor soil moisture conditions.
- Measure temperature using the LM35 sensor.
- Provide automatic and manual operating modes.
- Configure dry-limit and maximum-runtime settings.
- Support scheduled irrigation control using RTC functionality.
- Display system information through a 16x2 LCD.
- Provide an emergency-stop facility.

## 3. Hardware Requirements

| Component | Purpose |
|---|---|
| ARM7 LPC2148 | Main microcontroller |
| Soil Moisture Sensor | Soil condition monitoring |
| LM35 | Temperature measurement |
| 16x2 LCD | System status display |
| 4x4 Keypad | User input and configuration |
| LED | Pump-operation indicator |
| RTC | Time-based scheduling |

## 4. Software and Development Tools

- Keil µVision – Embedded C development and compilation.
- Proteus – Circuit simulation and design.
- Embedded C – Microcontroller programming.

## 5. System Features

### Automatic Mode
Monitors soil moisture and uses the configured dry limit to demonstrate automatic irrigation-control decisions.

### Manual Mode
Allows the user to control the operation through keypad input.

### Temperature Monitoring
Uses the LM35 sensor to obtain temperature readings.

### Dry-Limit Configuration
Allows the user to configure the soil-moisture threshold.

### RTC Scheduling
Supports time-based scheduling.

### Maximum Runtime
Provides a configurable maximum operating duration.

### Emergency Stop
Allows the user to stop the operation immediately.

### LCD and Keypad Interface
Displays readings, settings, and operating status and accepts user commands.

## 6. Project Gallery

### Hardware and System Overview

![Project Overview](Images/01-project-overview.jpg)

![Hardware Connections](Images/02-hardware-connections.jpg)

![Keypad Operation](Images/03-keypad-operation.jpg)

### Sensor Monitoring

![Soil Moisture Sensor](Images/04-soil-moisture-sensor1.jpg)

![Soil Moisture Sensor Details](Images/05-soil-moisture-sensor.jpg)

![LM35 Temperature Sensor](Images/06-lm35-temperature-sensor.jpg)

### Automatic Mode

![Automatic Mode OFF](Images/07-automated-mode-off.jpg)

![Automatic Mode ON](Images/08-automated-mode-on.jpg)

### Dry-Limit Configuration

![Dry Limit Setting](Images/09-Dry-limit-set.jpg)

![Dry Limit Configured](Images/10-Dry-limit-set1.jpg)

### Manual Mode

![Manual Mode OFF](Images/11-manual-mode-off.jpg)

![Manual Mode ON](Images/12-manual-mode-on.jpg)

### RTC Scheduling and Time Configuration

![Schedule Time](Images/13-schedule-time.jpg)

![Schedule Time Configuration](Images/14-schedule-time-set.jpg)

![Set Time](Images/15-set-time.jpg)

![Configured Time](Images/16-set-time1.jpg)

### Maximum Runtime

![Maximum Runtime](Images/17-Max-Runtime.jpg)

![Maximum Runtime Configuration](Images/18-Max-Runtime-set.jpg)

### Emergency Stop

![Emergency Stop](Images/19-Emergency-stop.jpg)

## 7. Repository Structure

```text
AgroTimer-Embedded-Irrigation-System/
│
├── Images/
│   └── Project implementation photographs
│
├── Documentation/
│   └── Project report
│
├── Keil_Project/
│   └── Embedded C source and Keil project files
│
├── Proteus/
│   └── Proteus simulation files
│
├── .gitignore
└── README.md
```

## 8. Development Workflow

1. Designed the system around the LPC2148 microcontroller.
2. Developed the embedded C program using Keil µVision.
3. Designed and simulated the circuit using Proteus.
4. Integrated sensor inputs and user-interface functions.
5. Checked the available operating modes and configuration functions.

## 9. Project Limitations

- The LED represents the pump or motor operating state.
- A physical water pump is not connected in this prototype.
- Actual irrigation flow and water-delivery performance have not been demonstrated.
- Sensor accuracy depends on calibration and hardware conditions.

## 10. Future Enhancements

- Integration of a physical water pump and driver circuit.
- Wireless monitoring through IoT connectivity.
- Mobile application for remote monitoring.
- Data logging and historical analysis.
- Improved sensor calibration and environmental monitoring.

## 11. Conclusion

AgroTimer demonstrates the application of ARM7 LPC2148-based embedded systems in plant monitoring and irrigation-control concepts. The project combines sensor interfacing, LCD and keypad communication, RTC scheduling, and control logic into a single prototype.

## 12. Author Details

**Author:** Vaishnavi Anchala

**GitHub:** [vaishnavianchela21-alt](https://github.com/vaishnavianchela21-alt)

**Project:** AgroTimer – Intelligent Plant Monitoring and Automated Irrigation System

**Domain:** Embedded Systems

**Microcontroller:** ARM7 LPC2148

**Programming Language:** Embedded C