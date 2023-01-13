3.0 On Board Computer (OBC)

The On-Board Computer (OBC) employed in CubeSat Educational Kit (Ecube) is ARM cortex Nodemcu. Its specifications are presented.
The Ecube On-Board Computer (OBC) development environment and the setting way are introduced.
The primary programming skills and way of programming thinking are presented and practiced.

![image](https://github.com/Sontam3000/Antarikchya/blob/main/photos/14.png)

***

Introducing the ESP8266 NodeMCU
The ESP8266 is a low-cost Wi-Fi chip developed by Espressif Systems.
It can be used as a standalone device, or as a UART to Wi-Fi adaptor to allow other microcontrollers to connect to a Wi-Fi network. For example, you can connect an ESP8266 to an Arduino to add Wi-Fi capabilities to your Arduino board. The most practical application is using it as a standalone device.

With the ESP8266, you can control inputs and outputs as you would do with an Arduino, but with Wi-Fi capabilities. This means you can bring your projects online, which is great for home automation and internet of things applications. Why is the ESP8266 so popular? Mainly for the following reasons:
* Low-cost: you can get ESP8266 boards starting at $3 (or less) depending on the model.
* Low-power: the ESP8266 consumes very little power when compared with other microcontrollers and can even go into deep sleep mode to consume less power;
* Wi-Fi: the ESP8266 can generate its own Wi-Fi network (access point) or connect to other Wi-Fi networks (station) to get access to the internet. This means the ESP8266 can access online services to make HTTP requests or save data to the cloud, for example. It can also act as a web server so that you can access it using a web browser and be able to control and monitor your boards remotely.
* Compatible with the Arduino “programming language”: those that are already familiar with programming the Arduino board, were happy to know that they can program the ESP8266 in the Arduino style.
* Compatible with MicroPython: you can program the ESP8266 with MicroPython firmware, which is a re-implementation of Python 3 targeted for microcontrollers and embedded systems.


***


3.0 On Board Computer (OBC)
ESP8266 Technical Data
*Processor: L106 32-bit RISC microprocessor core based on the Tensilica Diamond Standard 106Micro running at 80 or 160 MHz
* Memory:
** 32 KiB instruction RAM
** 32 KiB instruction cache RAM
** 80 KiB user-data RAM
** 16 KiB ETS system-data RAM
* External QSPI flash: up to 16 MiB is supported (512 KiB to 4 MiB typically included)
* IEEE 802.11 b/g/n Wi-Fi
* Integrated TR switch, balun, LNA, power amplifier, and matching network
* WEP or WPA/WPA2 authentication, or open networks
* 17 GPIO pins
* Serial Peripheral Interface Bus (SPI)
* I²C (software implementation)
* I²S interfaces with DMA (sharing pins with GPIO)
* UART on dedicated pins, plus a transmit-only UART can be enabled on GPIO2
* 10-bit ADC (successive approximation ADC)

![image](https://github.com/Sontam3000/Antarikchya/blob/main/photos/12.png)


***

ESP8266 Technical Data

![image](https://github.com/Sontam3000/Antarikchya/blob/main/photos/15.png)

***

3.1 System Block Diagram

![image](https://github.com/Sontam3000/Antarikchya/blob/main/photos/11.png)

***

3.2 Communication Protocol Inter-Integrated Circuit(I2C protocol)

The GY271, GY521, and BMP 180 sensors installed in Ecube are equipped with a Geomagnetic sensor, gyro sensor, acceleration, and Barometric Pressure sensor. GY521 is used to measure gyro and acceleration data. BMP180 is designed to accurately measure atmospheric pressure. Atmospheric pressure varies with both weather and altitude. Geomagnetic sensor: Sensor that measures the state of geomagnetism of each airframe axis.
Angular velocity sensor: A sensor that detects the satellite's angular velocity. it is possible to measure the angular momentum around each axis.
Acceleration sensor: Sensor that detects acceleration acting on the satellite. it is possible to measure the acceleration of each axis.

![image](https://github.com/Sontam3000/Antarikchya/blob/main/photos/11.png)

![image](https://github.com/Sontam3000/Antarikchya/blob/main/photos/17.png)


