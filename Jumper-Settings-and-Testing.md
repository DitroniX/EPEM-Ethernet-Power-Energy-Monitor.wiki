## **Jumpers Defaults**

It is important to ensure the 2mm jumpers are inserted as shown below.  The E32 and E36 variants defaults, are shown below.

These settings are for:

* CT Clamps
* Single Phase
* RS485 Termination Load Resistor Enabled
* Power Mode Normal

The default jumper settings are also highlighted on the board bottom, with a bar/line in the jumper locations.

**Note**: The OLED/I2C Interface power connections use a PCB solder jumper as shown.  If you wish to change the default (1)GND/(2)3V3/SCL/SDA order, to (1)3V3/(2)GND/SCL/SDA, then cut the tracks and solder the required pads.

## EPEM E36

![EPEM E36 Jumpers](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/EPEM%20E36%20Jumpers.jpg)

![EPEM Board Bottom](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/EPEM%20E36%20Bottom.jpg)

**SPLIT Phase**
![EPEM E36 SPLIT Phase Jumpers](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/EPEM%20E36%20Split%20Phase%20Jumpers.png)

## EPEM E32

![EPEM E32 SPLIT Phase Jumpers](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/EPEM%20E32%20Jumpers.jpg)

**SPLIT Phase**
![EPEM E32 Jumpers](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/EPEM%20E32%20Split%20Phase%20Jumpers.png)

## **Testing**

The test setup is an EPEM board, either with, or without an OLED display plugged in.

Connect three CT Clamps, Input 1-3.  Placed on a single phase. known resistive load live connection.  The test baseline is using the YHDC SCT013000 100A / 50mA

My test lab setup uses 300W Resistive loads and an DAT01 Mains transformer, using the 12V AC output.

The Single Phase jumpers are inserted, so the 12V AC voltage on input one, is also connected to input 2 and 3.

![EPEM Board Testing](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/EPEM%20Testing.jpg)
