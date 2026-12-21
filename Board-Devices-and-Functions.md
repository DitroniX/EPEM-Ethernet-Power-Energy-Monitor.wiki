# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)

### EPEM E36

<a href="https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/01cea7b134f9d890f4e2d99b7133c0e75a112393/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.pdf?v=48e2aebe4420625b" target="_blank" rel="noopener noreferrer">Printable PDF — EPEM E36 — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/01cea7b134f9d890f4e2d99b7133c0e75a112393/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.png?v=97e1276724b2bf59" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/01cea7b134f9d890f4e2d99b7133c0e75a112393/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.png?v=97e1276724b2bf59" alt="EPEM E36 board devices and interfaces diagram" /></a>

### EPEM E32

<a href="https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/01cea7b134f9d890f4e2d99b7133c0e75a112393/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.pdf?v=739097f9af77f9a7" target="_blank" rel="noopener noreferrer">Printable PDF — EPEM E32 — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/01cea7b134f9d890f4e2d99b7133c0e75a112393/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.png?v=88a613f351e606b3" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/01cea7b134f9d890f4e2d99b7133c0e75a112393/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.png?v=88a613f351e606b3" alt="EPEM E32 board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **EPEM**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **EPEM ESP32-C6 ATM90E36 2.2611.102 Schematic.pdf** (2 sheets).

EPEM has E32 and E36 variants. Shared devices are listed below, with the metering and schematic differences identified in the variant table. Channel count, meter register configuration, and calibration must follow the assembled variant. Ethernet does not imply that the board includes PoE circuitry.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C6 | Runs the application and provides the board GPIO and wireless interfaces. | ESP32-C6 framework; peripheral GPIO, I2C, SPI, and UART APIs |
| ATM90E32 / ATM90E36A | Variant-specific metering device: E32 measures three phase-current channels; E36 adds its neutral-current channel. | SPI through the correct meter-family driver, channel configuration, and calibration |
| W5500 | Provides wired Ethernet through the RJ45 connection and magnetics. | SPI; use the Ethernet implementation selected by the firmware |
| TMP102 | Measures temperature at the PCB sensor location and provides an alert output. | I2C; TMP102 driver or register access |
| DS3231SN | Provides real-time clock and alarm functions with a backup-battery connection. | I2C; DS3231 driver or register access |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| RS-485 transceiver | Connects the MCU serial interface to the differential RS-485 bus. Modbus and DMX are application protocols, not functions implemented by the transceiver alone. | UART plus transmit/receive direction GPIO; protocol code when required |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| WS2812B status LED | Provides an addressable RGB status indication. | LED data GPIO; use the LED driver selected by the example |

## E32 and E36 variants

| Variant | Latest schematic reviewed | Metering difference |
| --- | --- | --- |
| E32 | Latest diagram source: EPEM ESP32-C6 ATM90E32 1.2605.105.sch; existing published PDF: 1.2509.104 | ATM90E32-family meter; three phase-current inputs |
| E36 Version 2 | EPEM ESP32-C6 ATM90E36 2.2611.102 Schematic.pdf | ATM90E36A; three phase-current inputs plus neutral |

The E32 and E36 schematics each show ESP32-C6, W5500 Ethernet, TMP102, a DS3231 clock, EEPROM, and RS-485. Their firmware meter selection and pin configuration must match the assembled variant.

## Interface and component references

- [GPIO Connections](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/GPIO-Connections)
- [GPIO Matrix](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/GPIO-Matrix)
- [RS‐485](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/RS%E2%80%90485)
- [TMP102 Temperature Sensor](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/TMP102-Temperature-Sensor)
- [What is RS‐485](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/What-is-RS%E2%80%90485)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

### FLEX LITE Test Code for EPEM ATM90E32

[Build configuration](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Code/PlatformIO/FLEX%20LITE%20Test%20Code%20for%20EPEM%20ATM90E32/platformio.ini) · [Project README](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Code/PlatformIO/FLEX%20LITE%20Test%20Code%20for%20EPEM%20ATM90E32/README.md)

- `gyverlibs/GyverOLED@^1.6.1`
- `adafruit/Adafruit NeoPixel @ ^1.15.2`

### FLEX LITE Test Code for EPEM ATM90E36

[Build configuration](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Code/PlatformIO/FLEX%20LITE%20Test%20Code%20for%20EPEM%20ATM90E36/platformio.ini) · [Project README](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Code/PlatformIO/FLEX%20LITE%20Test%20Code%20for%20EPEM%20ATM90E36/README.md)

- `gyverlibs/GyverOLED@^1.6.1`
- `adafruit/Adafruit NeoPixel @ ^1.15.2`

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
