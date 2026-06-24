# Smart Logistics Node PCB

An ESP32-based custom multi-sensor embedded hardware platform designed for real-time logistics monitoring, environmental tracking, and motion-based asset supervision in supply chain systems.

---

## Project Overview

In modern logistics, simply tracking package location is no longer enough. Sensitive cargo such as medicines, vaccines, food products, and fragile electronics require continuous environmental and motion monitoring during transportation.

This project presents a compact **ESP32-based Smart Logistics Node PCB**, designed to bridge this gap by enabling real-time sensing and wireless data transmission.

The node can be embedded inside cargo boxes, shipping containers, or transportation units to monitor:

- Temperature
- Humidity
- Shock/Vibration
- Motion
- Orientation

---

## Project Hardware Design

### PCB Layout

![PCB Layout](images/pcb_layout.png)

This custom PCB was designed in **KiCad 9.0** with optimized routing for:

- Stable power delivery
- Efficient I2C communication
- Compact sensor placement
- Ground plane stability

---

### Schematic Design

![Schematic](images/schematic.png)

The schematic integrates:

- ESP32 microcontroller
- Voltage regulation module
- I2C communication bus
- Environmental sensors
- Motion sensors

---

## Real-World Application

### Cold Chain Monitoring for Vaccine Transportation

One of the most important applications of this PCB is in **cold-chain logistics**, where temperature-sensitive products must be maintained under controlled conditions.

![Cold Chain Monitoring](images/cold_chain_monitoring.png)

Example use case:

A shipment carrying vaccines is transported from a manufacturing unit to a hospital.

During transportation:

- Temperature rises above safe threshold
- Package experiences sudden shock
- Humidity increases unexpectedly

The smart logistics node detects these anomalies instantly and transmits the data to the cloud using ESP32.

This allows logistics operators to:

- Prevent spoilage
- Reduce financial losses
- Ensure product safety
- Maintain supply chain integrity

---

## Industrial Deployment Scenario

### Smart Cargo Monitoring System

![Logistics Application](images/logistics_application.png)

This PCB can be deployed in:

- Medical transport containers
- Food delivery cold boxes
- Fragile electronics shipments
- Warehouse storage systems
- Industrial machine part transportation

By continuously collecting sensor data, the system enables predictive decision-making and improves logistics reliability.

---

## System Architecture

The PCB is centered around the **ESP32 microcontroller**, responsible for:

- Sensor data acquisition
- Wireless communication
- Real-time alert generation
- Cloud connectivity

### Core Components

- **ESP32-WROOM**
- **3.3V Voltage Regulator**
- **BME680 Environmental Sensor**
- **LIS3DH Accelerometer**
- **I2C Pull-up Network**

---

## Features

- Custom-designed PCB in KiCad 9.0
- Compact embedded hardware architecture
- Low-power ESP32 integration
- Multi-sensor I2C communication
- Real-time environmental monitoring
- Motion and vibration analysis
- Wireless IoT-ready design
- Industrial logistics application support

---

## Technical Highlights

- Optimized power routing
- Dedicated 3.3V power rail
- Ground plane implementation
- Sensor placement optimization
- Compact routing architecture
- Low-noise I2C communication layout

---

## Future Scope

This system can be further enhanced with:

- GPS tracking integration
- GSM/LTE communication
- Battery backup system
- Cloud dashboard
- Predictive analytics
- AI-based anomaly detection

---

## Repository Structure

```text
.kicad_sch    → Schematic files
.kicad_pcb    → PCB layout files
.kicad_pro    → Project files
images/       → PCB and application images
README.md     → Project documentation
```

---

## Engineering Skills Demonstrated

This project reflects hands-on experience in:

- PCB Design
- Embedded Systems
- Power Electronics
- Sensor Interfacing
- IoT Hardware Development
- Industrial Product Design

---

## Author

**Ashima Bakshi**  
Electronics and Communication Engineering  
Thapar Institute of Engineering and Technology  

GitHub: https://github.com/AshimaBakshi