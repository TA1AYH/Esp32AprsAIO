# ESP32 APRS All in One 

Firmware v1.2 (on the kitchen)
Additions to v1.1
- Buzzer function will be active 
- You can select a friend to activate buzzer with he/she's APRS beacon
- Smart menu will be available on the screen
- up-down-ok buttons will control the smart menu

## PCB hardware v1.2

The [APRS AIO v1.2 KiCad source archive](Kicad_APRS_AIO_v1.2.zip) and [Gerber manufacturing archive](GERBER_APRS_AIO_v1.2.zip) are available for board review and fabrication.

See [APRS AIO v1.2 PCB release notes](docs/APRS_AIO_v1.2_PCB.md) for the supplied board updates and render views.

Firmware v1.1
- Fixed compile and runtime problems.
- Improved buffer and configuration safety.
- Added bounds checks for APRS packets and TX queue entries.
- Corrected Wi-Fi connection status reporting.
- Corrected WireGuard and APRS debug handling.
- Verified with a successful PlatformIO firmware build.

Firmware v1.0 (available)
Below functions are optional to use
- APRS Tracker with Radio TX (with GPS Module)
- APRS Tracker direct to APRS-IS with WiFi (NO Radio TX), (with GPS Module)
- APRS iGate (with Wifi connection, no need GPS module)
- APRS Digipeater ( Manually ON-OFF and if you choose it on it works Automatically if there is no internet)
- While on APRS tracker mode also you can use the module as iGate to help other stations to reach the APRS-IS server (with WiFi and GPS module)

External GPS TX & RX pins to GPS RX & TX pins of APRS AIO v1.1

Kicad design builded by TA1AYH & TA2PLT

73's

![1](https://github.com/TA1AYH/Esp32AprsAIO/blob/main/images/3D_Back.png)
![2](https://github.com/TA1AYH/Esp32AprsAIO/blob/main/images/3D_Front.png)
![3](https://github.com/TA1AYH/Esp32AprsAIO/blob/main/images/3D_Parts.png)
![4](https://github.com/TA1AYH/Esp32AprsAIO/blob/main/images/3D_draw.png)
![5](https://user-images.githubusercontent.com/5972349/231215672-749dba7e-3bdb-455b-af4c-08ce5925c0d0.jpg)
