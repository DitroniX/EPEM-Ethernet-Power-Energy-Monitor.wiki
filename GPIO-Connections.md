The **EPEM** uses both SPI and I2C for communications.

# SPI
* MOSI 18
* MISO 20
* SCLK 19

**Devices**

**ATM90E36** Energy Monitor
* CS 21
* WO 1

**W5500** Ethernet
* CS 14

# I2C
 * SDA 6
 * SCL 7

**Devices**
 * **TMP102** - Temperature Sensor (0x) 
 * **EEPROM** - Storage (0x50) 
 * **DS3231SN** RTC (0x68)
	 * INT 0 

# Other
**RS485**
* TXD 5
* RXD 4
* EN 23

**RED LED**
* LED 22

**WS2812B RGB LED**
* RGB 8

**Tactile Button** - User Programmable Button / PGM
* PGM 9

**Analogue In - DCV**
* ADC 3
* 
**Spare**
* GP 2
* GP 15

# GPIO Matrix

![GPIO Matrix](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/EPEM%20Pin%20Matrix.png)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
