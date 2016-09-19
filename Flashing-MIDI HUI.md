# Flashing MIDI HUI

First you need to get an Arduino UNO or MEGA and an ISP programmer.

It unfortunately doesn't work with copies or ftdi version since we need to flash the ATMEGA 8u2 or 16u2 to make the Arduino recognized as a MIDI Device on USB. (on copy version, there is no ATM8u2 on it)

To flash your Arduino with [HIDuino](https://github.com/ddiakopoulos/hiduino), you need to plug the USB cable, then set your Arduino on DFU mode, and use _dfu-programmer_ to load the new firmware.

Once your Arduino is flashed, you won't be able to upload code to it via the Arduino USB port, you will need to do it via the ISP programmer only.



