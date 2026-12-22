# Smart-USB-Storage-PCB
Smart USB Storage PCB with Power and Temperature Monitoring designed using KiCad.
# Smart USB Storage PCB with Power & Temperature Monitoring

A compact, four-layer USB storage PCB integrating eMMC-based storage, an RP2040 monitoring controller, USB Type-C interfacing, and real-time power and temperature monitoring.

**Designed using KiCad 10.0**

## Project Overview

The Smart USB Storage PCB is a custom-designed embedded hardware project developed as part of my B.Tech Final Year Project at IIIT Senapati, Manipur.

The design combines USB-to-eMMC storage with a dedicated RP2040-based monitoring controller. It incorporates power monitoring, temperature sensing, USB power-path management, and an OLED interface within a compact PCB architecture.

The primary objective is to develop an integrated and reviewable PCB design that combines storage, embedded processing, power management, and monitoring functionalities.

## Key Features

- USB-to-eMMC storage architecture.
- Dedicated RP2040-based monitoring controller.
- Dual USB-C input paths.
- Voltage, current, and power monitoring using INA226 sensors.
- Temperature monitoring using the TMP119 sensor.
- OLED interface using SSD1306.
- Dual LM66100 ideal-diode controllers for USB power-path selection and reverse-current protection.
- Four-layer PCB design with dedicated signal and power routing.
- High-density BGA escape routing and via interconnections.

## System Architecture

The design consists of the following major functional blocks:

### 1. USB and Storage Interface
- USB Type-C host and device interfaces.
- USB224x USB bridge controller.
- MTFC64G eMMC storage.
- USB 2.0 differential signal routing.

### 2. Embedded Monitoring Controller
- Raspberry Pi RP2040 dual-core microcontroller.
- W25Q128 boot flash memory.
- Dedicated controller for monitoring and peripheral interfacing.

### 3. Power Management
- Dual LM66100 ideal-diode controllers.
- SY8253ADC buck regulator for 5V-to-3.3V conversion.
- USB power-path management.
- Reverse-current protection.

### 4. Monitoring and Display
- Dual INA226 current and power monitoring ICs.
- TMP119 digital temperature sensor.
- SSD1306 128×32 OLED display.
- AT24C04 EEPROM.
- I²C-based peripheral communication.

## Major Components

| Component | Function |
|---|---|
| RP2040 | Embedded monitoring controller |
| USB224x | USB bridge controller |
| MTFC64G | 64 GB eMMC storage |
| W25Q128 | Boot flash memory |
| INA226 × 2 | Current and power monitoring |
| TMP119 | Temperature sensing |
| LM66100 × 2 | Ideal-diode power management |
| SY8253ADC | Buck voltage regulator |
| SSD1306 | OLED display |
| AT24C04 | EEPROM |
| Y1 / X1 | Crystal and oscillator circuitry |

## PCB Design Specifications

| Parameter | Specification |
|---|---|
| PCB Design Software | KiCad 10.0 |
| Board Dimensions | 63.5 × 39.6 mm |
| PCB Layers | 4 |
| Nominal Board Thickness | 1.6 mm |
| Footprint Objects | 127 |
| Straight Track Segments | 1401 |
| Vias | 303 |
| Storage Capacity | 64 GB |

## PCB Design Challenges

### 1. BGA Escape Routing
The 153-ball TFBGA package with 0.5 mm pitch required precise escape routing and via-in-pad implementation to manage the high-density connections.

### 2. Signal Integrity
USB 2.0 differential pairs were designed with a 90 Ω target impedance and optimized trace geometry.

### 3. High-Speed eMMC Interface
The eMMC interface includes CLK, CMD, and 8-bit data lines. Length matching was considered to minimize timing skew.

### 4. Power Management
Dual LM66100 ideal-diode controllers provide automatic USB-C power selection and reverse-current protection.

### 5. Compact PCB Layout
Component placement, signal routing, power distribution, and ground return paths were integrated within a compact USB thumb-drive form factor.

## Design Workflow

1. System architecture and component selection.
2. Circuit schematic development using KiCad.
3. Component footprint assignment and verification.
4. PCB placement and routing.
5. Four-layer stack-up implementation.
6. Signal, power, and ground routing.
7. BGA escape routing and via interconnections.
8. Design preparation for DRC verification and fabrication review.

## Design Results

The PCB design includes:

- Compact component placement and optimized board footprint.
- Four-layer stack-up for organized signal and power routing.
- Dedicated routing for USB, storage, and embedded controller interfaces.
- Completed front and back copper layouts with via interconnections.
- A documented PCB design foundation prepared for design-rule verification and fabrication review.

## Future Scope

- Firmware development for intelligent storage and monitoring.
- OLED-based display of storage, temperature, voltage, current, and power information.
- Hardware validation through PCB fabrication and assembly.
- Further optimization of high-speed signal integrity and impedance-controlled routing.
- Improved thermal management and power distribution.
- Data encryption and hardware-level security.
- USB data-transfer performance optimization.
- Low-power operation and improved energy efficiency.

## Tools & Technologies

- KiCad 10.0
- PCB Layout and Schematic Design
- Four-Layer PCB Design
- USB 2.0 Interface
- eMMC Storage Interface
- BGA Escape Routing
- Power Management
- Embedded Hardware Design
- I²C Communication


## References

1. USB Implementers Forum – Universal Serial Bus Specification, Revision 2.0.
2. Microchip – USB224x Ultra Fast USB 2.0 Controller Datasheet.
3. Micron – eMMC Memory Datasheet.
4. Raspberry Pi Ltd. – Hardware Design with RP2040.
5. Texas Instruments – INA226 Datasheet.
6. Texas Instruments – TMP119 Datasheet.
7. Texas Instruments – LM66100 Datasheet.
8. NXP – I²C Bus Specification and User Manual (UM10204).
9. KiCad 10.0 PCB Editor Documentation.

---

**Note:** This repository contains the KiCad project files, circuit schematics, and PCB design resources for academic and portfolio reference. The design is prepared for fabrication review; completed hardware validation is not claimed.
