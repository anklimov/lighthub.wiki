The controller supports the followed set of commands

Normal Openhab commands:
ON - Turn channel ON. If some previous channel state is stored - it will be applied. Else channel will be turned on with default values (White colour/100% volume in most cases)

OFF - just turn channel off

Extended set of commands:
HALT - turn channel off
REST - turn channel ON only if it was turned off by HALT command before

TOGGLE: Toggle ON and OFF state. Ignored if RGB channel with zero volume. 