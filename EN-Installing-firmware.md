Language: [DE](Firmware-einspielen)

|Previous page|Next page|
|---|---|
|[Components supply](EN-Components-supply)|[Assembly of components](EN-Assembly-of-components-(circuit))|

## Installing USB2Serial driver
The operating system of the computer which will upload the sensor software or "firmware" to the NodeMCU - also called _to flash_ - will need a driver to communicate with the it. The computer will interact with the USB2Serial chip on the NodeMCU. This will also depend on the version of the NodeMCU. Linux natively provides a driver already. 

## Identify NodeMCU version
If the version of the NodeMCU is unknown, a description of either `CP2102` or `CH340G`. Alternatively one of the chips is marked, in which case you will most likely need a magnifying glass. 

### CP2102 (NodeMCU v2)
CP210x USB TO UART Bridge Drivers

* [Mac/Win drivers](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx)

### CH340G (NodeMCU v3)
CH340G Bridge Drivers

* [Driver page of manufacturer (Chinese)](http://www.wch.cn/download/CH341SER_ZIP.html)
* [Mac drivers](http://www.wch.cn/download/CH341SER_MAC_ZIP.html), or for Sierrra see [these successfully tested instructions](https://github.com/adrianmihalko/ch340g-ch34g-ch34x-mac-os-x-driver)
* [Windows drivers](http://www.arduined.eu/files/CH341SER.zip)
* [Raspberry Pi drivers](https://github.com/aperepel/raspberrypi-ch340-driver)

Restart the computer after installing the drivers. _Comment MacOS >10.9_: Unsigned drivers have to be explicitly allowed. A good description can be found [here](https://tzapu.com/making-ch340-ch341-serial-adapters-work-under-el-capitan-os-x/). 

## Install firmware
  
**Caution:** Do not use USB cables longer then 1m for uploading the firmware to NodeMCU. 

We will be describing _two_ variants of installing the sensor software. For both you'll need the follow these instructions: 

1. Download and install [Arduino IDE](https://www.arduino.cc/en/Main/Software).
2. Install platform packages for ESP8266 with Boards Manager [following these instructions](https://github.com/esp8266/Arduino#installing-with-boards-manager).
3. Close Arduino IDE.