# ZEVA-BMS-code

Programming files for ZEVA BMS devices
For this i use just a simple AVR USBasp programmer with custom built cable.
[https://hobbycomponents.com/usb-interfa ... er-adaptor](https://hobbycomponents.com/usb-interface/841-usbasp-avr-programmer-adaptor)

Program of choice is avrdude
[https://github.com/mariusgreuel/avrdude ... me-ov-file](https://github.com/mariusgreuel/avrdude?tab=readme-ov-file)

Because i struggle with using command line i found this GUI interface AVRdudess, it makes my life so much easier
[https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/](https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/)

Boards must be connected to 12V supply, just because wiring is done that way. If not programmer will not detect the chip. 

All compiled hex files are set to 250kbps CAN speed. 
I connected the board by hand and kept pins pressed together. Then i set the speed of communication to 8bit and tried to autodetect the chip.
I selected my hex file and set the fuses for programming.

Fuses that need to be selected...

LOW HIGH EXTENDED FUSES: 
BMS24 ff df fa ff
CAN Shunt Interface ff df fa ff
EVMS monitor: ce d9 ff ff
EVMS3: df df fa ff

ATMega16M1 Original OEM fuses
LFUSE: 0x62
HFUSE: 0xD9
EFUSE: 0xF4
LB is 0xFF so its open
