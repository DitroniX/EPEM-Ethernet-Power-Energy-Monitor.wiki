# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Schematic-Diagrams) provide the component-level wiring.

## EPEM E36 — 2.2611.102

<a href="https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — EPEM E36 — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.png" alt="EPEM E36 board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- ATM90E36A: three phase + neutral current.
- W5500 and metering share SPI; separate selects.
- AP63203 → 3.3 V; LM2775 → auxiliary 5 V.

Schematic source: **EPEM ESP32-C6 ATM90E36 2.2611.102.sch**, 2 sheets. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 297 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| R54 | 100K | 1 | SPI, radio, and storage |
| R55 | 1K0 | 1 | SPI, radio, and storage |
| CF1 | TP | 2 | SPI, radio, and storage |
| CF2 | TP | 2 | SPI, radio, and storage |
| ZX1 | TP | 2 | SPI, radio, and storage |
| WO | TP | 2 | SPI, radio, and storage |
| I1N | TP | 2 | SPI, radio, and storage |
| I1P | TP | 2 | SPI, radio, and storage |
| 1(A) | PJ321 | 1 | Supporting circuitry and interconnect |
| R1 | 2R4 | 1 | Supporting circuitry and interconnect |
| R4 | 2R4 | 1 | Supporting circuitry and interconnect |
| C9 | 18n | 1 | SPI, radio, and storage |
| C7 | 18n | 1 | SPI, radio, and storage |
| R13 | 1K0 | 1 | SPI, radio, and storage |
| R2 | 1K0 | 1 | SPI, radio, and storage |
| 2(B) | PJ321 | 1 | Supporting circuitry and interconnect |
| R18 | 2R4 | 1 | Supporting circuitry and interconnect |
| R22 | 2R4 | 1 | Supporting circuitry and interconnect |
| C16 | 18n | 1 | SPI, radio, and storage |
| C14 | 18n | 1 | SPI, radio, and storage |
| R29 | 1K0 | 1 | SPI, radio, and storage |
| R19 | 1K0 | 1 | SPI, radio, and storage |
| 3(C) | PJ321 | 1 | Supporting circuitry and interconnect |
| R31 | 2R4 | 1 | Supporting circuitry and interconnect |
| R35 | 2R4 | 1 | Supporting circuitry and interconnect |
| C20 | 18n | 1 | SPI, radio, and storage |
| C18 | 18n | 1 | SPI, radio, and storage |
| R38 | 1K0 | 1 | SPI, radio, and storage |
| R33 | 1K0 | 1 | SPI, radio, and storage |
| 4(N) | PJ321 | 1 | Supporting circuitry and interconnect |
| R43 | 2R4 | 1 | Supporting circuitry and interconnect |
| R45 | 2R4 | 1 | Supporting circuitry and interconnect |
| C32 | 18n | 1 | SPI, radio, and storage |
| C30 | 18n | 1 | SPI, radio, and storage |
| R47 | 1K0 | 1 | SPI, radio, and storage |
| R44 | 1K0 | 1 | SPI, radio, and storage |
| C12 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C13 | 100n 25V | 1 | Supporting circuitry and interconnect |
| U1 | ATM90E36A-AU | 1 | SPI, radio, and storage |
| X1 | 16.384MHz | 1 | SPI, radio, and storage |
| C4 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C3 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C5 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C6 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C11 | 100n 25V | 1 | SPI, radio, and storage |
| JP2 | DNP | 1 | Supporting circuitry and interconnect |
| JP6 | DNP | 1 | Supporting circuitry and interconnect |
| JP12 | DNP | 1 | Supporting circuitry and interconnect |
| JP19 | DNP | 1 | Supporting circuitry and interconnect |
| I2N | TP | 2 | SPI, radio, and storage |
| I2P | TP | 2 | SPI, radio, and storage |
| I3N | TP | 2 | SPI, radio, and storage |
| I3P | TP | 2 | SPI, radio, and storage |
| I4N | TP | 2 | SPI, radio, and storage |
| I4P | TP | 2 | SPI, radio, and storage |
| R57 | 1K0 | 1 | SPI, radio, and storage |
| R56 | 1K0 | 1 | SPI, radio, and storage |
| R53 | 100K | 1 | SPI, radio, and storage |
| R52 | 100K | 1 | SPI, radio, and storage |
| C22 | 18n | 1 | SPI, radio, and storage |
| C23 | 18n | 1 | SPI, radio, and storage |
| C24 | 18n | 1 | SPI, radio, and storage |
| C25 | 18n | 1 | SPI, radio, and storage |
| C26 | 18n | 1 | SPI, radio, and storage |
| C27 | 18n | 1 | SPI, radio, and storage |
| R34 | DNP | 1 | Supporting circuitry and interconnect |
| D1 | Red | 1 | Supporting circuitry and interconnect |
| D2 | Green | 1 | Supporting circuitry and interconnect |
| D3 | Blue | 1 | Supporting circuitry and interconnect |
| D4 | Yellow | 1 | Supporting circuitry and interconnect |
| CF3 | TP | 2 | SPI, radio, and storage |
| CF4 | TP | 2 | SPI, radio, and storage |
| ZX2 | TP | 2 | SPI, radio, and storage |
| ZX3 | TP | 2 | SPI, radio, and storage |
| IRQ1 | TP | 2 | SPI, radio, and storage |
| IRQ2 | TP | 2 | SPI, radio, and storage |
| VP1 | TP | 2 | SPI, radio, and storage |
| VP2 | TP | 2 | SPI, radio, and storage |
| VP3 | TP | 2 | SPI, radio, and storage |
| RST | TP | 2 | SPI, radio, and storage |
| R40 | 1K0 | 1 | SPI, radio, and storage |
| R41 | 1K0 | 1 | SPI, radio, and storage |
| R42 | 1K0 | 1 | SPI, radio, and storage |
| R23 | 5K1 | 1 | SPI, radio, and storage |
| R9 | 5K1 | 1 | Controller and host |
| R10 | 5K1 | 1 | I²C devices |
| R12 | 5K1 | 1 | I²C devices |
| R14 | 5K1 | 1 | SPI, radio, and storage |
| R16 | 5K1 | 1 | SPI, radio, and storage |
| R17 | 5K1 | 1 | SPI, radio, and storage |
| R21 | 5K1 | 1 | SPI, radio, and storage |
| R5 | 5K1 | 1 | SPI, radio, and storage |
| R6 | 5K1 | 1 | SPI, radio, and storage |
| R7 | 5K1 | 1 | SPI, radio, and storage |
| R8 | 5K1 | 1 | SPI, radio, and storage |
| D12 | Blue | 2 | Supporting circuitry and interconnect |
| R82 | 5K1 | 2 | Supporting circuitry and interconnect |
| R11 | 1K0 | 1 | Supporting circuitry and interconnect |
| R15 | 1K0 | 1 | Supporting circuitry and interconnect |
| C8 | 18n | 1 | Supporting circuitry and interconnect |
| C10 | 18n | 1 | Supporting circuitry and interconnect |
| R26 | 1K0 | 1 | Supporting circuitry and interconnect |
| R30 | 1K0 | 1 | Supporting circuitry and interconnect |
| C15 | 18n | 1 | Supporting circuitry and interconnect |
| C17 | 18n | 1 | Supporting circuitry and interconnect |
| R36 | 1K0 | 1 | Supporting circuitry and interconnect |
| R39 | 1K0 | 1 | Supporting circuitry and interconnect |
| C19 | 18n | 1 | Supporting circuitry and interconnect |
| C21 | 18n | 1 | Supporting circuitry and interconnect |
| R46 | 1K0 | 1 | Supporting circuitry and interconnect |
| R48 | 1K0 | 1 | Supporting circuitry and interconnect |
| C31 | 18n | 1 | Supporting circuitry and interconnect |
| C33 | 18n | 1 | Supporting circuitry and interconnect |
| +3V1 | TP | 2 | Supporting circuitry and interconnect |
| +VBUS | TP | 2 | Supporting circuitry and interconnect |
| H4 | HOLE-PAD | 2 | Supporting circuitry and interconnect |
| H3 | HOLE-PAD | 2 | Supporting circuitry and interconnect |
| H2 | HOLE-PAD | 2 | Supporting circuitry and interconnect |
| H1 | HOLE-PAD | 2 | Supporting circuitry and interconnect |
| U2 | ESP32-C6 U.FL | 1 | Controller and host |
| C2 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C1 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| D10 | Red | 2 | Supporting circuitry and interconnect |
| R80 | 5K1 | 2 | Controller and host |
| S1 | TS-1010 | 2 | Controller and host |
| C86 | 100n 25V | 2 | Controller and host |
| S2 | TS-1010 | 2 | Controller and host |
| C87 | 100n 25V | 2 | Controller and host |
| JP23 | 2P | 1 | Supporting circuitry and interconnect |
| JP24 | 2P | 1 | Supporting circuitry and interconnect |
| U7 | TMP102 | 1 | I²C devices |
| C52 | 100n 25V | 1 | Supporting circuitry and interconnect |
| U3 | P24C64C | 1 | I²C devices |
| C29 | 100n 25V | 1 | Supporting circuitry and interconnect |
| R58 | 5K1 | 1 | I²C devices |
| JP11 | 2P | 1 | SPI, radio, and storage |
| JP14 | 2P | 1 | SPI, radio, and storage |
| JP15 | 2P | 1 | SPI, radio, and storage |
| JP17 | 2P | 1 | SPI, radio, and storage |
| JP8 | 3P | 1 | SPI, radio, and storage |
| JP9 | 3P | 1 | SPI, radio, and storage |
| R28 | 5K1 | 1 | Supporting circuitry and interconnect |
| R32 | 5K1 | 1 | Supporting circuitry and interconnect |
| JP18 | 2P | 1 | SPI, radio, and storage |
| JP21 | 2P | 1 | SPI, radio, and storage |
| R25 | 5K1 | 1 | Controller and host |
| U4 | DS3231SN | 1 | I²C devices |
| R37 | 5K1 | 1 | Controller and host |
| C28 | 100n 25V | 1 | Supporting circuitry and interconnect |
| J2 | Batt | 1 | Supporting circuitry and interconnect |
| !RST_RTC | TP | 2 | I²C devices |
| C34 | DNP | 1 | Supporting circuitry and interconnect |
| JP1 | 3P | 1 | Supporting circuitry and interconnect |
| JP3 | 3P | 1 | Supporting circuitry and interconnect |
| JP4 | 3P | 1 | Supporting circuitry and interconnect |
| JP7 | 3P | 1 | Supporting circuitry and interconnect |
| JP10 | 3P | 1 | Supporting circuitry and interconnect |
| JP13 | 3P | 1 | Supporting circuitry and interconnect |
| JP16 | 3P | 1 | Supporting circuitry and interconnect |
| JP20 | 3P | 1 | Supporting circuitry and interconnect |
| JP5 | 3P | 1 | SPI, radio, and storage |
| R20 | 5K1 | 1 | Supporting circuitry and interconnect |
| U11 | W5500 | 2 | SPI, radio, and storage |
| X2 | 25MHz | 2 | SPI, radio, and storage |
| J7 | RJ45 | 2 | Supporting circuitry and interconnect |
| R65 | 10R | 2 | Supporting circuitry and interconnect |
| R66 | 10R | 2 | Supporting circuitry and interconnect |
| R69 | 10R | 2 | Supporting circuitry and interconnect |
| R68 | 10R | 2 | Supporting circuitry and interconnect |
| R74 | 1K0 | 2 | Supporting circuitry and interconnect |
| R77 | 1K0 | 2 | Supporting circuitry and interconnect |
| C65 | 18pF | 2 | Supporting circuitry and interconnect |
| C66 | 18pF | 2 | Supporting circuitry and interconnect |
| R76 | 5K1 | 2 | Supporting circuitry and interconnect |
| R64 | 5K1 | 2 | SPI, radio, and storage |
| C62 | 100n 25V | 2 | Supporting circuitry and interconnect |
| R78 | 12K4 0.5% | 2 | Supporting circuitry and interconnect |
| R75 | DNP | 2 | Supporting circuitry and interconnect |
| R67 | 49R9 | 2 | Supporting circuitry and interconnect |
| R70 | 49R9 | 2 | Supporting circuitry and interconnect |
| C58 | 6n8 6V3 | 2 | Supporting circuitry and interconnect |
| C63 | 6n8 6V3 | 2 | Supporting circuitry and interconnect |
| R71 | 10R | 2 | Supporting circuitry and interconnect |
| C67 | 22n | 2 | Supporting circuitry and interconnect |
| R59 | 49R9 | 2 | Supporting circuitry and interconnect |
| R60 | 49R9 | 2 | Supporting circuitry and interconnect |
| C53 | 10n | 2 | Supporting circuitry and interconnect |
| C69 | 10n | 2 | Supporting circuitry and interconnect |
| C68 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| R79 | 10R | 2 | Supporting circuitry and interconnect |
| D8 | Green | 2 | Controller and host |
| R63 | 5K1 | 2 | Supporting circuitry and interconnect |
| R62 | 5K1 | 2 | Supporting circuitry and interconnect |
| R61 | 5K1 | 2 | Supporting circuitry and interconnect |
| FB1 | FB 380mR | 2 | Supporting circuitry and interconnect |
| C75 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C76 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C72 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C73 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C74 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C77 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C78 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C79 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C80 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C61 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C82 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| !PGM | TP | 2 | Controller and host |
| !RST | TP | 2 | Controller and host |
| D7 | B140HW-7 | 2 | Supporting circuitry and interconnect |
| DTR | TP | 2 | Serial interfaces and programming |
| RTS | TP | 2 | Serial interfaces and programming |
| J6 | TYPE C | 2 | Serial interfaces and programming |
| R72 | 5K1 | 2 | Supporting circuitry and interconnect |
| R73 | 5K1 | 2 | Supporting circuitry and interconnect |
| U8 | UMH3N | 2 | Serial interfaces and programming |
| U9 | TPD4E1U06DCKR | 2 | Serial interfaces and programming |
| U10 | CH343P | 2 | Serial interfaces and programming |
| C60 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C59 | 22U 25V | 2 | Supporting circuitry and interconnect |
| C55 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C57 | 100n 25V | 2 | Supporting circuitry and interconnect |
| J8 | TYPE C | 2 | Controller and host |
| R84 | 5K1 | 2 | Supporting circuitry and interconnect |
| R85 | 5K1 | 2 | Supporting circuitry and interconnect |
| U12 | TPD4E1U06DCKR | 2 | Serial interfaces and programming |
| D9 | B140HW-7 | 2 | Supporting circuitry and interconnect |
| U13 | CS48520AD | 2 | Serial interfaces and programming |
| R89 | 5K1 | 2 | Supporting circuitry and interconnect |
| R91 | 5K1 | 2 | Supporting circuitry and interconnect |
| R87 | 5K1 | 2 | Controller and host |
| R88 | 120R | 2 | Serial interfaces and programming |
| R86 | 5K1 | 2 | Serial interfaces and programming |
| R90 | 5K1 | 2 | Serial interfaces and programming |
| D14 | SM712 | 2 | Serial interfaces and programming |
| JP26 | 2P | 2 | Serial interfaces and programming |
| JP25 | PINHD-1X4R | 2 | I²C devices |
| C84 | 100n 25V | 2 | Supporting circuitry and interconnect |
| J10 | PAD-SJ2W-CLOSED | 2 | Supporting circuitry and interconnect |
| J9 | PAD-SJ2W-CLOSED | 2 | Supporting circuitry and interconnect |
| U6 | AP63203WU-7 | 1 | Supply and power distribution |
| L1 | 4u7 | 1 | Supporting circuitry and interconnect |
| D5 | B140HW-7 | 1 | Supporting circuitry and interconnect |
| C43 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C50 | 100n 25V | 1 | Supporting circuitry and interconnect |
| F1 | 500mA/1A | 1 | Supporting circuitry and interconnect |
| C38 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C39 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C37 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C36 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C35 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| RS485_EN | TP | 2 | Controller and host |
| D16 | Red | 2 | Controller and host |
| D13 | Red | 2 | Supporting circuitry and interconnect |
| R83 | 12K4 0.5% | 2 | Supporting circuitry and interconnect |
| U5 | LM2775DSGR | 1 | Supply and power distribution |
| D6 | WS2812B | 1 | GPIO, analogue, and local control |
| C51 | 4u7 6V3 | 1 | Supporting circuitry and interconnect |
| C41 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C42 | 4u7 6V3 | 1 | Supporting circuitry and interconnect |
| D15 | Yellow | 2 | Controller and host |
| R50 | 100K | 1 | Controller and host |
| R51 | 1K0 | 1 | Controller and host |
| LED | TP | 2 | Controller and host |
| !INT_ETH | TP | 2 | Controller and host |
| DCV | TP | 2 | Controller and host |
| C85 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C44 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C54 | 10n | 2 | Supporting circuitry and interconnect |
| C81 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C83 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C56 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C40 | 4u7 6V3 | 1 | Supporting circuitry and interconnect |
| +5V_ISO | TP | 2 | Supporting circuitry and interconnect |
| +3V3A | TP | 2 | Supporting circuitry and interconnect |
| R27 | 5K1 | 1 | Controller and host |
| IO | TP | 2 | Controller and host |
| R3 | 5K1 | 1 | Controller and host |
| J3 | KF350-2 | 1 | Supporting circuitry and interconnect |
| J4 | KF350-2 | 1 | Supporting circuitry and interconnect |
| J11 | KF350-2 | 2 | Serial interfaces and programming |
| C45 | 22U 25V | 1 | Supporting circuitry and interconnect |
| C46 | 22U 25V | 1 | Supporting circuitry and interconnect |
| C47 | 22U 25V | 1 | Supporting circuitry and interconnect |
| C48 | 22U 25V | 1 | Supporting circuitry and interconnect |
| C49 | 22U 25V | 1 | Supporting circuitry and interconnect |
| JP22 | 2P | 1 | Supporting circuitry and interconnect |
| Q1 | BSS138 | 1 | GPIO, analogue, and local control |
| D11 | Red | 2 | Supporting circuitry and interconnect |
| R81 | 5K1 | 2 | Controller and host |
| ALM | TP | 2 | I²C devices |
| J5 | KF350-2 | 1 | Supporting circuitry and interconnect |
| C64 | 100n 25V | 2 | Serial interfaces and programming |
| R49 | DNP | 1 | Controller and host |
| J1 | PAD-JUMPER-SMD-3 | 1 | Controller and host |
| C70 | 1n | 2 | Supporting circuitry and interconnect |
| C71 | 4u7 6V3 | 2 | SPI, radio, and storage |
| C89 | 1000u 6V3 | 1 | Supporting circuitry and interconnect |

