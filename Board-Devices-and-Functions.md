# Board devices and functions

This is the canonical device reference for **EPEM**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **EPEM ESP32-C6 ATM90E36 2.2611.102 Schematic.pdf** (2 sheets).

EPEM has E32 and E36 variants. The current table describes the reviewed E36 Version 2 schematic. The E32 variant uses an ATM90E32-family meter, so channel count, meter register configuration, and calibration must follow its own schematic and firmware settings. Ethernet does not imply that the board includes PoE circuitry.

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
| E32 | EPEM ESP32-C6 ATM90E32 1.2509.104 Schematic.pdf | ATM90E32-family meter; three phase-current inputs |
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
