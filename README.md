# Automotive 77GHz Blind Spot Detection Radar

## 📌 Overview

This repository contains the hardware design of an **automotive 77GHz
blind spot detection radar platform** developed around the **Texas
Instruments AWR1843AOP** radar SoC.

The design integrates a 77GHz radar sensing front end, dedicated power
management, CAN-FD communication, USB connectivity, QSPI flash,
USB-to-UART logging, a 9-axis motion sensor, EEPROM, and
automotive-oriented I/O interfaces into a compact embedded radar
platform.

The complete schematic is developed in **Altium Designer** with a
structured multi-sheet architecture covering the radar processor, PMIC,
power, I/O, memory, logging, sensor, and CAN subsystems.

------------------------------------------------------------------------

## 🧠 System Architecture

The platform is based on:

-   **AWR1843AOPBGALP** --- 77GHz automotive radar SoC with integrated
    antenna
-   **3 TX channels**
-   **4 RX channels**
-   **LP87524JRNFRQ1** --- multi-output automotive PMIC
-   **2 × CAN-FD interfaces**
-   **USB interface**
-   **CP2105-F01-GMR** --- USB-to-UART bridge
-   **MX25V1635FZNQ** --- QSPI flash memory
-   **BNO085** --- 9-axis sensor / intelligent motion-sensing device
-   **CAT24C08TDI-GT3** --- I²C EEPROM
-   **TPS2115ADRBR** --- USB/power load-switch and power-path management
-   Dedicated reset, boot, synchronization, diagnostic, and GPIO
    interfaces

The radar processing device combines RF sensing and embedded processing,
providing a compact architecture suitable for automotive radar
applications.

------------------------------------------------------------------------

## 📡 77GHz Radar Front End

The core of the system is the **AWR1843AOP**, a highly integrated 77GHz
radar device.

The design provides:

-   **3 transmit channels**
-   **4 receive channels**
-   Integrated antenna architecture
-   High-frequency RF power domains
-   Dedicated RF supply filtering
-   Radar clock and synchronization interfaces
-   Hardware reset and boot control
-   Error input/output
-   Host interrupt
-   SPI and QSPI interfaces
-   Debug interfaces
-   GPIO and ADC interfaces

The RF power section is separated from the digital supply domains to
support the requirements of the high-frequency radar subsystem.

------------------------------------------------------------------------

## ⚡ Power Architecture

The radar platform uses the **LP87524JRNFRQ1** automotive PMIC to
generate the primary regulated rails required by the AWR1843AOP and
supporting circuitry.

The PMIC provides multiple regulated outputs including:

-   **3.3 V**
-   **1.8 V**
-   **1.2 V**
-   **1.0 V**

The power architecture also includes dedicated radar supply domains such
as:

-   `AR_1V8`
-   `AR_1P0_RF1`
-   `AR_1P0_RF2`
-   `AR_1P2`
-   PMIC 3.3 V
-   PMIC 1.8 V
-   PMIC 1.2 V
-   PMIC 1.0 V

The design incorporates dedicated inductors, decoupling capacitors,
ferrite filtering, power-good monitoring, PMIC reset, enable controls,
and test points.

------------------------------------------------------------------------

## 🔌 CAN-FD Interfaces

The platform provides **two independent CAN-FD interfaces** for
automotive communication.

Each interface uses:

**TCAN1042HGVDRBRQ1**

and provides:

-   CAN-FD TX
-   CAN-FD RX
-   CANH
-   CANL
-   Standby control
-   3.3 V supply
-   Dedicated I/O supply
-   ESD / filtering provisions
-   External connector interface

The two channels are exposed as:

-   `CAN1_FD_TX`
-   `CAN1_FD_RX`
-   `CAN2_FD_TX`
-   `CAN2_FD_RX`

This provides a flexible communication interface for integration with
automotive electronic control systems.

------------------------------------------------------------------------

## 💾 QSPI Flash & Data Logging

The design includes dedicated non-volatile memory using:

**MX25V1635FZNQ**

The QSPI interface provides:

-   `AR_QSPI_D0`
-   `AR_QSPI_D1`
-   `AR_QSPI_D2`
-   `AR_QSPI_D3`
-   `AR_QSPI_CLK`
-   `AR_QSPI_CS`

The flash subsystem is intended for radar firmware, configuration data,
logging, and other non-volatile system data.

------------------------------------------------------------------------

## 🔄 USB-to-UART Debug & Logging

A dedicated USB interface is implemented using:

**CP2105-F01-GMR**

The USB-to-UART subsystem provides a convenient development and
diagnostic interface between the radar platform and a host computer.

Features include:

-   USB interface
-   UART communication
-   Debug logging
-   Radar MSS logging interface
-   USB power input
-   Status indication
-   Dedicated test point
-   Configurable UART control signals

This interface is particularly useful during radar firmware development,
system bring-up, and field diagnostics.

------------------------------------------------------------------------

## 🧭 9-Axis Motion Sensor

