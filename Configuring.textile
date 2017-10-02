The controller trying to load JSON config from hardcoded (sorry, to be configured) address "http://192.168.88.2/12-12-12-12-12-12.config.json", where "12-12....12" is controller's MAC address upon raising LAN connection every reboot

If succeed - it continue to running normally. If not - controller trying to load JSON config from NVRAM
There is possible to store config in NVRAM after testing using "save" cli command.

The example of config files you can find in config folder
Note: in real configs comments are not allowed
Below is brief explanation of basic configuration values:

`{`
  `"mqtt":["192.168.88.2","teplo"], //ip address and client id of mqtt broker (sorry, not used yet)`

`// 1-Wire configuration chapter. "device#":{"emit":"mqtt topic suffix to report temp. measurements", "item":"local item name to provide temperature"}`
  `"ow":{   `
       		 `"284811170400005B":{"emit":"t_entr"},  //reports temp to mqtt /myhome/s_out/t_entr`
       		 `"28FFF95533160459":{"emit":"t_bath1","item":"h_bath1"},`
	`},`


 
`// Every Lighthub's object are "item": lamp, dimmer, termostat, relay, led etc`
`// item is accessible via mqtt bus as /myhome/in/itemname `

`#define I_TYPE 0 //Type of item`
`#define I_ARG  1 //Chanel-type depended argument or array of arguments (pin, address etc) `
`#define I_VAL  2 //Latest preset (int or array of presets)`
`#define I_CMD  3 //Latest CMD received`
`#define I_EXT  4 //Chanell-depended extension - array`

`There are two mandatory elements in item's array type and address`
`// 1-st element of array is item type`

`// Item types:`
`#define CH_DIMMER 0   //DMX 1 ch  `
`#define CH_RGBW    1   //DMX 4 ch`
`#define CH_RGB     2   //DMX 3 ch`
`#define CH_PWM     3   //PWM output directly to PIN`
`#define CH_MODBUS  4   //Modbus AC Dimmer`
`#define CH_THERMO  5   //Simple ON/OFF thermostat `
`#define CH_RELAY   6   //ON_OFF relay output`
`#define CH_GROUP   7  //Group pseudochannel`
`#define CH_VCTEMP  8  //Vacom PID regulator`
`#define CH_VC      9  //Vacom modbus motor regulator `

 `Address is channel depended. Pin for relay, modbus address for modbus channel, DMX address for DMX-512 channel, array for group `


 `"items":{`
`// Example of array`
	`"all":[7,["h_entr","h_bath1","h_bath2","h_balk1","h_balk2","h_boil1","h_boil2","h_polotenc","spots_en","light_en"]],`

`// Examples of Thermostate items  [type,pin,temperatureC]`
	`"h_bath1":[5,24,33],`
        `"h_bath2":[5,34,32],`
        `"h_entr" :[5,35,32],`
        `"h_balk1":[5,25,28],`
        `"h_balk2":[5,27,28],`

`// Examples of relay items [type, pin, preset, default command] `
        `"h_boil1":[6,23],             // simple relay on pin 23`
        `"h_boil2":[6,28,1,1],         // relay, turned on by default (after reboot)`
        `"h_polotenc":[6,26,1,1],`
	`"spots_en":[6,22,1,1],`
	`"light_en":[6,29,1,1],`
	`"water":[6,36,1,1]`
         `},`

`// Inputs configuration chapter`
`//`
`// "in" syntax`
`// "pin": { "T":type, "emit":"out_emit", item:"out_item", "scmd": "ON,OFF,TOGGLE,INCREASE,DECREASE", "rcmd": "ON,OFF,TOGGLE,INCREASE,DECREASE", "rcmd":"repeat_command" }`

`// `
`//Switch/Restore all`
`//"pin": { "T":1, "emit":"/myhome/in/all", item:"local_all", "scmd": "OFF", "rcmd": "RESTORE"}`

`// `
`//Normal (not button) Switch (toggled mode)`
`//"pin": { "T":1, "emit":"/light1", item:"light1", "scmd": "TOGGLE", "rcmd": "TOGGLE"} //not deployed yet`

`//Normal (not button) Switch `
`//"pin": { "T":0, "emit":"/light1", item:"light1", "scmd": "ON", "rcmd": "OFF"}`
`// or`
`// "pin": { "T":0, "emit":"/light1", item:"light1"}`
`//or `
`// "pin": { "emit":"/light1", item:"light1"}`

`//1-Button dimmer //not deployed yet`
`//"pin": { "T":1, "emit":"/light1", item:"light1", "scmd": "ON", srcmd:"INCREASE",rrcmd:"DECREASE",  "rcmd": "OFF"}`

`//2-Buttons dimmer `
`//"pin1": { "T":0, "emit":"/light1", item:"light1", "scmd": "ON", repcmd:"INCREASE"}`
`//"pin2": { "T":0, "emit":"/light1", item:"light1", "scmd": "OFF", repcmd:"INCREASE"}`
   
`"in":{`
          `"41":{"T":0,"emit":"/myhome/in/all","scmd":"HALT","rcmd":"REST"}, //Emits HALT on close contact, REST on open`
          `"37":{"item":"spots_en","scmd":"TOGGLE","rcmd":"TOGGLE"}, //Toggle on/off local spots every changing state of switch`
	  `"38":{"emit":"/myhome/in/light","scmd":"TOGGLE","rcmd":"TOGGLE"}, //Toggle remote light on local switch`
	  `"40":{"T":1,"emit":"/myhome/out/all","scmd":"HALT","rcmd":"REST"}, ////not deployed yet`
          `"39":{"emit":"/myhome/s_out/water_leak"}`
         `}`
`}`