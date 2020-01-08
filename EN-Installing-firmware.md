Language: [DE](Firmware-einspielen)

|Previous page|Next page|
|---|---|
|[Components supply](EN-Components-supply)|[Assembly of components](EN-Assembly-of-components-(circuit))|

# Installing USB2Serial driver
The operating system of the computer which will upload the sensor software or "firmware" to the NodeMCU - also called _to flash_ - will need a driver to communicate with it. The computer will interact with the USB2Serial chip on the NodeMCU. This will also depend on the version of the NodeMCU. Linux natively provides drivers already. 

# Identify NodeMCU version
If the version of the NodeMCU is unknown, a description of either `CP2102` or `CH340G` can be found on the back. Alternatively one of the chips are marked,in which case you will most likely need a magnifying glass. 

## CP2102 (NodeMCU v2)
CP210x USB TO UART Bridge Drivers

* [Mac/Win drivers](https://www.silabs.com/products/mcu/Pages/USBtoUARTBridgeVCPDrivers.aspx)

## CH340G (NodeMCU v3)
CH340G Bridge Drivers

* [Driver page of manufacturer (Chinese)](http://www.wch.cn/download/CH341SER_ZIP.html)
* [Mac drivers](http://www.wch.cn/download/CH341SER_MAC_ZIP.html), or for Sierrra see [these successfully tested instructions](https://github.com/adrianmihalko/ch340g-ch34g-ch34x-mac-os-x-driver)
* [Windows drivers](http://www.arduined.eu/files/CH341SER.zip)
* [Raspberry Pi drivers](https://github.com/aperepel/raspberrypi-ch340-driver)

Restart the computer after installing the drivers. _Comment MacOS >10.9_: Unsigned drivers have to be explicitly allowed. A good description can be found [here](https://tzapu.com/making-ch340-ch341-serial-adapters-work-under-el-capitan-os-x/). 

# Install firmware
  
**Caution:** Do not use USB cables longer then 1m for uploading the firmware to NodeMCU. 

We will be describing _two_ variants of installing the sensor software. _VARIANT 1_ includes compilation of the source code, whereas with _VARIANT 2_ you use the esptool of the Arduino IDE to upload binaries. [VARIANT 2](#variant-2-command-line) is recommended as fast path or for beginners. For both variants you'll need the follow these instructions: 

1. Download and install [Arduino IDE](https://www.arduino.cc/en/Main/Software).
2. Install platform packages for ESP8266 with Boards Manager [following these instructions](https://github.com/esp8266/Arduino#installing-with-boards-manager).
3. Close Arduino IDE.

## Identifying the USB port
In order to upload the firmware you will need to supply information of the USB port the operating system is supposed to use. You can do this by connecting the NodeMCU to the port you want use later on and then start the Arduino IDE. At <kbd>Tools</kbd> → <kbd>Port</kbd> the available ports will be listed and the NodeMCU should be easy to find. To confirm this is actually the right port: Select the port and select <kbd>Tools</kbd> → <kbd>Get Board Info</kbd>. In the status bar, under `VID` and `PID` you should now see codes. Close the IDE now to free up the ports. 

* MAC: `CP2102` on `/dev/cu.SLAB_USBTOUART` and `CH340G` on `/dev/cu.wchusbserialXXXXXXXX`.
* Windows: `COM3`. If its not that port, just try the next ones in the list of available ports.
* Linux: `/dev/ttyUSB0` or similar

## VARIANT 1 Arduino IDE
Here we show how to compile the firmware yourself and upload it to the NodeMCU. 

4. Start Arduino IDE (after previously installing platform packages and closing it). 
5. Install the following libraries. Compare [Readme.md](https://github.com/opendata-stuttgart/sensors-software/blob/master/airrohr-firmware/Readme.md#ben%C3%B6tigte-software-in-klammern-getestete-version-und-die-art-der-lizenz) and note license: 
* [ArduinoJson](https://github.com/bblanchon/ArduinoJson) (5.13.1) (MIT)
* [Adafruit Unified Sensor](https://github.com/adafruit/Adafruit_Sensor) (1.0.2) (Apache)
* [Adafruit BMP085 library](https://github.com/adafruit/Adafruit-BMP085-Library) (1.0.0) (BSD)
* [Adafruit BMP280 library](https://github.com/adafruit/Adafruit_BMP280_Library) (1.0.2) (BSD)
* [Adafruit BME280 library](https://github.com/adafruit/Adafruit_BME280_Library) (1.0.7) (BSD)
* [DallasTemperature](https://github.com/milesburton/Arduino-Temperature-Control-Library) (3.8.0)
* [DHT sensor library](https://github.com/adafruit/DHT-sensor-library) (1.1.1) (MIT)
* [ESP8266 and ESP32 Oled driver for SSD1306 display](https://github.com/squix78/esp8266-oled-ssd1306) (4.0.0) (MIT)
* [OneWire](www.pjrc.com/teensy/td_libs_OneWire.html) (2.3.4)
* [LiquidCrystal I2C](https://github.com/marcoschwartz/LiquidCrystal_I2C) (1.1.2)
* [Adafruit HTU21DF Library](https://github.com/adafruit/Adafruit_HTU21DF_Library) (1.0.1)
* [SoftwareSerial](https://github.com/plerup/espsoftwareserial) (1.0.0) (GNU Lesser Public License >=2.1)
6. In the IDE at <kbd>Tools</kbd> → <kbd>Board</kbd> select
    - <kbd>NodeMCU 0.9 (ESP-12 Module)</kbd> for NodeMCU v1
    - <kbd>NodeMCU 1.0 (ESP-12E Module)</kbd> for NodeMCU v2 und v3
7. Now connect NodeMCU via USB and select the port at <kbd>Tools</kbd> → <kbd>Port</kbd>.
8. Copy the [source code][] to your computer. Best and most convenient method is to clone the [repository][] or download the [repository as archive][] and unpack it. Alternatively all files from the [source code][] directory can be manually copied as well. If you _do_ choose the latter, the <kbd>RAW</kbd> button might help. 
9. Open the sketch (`INO`) file in Arduino IDE. 
10. Change the `ext_def.h` to meet your requirements (WLAN configuration, sensors, ...)  
11. Now flash the NodeMCU with <kbd>Sketch</kbd> → <kbd>Upload</kbd> or the upload button (right arrow). <p align="center"><img src="https://github.com/opendata-stuttgart/sensors-software/raw/deployed-version-11-2015/BeginnersGuide/img/Uberspielen.jpg" alt="Bildschirmaufnahme der Arduino-IDE beim Flashen der Firmware" width=500 /></p>

[source code]: https://github.com/opendata-stuttgart/sensors-software/tree/master/airrohr-firmware
[repository]: https://github.com/opendata-stuttgart/sensors-software/
[repository as archive]: https://github.com/opendata-stuttgart/sensors-software/archive/master.zip

## VARIANT 2 Command line
In this variant we will use the command line tool _esptool_, which came with the Arduino IDE installation. 

4. Download the [compiled firmware](https://firmware.sensor.community/airrohr/update/latest_en.bin) in English or [another language](https://firmware.sensor.community/airrohr/update/)
5. Open a command prompt or terminal in your operating system.
6. Paths below may differ due a different version number - also the location of the esptool might have changed with your installation:
    * Windows: `"%USERPROFILE%\AppData\Local\Arduino15\packages\esp8266\tools\esptool\0.4.13\esptool.exe" -vv -cd nodemcu -cb 57600 -ca 0x00000 -cp COM11 -cf "_PATH-TO-DOWNLOADED-FIRMWARE-FILE_"` 
      * Change the port after`-cp` to yours 
      * Use quotation marks as documented
    * Linux/MacOS: `$PATH-TO-ESPTOOL -vv -cd nodemcu -cb 57600 -ca 0x00000 -cp $USBPORT -cf $BINARY` 
      * `$PATH-TO-ESPTOOL` mit look something like `~/Library/Arduino15/packages/esp8266/tools/esptool/0.4.13/esptool` or `~/.arduino15/packages/esp8266/tools/esptool/0.4.13/esptool` 
      * `$USBPORT` might look like something like this `/dev/cu.wchusbserial1410` or `/dev/ttyUSB0` 
      * `$BINARY` is the path to the binary, eg. `latest_en.bin` or `sensors-software/airrohr-firmware/airrohr-firmware.ino.nodemcu.bin`  
  
Description of parameters:
```
-vv           show additional information while flashing (useful for troubleshooting)  
-cd nodemcu   which reset method should be used
-cb 57600     baud rate for flashing
-ca 0x00000   start address in flash memory
-cp <pfad>    path to the port the NodeMCU is connected to
-cf <pfad>    path to downloaded firmware file
```

# Deleting the configuration

## First way: using ESP8266fs Plugin
You can delete the config with Arduino IDE and the [ESP8266fs Plugin](https://github.com/esp8266/arduino-esp8266fs-plugin). 
- First you need to install the plugin. Follow the instruction on the [plugin page](https://github.com/esp8266/arduino-esp8266fs-plugin#installation).
- Once the installation done, re-open Arduino IDE and be sure to have an empty sketch. Click on _Tools>ESP8266 Sketch Data Upload_. You'll have to confirm that you want to upload an _empty_ SPIFFS image. The upload process (3 MB) might take a while. You are done when the output displays "Hard resetting via RTS pin...".
  
## Second way: via esptool 
- Download [this image file](https://github.com/opendata-stuttgart/sensors-software/raw/master/airrohr-firmware/ppd42ns-wificonfig-ppd-sds-dht.spiffs.bin) 
- Download [ESP8266 Download Tool](https://espressif.com/en/support/download/other-tools)
- Unzip the ESP8266 Download Tool and click on flash_download_tools_vX.X.X.exe
- Select ESP8266 DownloadTool
- Choose the path to the bin, add `0x100000` after @, set the right COM and click start 
![image](https://user-images.githubusercontent.com/15843700/71990364-812aad00-3233-11ea-9321-5f0ba66dfd93.png)

## For Linux
For Linux, yet untested with MacOs, there's a script to delete the config [here](https://github.com/opendata-stuttgart/sensors-software/tree/master/utils/flash).

# Testing sensor activity
In Arduino IDE activate <kbd>Tools</kbd> → <kbd>Serial Monitor</kbd> to review debug information via USB. The output can be read at a baud rate of 9600. Errors such as WLAN login failures or unsuccessful upload of data can be monitored here. 