The platform includes a **BNO085** 9-axis sensor for motion and
orientation information.

The sensor subsystem provides:

-   3-axis accelerometer
-   3-axis gyroscope
-   3-axis magnetometer
-   I²C interface
-   Interrupt output
-   Reset control
-   Boot control
-   Clock-selection control
-   Dedicated 32.768 kHz crystal
-   Sensor configuration and pull-up networks

The sensor communicates with the radar processor through the system I²C
interface.

------------------------------------------------------------------------

## 💾 I²C EEPROM

A dedicated EEPROM is included using:

**CAT24C08TDI-GT3**

The memory provides non-volatile storage for system configuration,
calibration parameters, identification data, or other
application-specific information.

The design includes:

-   I²C interface
-   Write-protect control
-   Address configuration
-   Dedicated pull-ups
-   3.3 V supply
-   I²C expansion header

------------------------------------------------------------------------

## 🧩 I/O & Control Interfaces

The I/O section provides access to important radar control and
diagnostic signals, including:

-   Reset
-   Warm reset
-   Synchronization input/output
-   Error input/output
-   Host interrupt
-   GPIO
-   GPADC inputs
-   SPI
-   QSPI
-   UART / RS232
-   JTAG
-   PMIC control
-   Radar clock signals

A dedicated crystal oscillator provides the radar reference clock, with
selectable clock and SOP configuration signals.

------------------------------------------------------------------------

## 🔋 Input Power & Power Selection

The platform supports an external **5 V input** through a dedicated DC
power connector.

The power section includes:

-   5 V input
-   USB power input
-   Power filtering
-   Input protection / filtering
-   Power selection
-   Load-switch control
-   Dedicated power test points

The design provides a controlled power path to the radar and peripheral
subsystems.

------------------------------------------------------------------------

## 🛠️ PCB Design Highlights

The hardware architecture is intended for high-performance automotive
radar electronics, with emphasis on:

-   High-frequency 77GHz RF design
-   Integrated radar antenna
-   Controlled RF return paths
-   Dedicated RF power filtering
-   Multi-layer PCB stackup
-   Dedicated ground planes
-   Separate power domains
-   High-density BGA routing
-   High-speed digital interfaces
-   Differential CAN routing
-   USB high-speed signal integrity
-   Short RF and clock paths
-   Thermal and power-integrity considerations
-   Automotive-grade component selection

The documented PCB stackup is a **6-layer structure** with dedicated
ground and power/reference layers and a nominal finished thickness of
approximately **1.51 mm**.

------------------------------------------------------------------------

## 📐 PCB Stackup

The documented stackup consists of:

  Layer   Function
  ------- ---------------
  L1      Top Signal
  L2      Ground Plane
  L3      Power
  L4      Signal
  L5      Ground Plane
  L6      Bottom Signal

The stackup is designed to provide controlled reference planes for
high-speed digital and RF routing.

------------------------------------------------------------------------

## 📂 Repository Contents

The repository is intended to contain:

-   Altium Designer schematic files
-   PCB layout files
-   Gerber / manufacturing files
-   Bill of Materials (BOM)
-   Schematic PDF
-   PCB layout documentation
-   3D board views
-   Stackup documentation
-   System block diagrams
-   Component documentation
-   Design notes
-   Prototype and validation documentation

------------------------------------------------------------------------

## 📑 Schematic Organization

The current schematic is organized into seven functional sheets:

  Sheet    Description
  -------- ------------------------------
  **01**   Title Page / System Overview
  **02**   PMIC Design
  **03**   Power Section
  **04**   I/O Section
  **05**   Flash / USB-to-UART
  **06**   9-Axis Sensor / EEPROM
  **07**   CAN Interfaces

This structured architecture separates the RF processor, power,
communication, memory, sensing, and debugging functions for easier
development and validation.

------------------------------------------------------------------------

## 🎯 Design Focus

This project focuses on developing a **compact automotive 77GHz radar
hardware platform** with emphasis on:

-   Blind spot detection applications
-   High-frequency RF integration
-   Automotive communication
-   Reliable power architecture
-   High-speed digital interfaces
-   Radar firmware and data logging
-   Sensor integration
-   Hardware diagnostics
-   PCB signal integrity
-   Automotive-grade hardware implementation

The design combines radar sensing, embedded processing, vehicle
communication, diagnostics, and auxiliary sensing into a single
integrated platform.

------------------------------------------------------------------------

## 🚧 Project Status

**Status: Hardware Development / Prototype**

The project is currently in the hardware development stage. Schematic
implementation, PCB layout, manufacturing preparation, prototype
fabrication, hardware bring-up, RF validation, and system testing form
part of the development process.

> **Note:** Final RF performance depends on PCB stackup, antenna
> implementation, RF layout, manufacturing tolerances,
> enclosure/mechanical integration, and system-level calibration.

------------------------------------------------------------------------

## 👨‍💻 Author

**Usman Haider**

Hardware Design Engineer

**TraceForge Technologies**
