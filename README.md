# ZEVA-BMS-code

Programming files for ZEVA BMS devices
For this i use just a simple AVR USBasp programmer with custom built cable.
[https://hobbycomponents.com/usb-interfa ... er-adaptor](https://hobbycomponents.com/usb-interface/841-usbasp-avr-programmer-adaptor)

Program of choice is avrdude
[https://github.com/mariusgreuel/avrdude ... me-ov-file](https://github.com/mariusgreuel/avrdude?tab=readme-ov-file)

Because i struggle with using command line i found this GUI interface AVRdudess, it makes my life so much easier
[https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/](https://blog.zakkemble.net/avrdudess-a-gui-for-avrdude/)

Boards must be connected to 12V supply, just because wiring is done that way. If not programmer will not detect the chip. 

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

EDIT feb2026:
I made another Hall current sensor after several months . I used AT Mega16M1 chip and i went on to programm it. I used the correct hex file from the last time. All went smooth...
I set fuses ce d9 ff ff

I then went on and test and plug the sensor in my Mazda car. Immediately i got 655A!!! When i tried to calibrate and set 0 current the thing even went to 800A.
Innitially I had no idea what went wrong. Can i somehow reset sensor to 0? When i press the button LED goes out and i see CAN traffic change, but after a second or so i get 655A back and LED is blinking.

To be more specific, i programmed the chip with GUI AVRDUDESS program. I used 

Damn! It seems like it was cold solder that geve me the chase... after several days of trouble shooting i simply resoldered all the parts and it seems like analog pins were at 0V? Go figure...
