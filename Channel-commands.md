The controller supports the followed set of commands

Normal Openhab commands:
* ON - Turn channel ON. If some previous channel state is stored - it will be applied. Else channel will be turned on with default values (White colour/100% volume in most cases)

* OFF - just turn channel off
* <Numeric value 0..100> - Volume for Dimmer/PWM channels
* <Numeric 0..365>,<Numeric 0..100>,<Numeric 0..100> - Color notation in Hue,Saturation,Volume

Extended set of commands:
* HALT - turn channel off
* REST - turn channel ON only if it was turned off by HALT command before
* TOGGLE: Toggle ON and OFF state. Ignored if RGB channel with zero volume. 
* #AABBCC: Color noration in RGB - Home Remote color picker compatible

LightHub is accepting both, basic and extended commands set in input /myhome/in MQTT topic, but Status publishing in output topic /myhome/s_out using only basic Openhab command set in order to compatibility

LightHub performing translation of commands to Volume and Color values before publishing it in Status topic

