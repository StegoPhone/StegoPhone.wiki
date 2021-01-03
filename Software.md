# [StegOS](https://github.com/StegoPhone/StegOS)
* PlatformIO - https://platformio.org/
* FreeRTOS - https://github.com/discord-intech/FreeRTOS-Teensy4

Essentially StegOS is a Teensy (600+ MHz), which adheres to and runs on the Arduino architecture. Rather than allowing the normal Arduino loop() function, we actually never leave the first setup() and initialize the FreeRTOS. We then setup all the hardware, which includes an SD card to store encryption keys, logo bitmaps, etc. Once the hardware is initialized, it is then responsible for acting on interrupts and changing state whenever a bluetooth devices connects, disconnects, a call begins, ends, and then handle all of the SDR (hopefully) to do the modem.