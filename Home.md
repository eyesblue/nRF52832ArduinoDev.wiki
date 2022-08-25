The repository shows you how to develop the nRF52832(RAW chip or integrate SMD) with Arduino IDE, we affectation our develop board as the [Bluefruit nRF52](https://learn.adafruit.com/bluefruit-nrf52-feather-learning-guide/introduction), it means you must install the support package as descript in the [Adafruit nRF52 repository](https://github.com/adafruit/Adafruit_nRF52_Arduino) to your Arduino IDE.

The guide also works on raw nRF52832 MCU soc, You may need an FTDI, wire the FTDI circuit like the picture below:
![nRF52832_FTDI](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/nRF52832_FTDI.png?raw=true)

I buy an E73-TBB development tool from https://www.ebyte.com/, there is mainly an E73-2G4M04S1BX module on the board, the board just implements the base circuit on the board, the schematic of E73-2G4M04S1BX as the picture below.

![sch_E73-2G4M04S1BX](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/sch_E73-2G4M04S1BX.png?raw=true)


and the schematic of E73-TBB as below, if you need to put a ch340 in your own circuit, you can reference the circuit which at the corner bottom left.

![sch_E73-TBB](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/sch_E73-TBB.png?raw=true)

As you can see, the E73-TBB is really simple, there are not too many elements on the board, mainly the ch340 USB to UART circuit and 5V to 3.3v LDO there, a such tool which may reduce work for us.

First of all, you must success flash the Arduino bootloader on the board, there are many guides for such a procedure, and it may be the most difficult part of the project, you can use J-Link, ST-Link, or many other tools for that, I can't give you any support here, the story starts after you success burn the bootloader on your development board or raw nRF52832 chip.

For me, I buy a J-Link clone from China, I'm lucky, the seller teaches me how to get it to work step by step over 2 days, you should connect the Vref, SWDIO, SWDCLK, and GND between J-Link and your board, and the configuration of Arduino IDE for burning the bootloader is as below.

![BurnBootloaderPic](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/BurnBootLoader.png?raw=true)

Board: Adafruit feather nRF52832
SoftDevice: S132 6.1.1
Debug: level 0
Debug output: Serial
Port: Com 10(The J-Link COM port shown in the device manager)
Programmer: J-Link for Bluefruit nRF52

the configuration is for the J-Link debugger, it may differ if you use other SWD tools. if you luck, it may show you like that:


`Parsing hex file.
Erasing user available code and UICR flash areas.
Applying system reset.
Checking that the area to write is not protected.
Programing device.
Applying system reset.
Run.`