# Pre-requisites
* Arduino 1.6.9 IDE or newer
* Updated bootloader required if you have old Mega board and "Mad led" issue after watchdog timer triggering (Use SPI programmer and Tools/burn bootloader menu in Arduino IDE to update bootloader)
* Libraries, installed to IDE (or you can just use avrdude to flash hex file provided in compield/ folder)

# First launch
* Connect Ethernet Board (5100) with router LAN connection (DHCP should be enabled), LightHub shield (optionally) and connect Arduino Mega to PC with USB cable
* Configure terminal on 115200 Baud and use Command Line interface to invoke command `set 12:34:56:78:90:EE` (with unique MAC)
* Restart board

