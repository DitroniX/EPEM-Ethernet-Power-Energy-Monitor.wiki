# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Schematic-Diagrams) provide the component-level wiring.

## EPEM E36 — 2.2611.102

<a href="https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — EPEM E36 — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-Board-Devices-and-Interfaces-2.2611.102-r2.png" alt="EPEM E36 board devices and interfaces diagram" /></a>

**Open the image in a new tab, then click it to zoom to 100%.** The browser initially fits the image to the window. The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- ATM90E36A: three phase + neutral current.
- W5500 and metering share SPI; separate selects.
- AP63203 → 3.3 V; LM2775 → auxiliary 5 V.


## EPEM E32 — 1.2605.105

<a href="https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — EPEM E32 — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/epem-e32-Board-Devices-and-Interfaces-1.2605.105-r2.png" alt="EPEM E32 board devices and interfaces diagram" /></a>

**Open the image in a new tab, then click it to zoom to 100%.** The browser initially fits the image to the window. The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- ATM90E32AS: three phase current channels.
- W5500 and metering share SPI; separate selects.
- AP63203 → 3.3 V; LM2775 → auxiliary 5 V.


## Related references

- [Board devices and functions](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Schematic-Diagrams)
- [GPIO Matrix](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/GPIO-Matrix)
