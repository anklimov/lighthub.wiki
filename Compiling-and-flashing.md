
# Platformio
* Prefered and easiest way to compile project is using platformio toolchain, suitable for Arduino Due, Arduino Mega2560, ESP8266.
* Platformio will automatically download and install all required libraries for you.
* You need updated bootloader in Mega as well to allow watchdor working. 

# Due compilation issue "USART0_Handler redefinition"
Please, open  /variants/arduino_due_x/variant.cpp file, then edit USART0_Handler method definition like this
```
void USART0_Handler(void)  __attribute__((weak));
```

# Platformio command line build instructions
[First of all install platformio framework.]( http://docs.platformio.org/en/latest/installation.html)  [Good tutorial for fast start in RUSSIAN.](https://geektimes.ru/post/273852/)

In linux\OSX you can open terminal, navigate to your programming directory, then

```bash
 git clone https://github.com/anklimov/lighthub.git
 cd lighthub
 ```
now prepare project files for your IDE
```bash
pio init --ide [atom|clion|codeblocks|eclipse|emacs|netbeans|qtcreator|sublimetext|vim|visualstudio|vscode]
```
Set custom build flags. first make your own copy of template
```bash
cd custom-build-flags
cp build_flags_template.sh build_flags_<your_target_architecture>.sh
```
Where <your_target_architecture> is one of

* megaatmega2560
* due
* esp8266
* esp32
* megaatmega2560-5500
* due-5500
* controllino
* stm32
* esp32
* nrf52840_dk

then edit, change or comment unnecessary sections and source it
```bash
nano build_flag_<your_target_architecture>.sh
```
build and upload firmware for due|megaatmega2560|esp8266 board
```bash
pio run -e <your_target_architecture> -t upload
```
Clean pio libraries folder. Try it if you have compilation problem:
```bash
rm -Rf .piolibdeps
```
open COM-port monitor with specified baud rate
```bash
platformio device monitor -b 115200
```

# Custom build flags

* MY_CONFIG_SERVER=192.168.1.1 // address of external JSON-config http://192.168.1.1/de-ad-be-ef-fe-00.config.json
* WATCH_DOG_TICKER_DISABLE //disable wdt feature
* USE_1W_PIN=49 // use direct connection to 1W devices on 49 pin, no I2C bridge DS2482-100
* SD_CARD_INSERTED // enable sd-card support and fix lan starting
* SERIAL_BAUD=115200 // set baud rate for console on Serial0
* Wiz5500 //Use Wiznet 5500 library instead Wiznet 5100
* DISABLE_FREERAM_PRINT // disable printing free Ram in bytes
* CUSTOM_FIRMWARE_MAC=de:ad:be:ef:fe:00 //set firmware macaddress
* DMX_DISABLE //disable DMX support
* MODBUS_DISABLE // disable Modbus support
* OWIRE_DISABLE // disable OneWire support
* ARTNET_ENABLE //Enable Artnet protocol support
* AVR_DMXOUT_PIN=18 // PIN for DMX OUT (Only for AVR architecture)
* LAN_INIT_DELAY=2000
* ESP_WIFI_AP=MYAP
* ESP_WIFI_PWD=MYPWD
* WIFI_MANAGER_DISABLE
* W5500_CS_PIN=53 //Custom pin for Ethernet CS (10 on most shields)
* SYSLOG_ENABLE
* DEVICE_NAME=MYDEVICE
* DHT_DISABLE
* COUNTER_DISABLE


# Arduino IDE method (alternative)
* Arduino 1.6.9 IDE or newer required.
* Suitable for Arduino Due, Arduino Mega2560, ESP8266 but not possible to define compiller options except editing "options.h".
* Updated bootloader required if you have old Mega board and "Mad led" issue after watchdog timer triggering (Use SPI programmer and Tools/burn bootloader menu in Arduino IDE to update bootloader)
* Libraries, installed to IDE (or you can just use avrdude to flash hex file provided in compield/ folder)

# Default compilation behavior:
* Config server: lazyhome.ru
* Watchdog enabled
* 1-Wire communication with DS2482-100 I2C driver
* No SD
* Serial speed 115200
* Wiznet 5100 (for MEGA & DUE)
* Free Ram printing enabled
* de:ad:be:ef:fe:00
* DMX support enabled
* Modbus support enabled
* OneWire support enabled
* Artnet disabled
* Defailt MQTT input topic: /myhome/in
* Default MQTT topic to publish device status: /myhome/s_out
* Default Alarm output topic /alarm

# First launch
* Define MY_CONFIG_SERVER directive with any applicable http (not https) server address, available for you. If no http server you have - just install [web-server-chrome plugin](chrome://extensions/?id=ofhbbkphhbklhfoeikjpcbhemlocgigb) on your PC browser and setup your PC local IP address in MY_CONFIG_SERVER before compilation.
* Compile and flash firmware.
* Connect Ethernet Board with router LAN connection (DHCP should be enabled) and connect Arduino Mega or DUE to PC with USB cable
* Configure terminal on 115200 Baud and use Command Line interface to invoke command `mac 12:34:56:78:90:EE` (with unique MAC you want)
* Create and place JSON config in root folder of your web server with name like "12-34-56-78-90-ee.config.json" 
* Restart board
* Upon successful testing of configuration - save it NVRAM.
* Controller ready for operation.


