The **EPEM** includes a Texas Instruments TMP102.

* Digital Temperature Sensor
* Accuracy 0.5°C (–25°C to +85°C)
* Low Quiescent Current (10uA)
* Resolution 12bit
* I2C Commands
* Supported by Various Libraries

### Datasheet

[TMP102 Datasheet](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/TMP102AIDRLT%20Digital%20Temperature%20Sensor.pdf)

### I2C

Control of the TMP102 is via I2C.  The address is 0x4A.

### GPIO

The /Alert output, from the TMP102 Pin 3, is connected to a Test Point.  This is pulled HIGH by default.

This outputs primary function is an Active LOW Output upon a preset temperature Alert.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
