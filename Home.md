這裡是英文說明，中文說明在[這邊](https://github.com/eyesblue/nRF52832ArduinoDev/wiki/%E4%B8%AD%E6%96%87%E8%AA%AA%E6%98%8E)。

The repository shows you how to develop the nRF52832(RAW chip or integrate SMD) with Arduino IDE, we affectation our develop board as the [Bluefruit nRF52](https://learn.adafruit.com/bluefruit-nrf52-feather-learning-guide/introduction), it means you must install the support package as descript in the [Adafruit nRF52 repository](https://github.com/adafruit/Adafruit_nRF52_Arduino) to your Arduino IDE.

I buy an E73-TBB development tool from https://www.ebyte.com/, it is the start of suffering, there is mainly an E73-2G4M04S1BX module on the board, the board just implements the base circuit on the board, the schematic of E73-2G4M04S1BX as the picture below.

![sch_E73-2G4M04S1BX](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/sch_E73-2G4M04S1BX.png?raw=true)


The guide also works on raw nRF52832 MCU soc, You may need an FTDI, and connect the FTDI circuit like the picture below:

![nRF52832_FTDI](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/nRF52832_FTDI.png?raw=true)



and the schematic of E73-TBB as below, if you need to put a ch340 in your own circuit, you can reference the circuit at the corner bottom left.

![sch_E73-TBB](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/sch_E73-TBB.png?raw=true)

As you can see, the E73-TBB is really simple, there are not too many elements on the board, mainly the ch340 USB to UART circuit and 5V to 3.3v LDO there, a such tool which may reduce work for us.




First of all, you must success flash the Arduino bootloader on the board, there are many guides for such a procedure, and it may be the most difficult part of the project, you can use J-Link, ST-Link, or many other tools for that, I can't give you any support here, the story starts after you success burn the bootloader on your development board or raw nRF52832 chip.

For me, I buy a J-Link clone from China, I'm lucky, the seller teaches me how to get it to work step by step over 2 days, you should connect the Vref, SWDIO, SWDCLK, and GND between J-Link and your board, and the configuration of Arduino IDE for burning the bootloader is as below.

![BurnBootloaderPic](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/BurnBootLoader.png?raw=true)


if you are lucky, it may show a message like the above picture.

Ok, take off all J-Link wire from your board, we will not use it anymore, now connect the target board with a USB connector(your target board should have or you connect it with FTDI), and open the blink example:

File -> Examples -> Basics -> Blink

You should change the COM Port to your [USB to UART port] or [FTDI port], and the Programmer should change to [Bootloader DFU for Bluefruit nRF52], you should see the configuration and flash message like the picture below:

![FlashBlink](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/FlashBlink.png?raw=true)

for my E73-TBB, it can only flash my program once, then I need to burn the bootloader again then can flash my program, because my E73-TBB is not wired complete circuit for FTDI, there is a ch340 chip on the board, but it lake the DTR wire, in this case, we have 2 choices:

1. Connect the [P0.20/TRACECLK] pin to GND then reboot the target board every time when you need to flash your program, it will force the MCU to get into DFU mode, it is the bootloader feature of Bluefruit feather.
2. Wire the 10kΩ resistance and 100nF capacitance complete the FTDI circuit.


I wire the leaked components to complete the FTDI circuit, it wires 10kΩ resistance from VCC and 100nF capacitance from DTR of ch340 to RESET(P0.21).

![wireDTR](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/DFU_solution.jpg?raw=true)

At last, you should always reference the [Bluefruit nRF52 feather](https://learn.adafruit.com/bluefruit-nrf52-feather-learning-guide/introduction)      to develop your application.