</details>

## EPEM E32 — 1.2605.105

<a href="https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — EPEM E32 — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.png" alt="EPEM E32 board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- ATM90E32AS: three phase current channels.
- W5500 and metering share SPI; separate selects.
- AP63203 → 3.3 V; LM2775 → auxiliary 5 V.

Schematic source: **EPEM ESP32-C6 ATM90E32 1.2605.105.sch**, 2 sheets. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 271 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| R52 | 100K | 1 | SPI, radio, and storage |
| R53 | 1K0 | 1 | SPI, radio, and storage |
| CF1 | TP | 2 | SPI, radio, and storage |
| CF2 | TP | 2 | SPI, radio, and storage |
| ZX1 | TP | 2 | SPI, radio, and storage |
| WO | TP | 2 | SPI, radio, and storage |
| I1N | TP | 2 | SPI, radio, and storage |
| I1P | TP | 2 | SPI, radio, and storage |
| 1(A) | PJ321 | 1 | Supporting circuitry and interconnect |
| R2 | 2R4 | 1 | Supporting circuitry and interconnect |
| R5 | 2R4 | 1 | Supporting circuitry and interconnect |
| C9 | 18n | 1 | SPI, radio, and storage |
| C7 | 18n | 1 | SPI, radio, and storage |
| R14 | 1K0 | 1 | SPI, radio, and storage |
| R3 | 1K0 | 1 | SPI, radio, and storage |
| 2(B) | PJ321 | 1 | Supporting circuitry and interconnect |
| R19 | 2R4 | 1 | Supporting circuitry and interconnect |
| R23 | 2R4 | 1 | Supporting circuitry and interconnect |
| C16 | 18n | 1 | SPI, radio, and storage |
| C14 | 18n | 1 | SPI, radio, and storage |
| R28 | 1K0 | 1 | SPI, radio, and storage |
| R20 | 1K0 | 1 | SPI, radio, and storage |
| 3(C) | PJ321 | 1 | Supporting circuitry and interconnect |
| R30 | 2R4 | 1 | Supporting circuitry and interconnect |
| R34 | 2R4 | 1 | Supporting circuitry and interconnect |
| C20 | 18n | 1 | SPI, radio, and storage |
| C18 | 18n | 1 | SPI, radio, and storage |
| R37 | 1K0 | 1 | SPI, radio, and storage |
| R32 | 1K0 | 1 | SPI, radio, and storage |
| C12 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C13 | 100n 25V | 1 | Supporting circuitry and interconnect |
| U1 | ATM90E32AS | 1 | SPI, radio, and storage |
| X1 | 16.384MHz | 1 | SPI, radio, and storage |
| C4 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C3 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C5 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C6 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C11 | 100n 25V | 1 | SPI, radio, and storage |
| JP2 | DNP | 1 | Supporting circuitry and interconnect |
| JP6 | DNP | 1 | Supporting circuitry and interconnect |
| JP12 | DNP | 1 | Supporting circuitry and interconnect |
| I2N | TP | 2 | SPI, radio, and storage |
| I2P | TP | 2 | SPI, radio, and storage |
| I3N | TP | 2 | SPI, radio, and storage |
| I3P | TP | 2 | SPI, radio, and storage |
| R55 | 1K0 | 1 | SPI, radio, and storage |
| R54 | 1K0 | 1 | SPI, radio, and storage |
| R51 | 100K | 1 | SPI, radio, and storage |
| R50 | 100K | 1 | SPI, radio, and storage |
| C22 | 18n | 1 | SPI, radio, and storage |
| C23 | 18n | 1 | SPI, radio, and storage |
| C24 | 18n | 1 | SPI, radio, and storage |
| C25 | 18n | 1 | SPI, radio, and storage |
| C26 | 18n | 1 | SPI, radio, and storage |
| C27 | 18n | 1 | SPI, radio, and storage |
| R33 | DNP | 1 | Supporting circuitry and interconnect |
| D1 | Red | 1 | Supporting circuitry and interconnect |
| D2 | Green | 1 | Supporting circuitry and interconnect |
| D3 | Blue | 1 | Supporting circuitry and interconnect |
| D4 | Yellow | 1 | Supporting circuitry and interconnect |
| CF3 | TP | 2 | SPI, radio, and storage |
| CF4 | TP | 2 | SPI, radio, and storage |
| ZX2 | TP | 2 | SPI, radio, and storage |
| ZX3 | TP | 2 | SPI, radio, and storage |
| IRQ1 | TP | 2 | SPI, radio, and storage |
| IRQ2 | TP | 2 | SPI, radio, and storage |
| VP1 | TP | 2 | SPI, radio, and storage |
| VP2 | TP | 2 | SPI, radio, and storage |
| VP3 | TP | 2 | SPI, radio, and storage |
| RST | TP | 2 | SPI, radio, and storage |
| R39 | 1K0 | 1 | SPI, radio, and storage |
| R40 | 1K0 | 1 | SPI, radio, and storage |
| R41 | 1K0 | 1 | SPI, radio, and storage |
| R18 | 5K1 | 1 | SPI, radio, and storage |
| R1 | 5K1 | 1 | Controller and host |
| R4 | 5K1 | 1 | I²C devices |
| R10 | 5K1 | 1 | I²C devices |
| R11 | 5K1 | 1 | SPI, radio, and storage |
| R13 | 5K1 | 1 | SPI, radio, and storage |
| R15 | 5K1 | 1 | SPI, radio, and storage |
| R17 | 5K1 | 1 | SPI, radio, and storage |
| R6 | 5K1 | 1 | SPI, radio, and storage |
| R7 | 5K1 | 1 | SPI, radio, and storage |
| R8 | 5K1 | 1 | SPI, radio, and storage |
| R9 | 5K1 | 1 | SPI, radio, and storage |
| D6 | Blue | 2 | Supporting circuitry and interconnect |
| R25 | 5K1 | 2 | Supporting circuitry and interconnect |
| R12 | 1K0 | 1 | Supporting circuitry and interconnect |
| R16 | 1K0 | 1 | Supporting circuitry and interconnect |
| C8 | 18n | 1 | Supporting circuitry and interconnect |
| C10 | 18n | 1 | Supporting circuitry and interconnect |
| R26 | 1K0 | 1 | Supporting circuitry and interconnect |
| R29 | 1K0 | 1 | Supporting circuitry and interconnect |
| C15 | 18n | 1 | Supporting circuitry and interconnect |
| C17 | 18n | 1 | Supporting circuitry and interconnect |
| R35 | 1K0 | 1 | Supporting circuitry and interconnect |
| R38 | 1K0 | 1 | Supporting circuitry and interconnect |
| C19 | 18n | 1 | Supporting circuitry and interconnect |
| C21 | 18n | 1 | Supporting circuitry and interconnect |
| +3V3 | TP | 2 | Supporting circuitry and interconnect |
| +VBUS | TP | 2 | Supporting circuitry and interconnect |
| H4 | HOLE-PAD | 2 | Supporting circuitry and interconnect |
| H3 | HOLE-PAD | 2 | Supporting circuitry and interconnect |
| H2 | HOLE-PAD | 2 | Supporting circuitry and interconnect |
| H1 | HOLE-PAD | 2 | Supporting circuitry and interconnect |
| U2 | ESP32-C6 U.FL | 1 | Controller and host |
| C2 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C1 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| D5 | Red | 2 | Supporting circuitry and interconnect |
| R24 | 5K1 | 2 | Controller and host |
| S1 | TS-1010 | 2 | Controller and host |
| C74 | 100n 25V | 2 | Controller and host |
| S2 | TS-1010 | 2 | Controller and host |
| C75 | 100n 25V | 2 | Controller and host |
| JP23 | 2P | 1 | Supporting circuitry and interconnect |
| JP24 | 2P | 1 | Supporting circuitry and interconnect |
| U7 | TMP102 | 1 | I²C devices |
| C48 | 100n 25V | 1 | Supporting circuitry and interconnect |
| U4 | P24C64C | 1 | I²C devices |
| C32 | 100n 25V | 1 | Supporting circuitry and interconnect |
| R56 | 5K1 | 1 | I²C devices |
| JP15 | 2P | 1 | SPI, radio, and storage |
| JP17 | 2P | 1 | SPI, radio, and storage |
| JP8 | 3P | 1 | SPI, radio, and storage |
| JP9 | 3P | 1 | SPI, radio, and storage |
| R27 | 5K1 | 1 | Supporting circuitry and interconnect |
| R31 | 5K1 | 1 | Supporting circuitry and interconnect |
| JP18 | 2P | 1 | SPI, radio, and storage |
| JP21 | 2P | 1 | SPI, radio, and storage |
| R22 | 5K1 | 1 | Controller and host |
| U3 | DS3231SN | 1 | I²C devices |
| R36 | 5K1 | 1 | Controller and host |
| C28 | 100n 25V | 1 | Supporting circuitry and interconnect |
| J1 | Batt | 1 | Supporting circuitry and interconnect |
| !RST_RTC | TP | 2 | I²C devices |
| C34 | DNP | 1 | Supporting circuitry and interconnect |
| JP1 | 3P | 1 | Supporting circuitry and interconnect |
| JP3 | 3P | 1 | Supporting circuitry and interconnect |
| JP4 | 3P | 1 | Supporting circuitry and interconnect |
| JP7 | 3P | 1 | Supporting circuitry and interconnect |
| JP10 | 3P | 1 | Supporting circuitry and interconnect |
| JP13 | 3P | 1 | Supporting circuitry and interconnect |
| U11 | WIZnet W5500 | 2 | SPI, radio, and storage |
| X2 | 25MHz | 2 | SPI, radio, and storage |
| J4 | RJ45 | 2 | Supporting circuitry and interconnect |
| R64 | 10R | 2 | Supporting circuitry and interconnect |
| R65 | 10R | 2 | Supporting circuitry and interconnect |
| R68 | 10R | 2 | Supporting circuitry and interconnect |
| R67 | 10R | 2 | Supporting circuitry and interconnect |
| R74 | 1K0 | 2 | Supporting circuitry and interconnect |
| R77 | 1K0 | 2 | Supporting circuitry and interconnect |
| C58 | 18pF | 2 | Supporting circuitry and interconnect |
| C59 | 18pF | 2 | Supporting circuitry and interconnect |
| R63 | 5K1 | 2 | Supporting circuitry and interconnect |
| R62 | 5K1 | 2 | SPI, radio, and storage |
| C56 | 100n 25V | 2 | Supporting circuitry and interconnect |
| R78 | 12K4 | 2 | Supporting circuitry and interconnect |
| R75 | DNP | 2 | Supporting circuitry and interconnect |
| R66 | 49R9 | 2 | Supporting circuitry and interconnect |
| R69 | 49R9 | 2 | Supporting circuitry and interconnect |
| C52 | 6n8 6V3 | 2 | Supporting circuitry and interconnect |
| C57 | 6n8 6V3 | 2 | Supporting circuitry and interconnect |
| R70 | 10R | 2 | Supporting circuitry and interconnect |
| C60 | 22n | 2 | Supporting circuitry and interconnect |
| R57 | 49R9 | 2 | Supporting circuitry and interconnect |
| R58 | 49R9 | 2 | Supporting circuitry and interconnect |
| C49 | 10n | 2 | Supporting circuitry and interconnect |
| C62 | 18n | 2 | Supporting circuitry and interconnect |
| C61 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| R79 | 5K1 | 2 | Supporting circuitry and interconnect |
| D11 | Green | 2 | Controller and host |
| R61 | 5K1 | 2 | Supporting circuitry and interconnect |
| R60 | 5K1 | 2 | Supporting circuitry and interconnect |
| R59 | 5K1 | 2 | Supporting circuitry and interconnect |
| FB1 | FB 380mR | 2 | Supporting circuitry and interconnect |
| C67 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C68 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C64 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C65 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C66 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C69 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C70 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C71 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C72 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C55 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C73 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| !PGM | TP | 2 | Controller and host |
| !RST | TP | 2 | Controller and host |
| D10 | B5819W | 2 | Supporting circuitry and interconnect |
| DTR | TP | 2 | Serial interfaces and programming |
| RTS | TP | 2 | Serial interfaces and programming |
| J3 | TYPE C | 2 | Serial interfaces and programming |
| R71 | 5K1 | 2 | Supporting circuitry and interconnect |
| R72 | 5K1 | 2 | Supporting circuitry and interconnect |
| U8 | UMH3N | 2 | Serial interfaces and programming |
| U9 | TPD4E1U06DCKR | 2 | Serial interfaces and programming |
| U10 | CH343P | 2 | Serial interfaces and programming |
| C54 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C53 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C50 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C51 | 100n 25V | 2 | Supporting circuitry and interconnect |
| J7 | TYPE C | 2 | Controller and host |
| R81 | 5K1 | 2 | Supporting circuitry and interconnect |
| R82 | 5K1 | 2 | Supporting circuitry and interconnect |
| U12 | TPD4E1U06DCKR | 2 | Serial interfaces and programming |
| D13 | B5819W | 2 | Supporting circuitry and interconnect |
| U13 | CS48520D | 2 | Serial interfaces and programming |
| R86 | 5K1 | 2 | Supporting circuitry and interconnect |
| R88 | 5K1 | 2 | Supporting circuitry and interconnect |
| R84 | 5K1 | 2 | Controller and host |
| R85 | 120R | 2 | Serial interfaces and programming |
| R83 | 5K1 | 2 | Serial interfaces and programming |
| R87 | 5K1 | 2 | Serial interfaces and programming |
| D15 | SM712 | 2 | Serial interfaces and programming |
| JP26 | 2P | 2 | Serial interfaces and programming |
| JP25 | PINHD-1X4R | 2 | I²C devices |
| C63 | 100n 25V | 2 | Supporting circuitry and interconnect |
| J6 | PAD-SJ2W-CLOSED | 2 | Supporting circuitry and interconnect |
| J5 | PAD-SJ2W-CLOSED | 2 | Supporting circuitry and interconnect |
| U6 | AP63203WU-7 | 1 | Supply and power distribution |
| L1 | 4u7 | 1 | Supporting circuitry and interconnect |
| D8 | B5819W | 1 | Supporting circuitry and interconnect |
| C42 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C46 | 100n 25V | 1 | Supporting circuitry and interconnect |
| F1 | 0.5/1A | 1 | Supporting circuitry and interconnect |
| C38 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C39 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C37 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C36 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C35 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| RS485_EN | TP | 2 | Controller and host |
| D17 | Red | 2 | Controller and host |
| D14 | Red | 2 | Supporting circuitry and interconnect |
| R80 | 12K4 | 2 | Supporting circuitry and interconnect |
| U5 | LM2775DSGR | 1 | Supply and power distribution |
| D9 | WS2812B | 1 | GPIO, analogue, and local control |
| C47 | 4u7 6V3 | 1 | Supporting circuitry and interconnect |
| C40 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C41 | 4u7 6V3 | 1 | Supporting circuitry and interconnect |
| D16 | Yellow | 2 | Controller and host |
| R48 | 100K | 1 | Controller and host |
| R49 | 1K0 | 1 | Controller and host |
| LED | TP | 2 | Controller and host |
| !INT_ETH | TP | 2 | Controller and host |
| DCV | TP | 2 | Controller and host |
| C76 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C43 | 100n 25V | 1 | Supporting circuitry and interconnect |
| C77 | 10n | 2 | Supporting circuitry and interconnect |
| C78 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C79 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C80 | 100n 25V | 2 | Supporting circuitry and interconnect |
| C81 | 4u7 6V3 | 1 | Supporting circuitry and interconnect |
| +5V_ISO | TP | 2 | Supporting circuitry and interconnect |
| +3V3A | TP | 2 | Supporting circuitry and interconnect |
| R89 | 5K1 | 1 | Controller and host |
| IO8 | TP | 2 | Controller and host |
| R73 | 5K1 | 1 | Controller and host |
| J8 | KF350-2 | 1 | Supporting circuitry and interconnect |
| J9 | KF350-2 | 1 | Supporting circuitry and interconnect |
| J10 | KF350-2 | 2 | Serial interfaces and programming |
| C44 | 22U 25V | 1 | Supporting circuitry and interconnect |
| C84 | 22U 25V | 1 | Supporting circuitry and interconnect |
| C85 | 22U 25V | 1 | Supporting circuitry and interconnect |
| C86 | 22U 25V | 1 | Supporting circuitry and interconnect |
| C45 | 22U 25V | 1 | Supporting circuitry and interconnect |
| JP27 | DNP | 1 | Supporting circuitry and interconnect |
| Q1 | BSS138 | 1 | GPIO, analogue, and local control |
| D12 | Red | 2 | Supporting circuitry and interconnect |
| R76 | 5K1 | 2 | Controller and host |
| ALM | TP | 2 | I²C devices |
| J11 | KF350-2 | 1 | Supporting circuitry and interconnect |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Schematic-Diagrams)
- [GPIO Matrix](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/GPIO-Matrix)
