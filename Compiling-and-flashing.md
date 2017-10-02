# Pre-requisites
* Arduino 1.6.9 IDE or newer
* Updated bootloader required if you have "Mad led" issue after watchdog timer triggering (Use Tools/burn bootloader menu in Arduino IDE)
* Libraries, installed to IDE

# First launch
* Connect Ethernet Board (5100) with router LAN connection (DHCP should be enabled), LightHub shield (optionally) and connect Arduino Mega to PC with USB cable
* Configure terminal on 115200 Baud and use Command Line interface to invoke command `set 12:34:56:78:90:EE` (with unique MAC)
