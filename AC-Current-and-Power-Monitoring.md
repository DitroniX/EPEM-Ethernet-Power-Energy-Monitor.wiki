EPEM E36 and E32 monitors AC current on supported channels using an external sensor. Use the sensor and current-input settings for your board revision.

![EPEM - Current Monitoring](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/EPEM%20-%20Current%20Monitoring.png)

## Current Measurement and Cables

EPEM E36 uses the ATM90E36A. EPEM E32 uses the ATM90E32A family (ATM90E32AS on the reviewed schematic).

- [CT Clamps](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) starts with the standard 100 A / 50 mA clamp and covers the board’s input settings, clamp selection, low- and high-current examples, and clipping checks.
- [Rogowski Coils](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) covers raw and integrated coils, input selection, calibration and bench checks.
- [ATM90E36A firmware example values](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values) lists the FliX or FLEX reference settings, register limits, and 100 A, 50 A and 20 A examples.
- [ATM90E32AS firmware example values](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values) covers the EPEM E32 settings and calibration.

## Deriving power

Pair each current channel with the measured voltage on the same phase. The metering IC samples both waveforms and calculates active and apparent power. Apparent power is RMS voltage × RMS current. For example, 240 V × 0.5 A gives 120 VA, or 120 W at unity power factor. [AC mains voltage sense input](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/AC-Mains-Voltage-Sense-Input)

## Phasing

Follow the sensor’s polarity marking and check import/export direction with a known load. For split- or three-phase supplies, use the board’s documented phase configuration and check each current channel against its corresponding voltage input.
