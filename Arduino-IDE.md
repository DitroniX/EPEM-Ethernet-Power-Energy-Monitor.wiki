Configuration and setup of the **EPEM** to **Arduino IDE** is straight forward.

### Configuration

The Arduino IDE does not auto detect the connected board but easily allows you to manually set the board.


### COM Serial Port Monitor

_NB. A super Windows utility can be found [here](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/COM-Serial-Port-Monitor), which will automatically monitor the com serial port(s) and display any changes._

### Connect the Board

The **EPEM** board can be powered from either USB, so simply connect your board.  Select the COM Serial port and then Search the ESP32-C6 device.

Use the right hand Type C USB.  This is connected to the on-board UART.  The port will provide both a COM port and allow you to display the serial print output with Arduino IDE.

### Select the Board

Set the BOARD to any **ESP32-C6**.  Example board options include:
	 
 1. Adafruit Feather ESP32-C6
 2. DFRobot Beetle ESP32-C6


### Good to start coding

You are now ready to start flashing existing code examples, or developing your own.

