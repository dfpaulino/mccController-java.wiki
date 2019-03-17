# Intro
the protocol used is based on serialization/deserialization of bytes.
there is a protocol header composed by :
* Protocol Init
* Length of the Frame - this is max 256 bytes. In IoT world deviced should keep the messages as small as possible
* Operation (updateReport/WriteRequest)
* Src Address - 8bits address gives us 258 possible combinations, which for a closed environment is enough

Following the Header is of cource the juice... the value of the MCC modules (Port's, ADC's,Timers).
the values of each element/module is prefixed with a Tag that represent the module/element.

Basically this Protocol is a Atribute/value pair based, there each attribute/value is 1Byte

# Tags
 * Packet :
 * 0x01 -> init of protocol
 * 0x80  -> length tag  (1 Byte))
 * 0x81  -> Operation (updateReport|Write Request)
 * 0x82  -> MCC Address (1 bytes)
 * 0x83  -> timer0 value (R/W) (1 byte) (R/W)
 * 0x84  -> timer1 value (R/W) (1 byte)
 * 0x85  -> timer2 value (R/W) (1 byte)
 * 0x86  -> PORTA (R/W) (1 byte)
 * 0x87  -> PORTB (R/W) (1 byte)
 * 0x88  -> PORTC (R/W) (1 byte)
 * 0x89  -> PORTD (R/W) (1 byte)
 * 0x8a  -> ADC0  (read only) (1 byte)
 * 0x8b  -> ADC1  (read only) (1 byte)
 * 0x8c  -> ADC2  (read only) (1 byte)
 * 0x8d  -> ADC3  (read only) (1 byte)
 * 0x8e  -> ADC4  (read only) (1 byte)
 * 0x8f  -> ADC5  (read only) (1 byte)
 * 0x90  -> ADC6  (read only) (1 byte)
 * 0x91  -> ADC7  (read only) (1 byte)
 * 0x00  -> END of Packet