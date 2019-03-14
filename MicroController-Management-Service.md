# Into
In a world where demand for automatic systems is increasing, there is need to monitor and control those systems, are  microcontrollers (MCC) based.

A microcontroller is a like a Arduido (ATMEGA based...or microchip based). These elements can interact with other devices (electric, electronic or mechanic)
eg:

1. control heat (swith on/off) based on time or temperature. in this case, the MCC will need to read a voltage from the temperature sensor, and activate/deactivate the relay (via a Arlington array of transistors) 

1. Control solar panel, moving the servor motor to a position with more efficiency..this requires a PWM from the MCC and reading a voltage to check the efficiency.

For the above example...would be a great advantage if we could monitor these actions, or even have an active role, where a user would activate something via GUI.

so the idea would be that a Number of MCC's would would have a defined role, each MCC would report the current status to a backend service, where it would store the values in a DB, would interpret/convert the values into a human readable format (convert a value into a temperature...something meaningful ).
Via a Gui or REST interface a user could read the current status of a MCC, and would also be able to trigger an action.
The MCC would report the status based on a simple/small IP/TCP based frame. This frame is explained in the protocol section. The aim is to keep comm's rate as low as possible.

# MCU support
Currently we only support 8bit MCC
* ATMEGA32
* ATMEGA16

next release will suport ATMEGA8/ATINY

# REST END POINTS
[API Documentation](https://github.com/dfpaulino/mccController-java/wiki/Rest-EndPoints)
# Packet Handler
[Network Management](https://github.com/dfpaulino/mccController-java/wiki/Network-Handling)
## Socket Client Management
[Network Management](https://github.com/dfpaulino/mccController-java/wiki/Network-Handling)
## Protocol
[Protocol ](https://github.com/dfpaulino/mccController-java/wiki/Protocol)
### How the message is built
