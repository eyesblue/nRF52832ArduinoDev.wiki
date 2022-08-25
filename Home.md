The repository shows you how to develop the nRF52832(RAW chip or integrate SMD) with Arduino IDE, we affectation our develop board as the [Bluefruit nRF52](https://learn.adafruit.com/bluefruit-nrf52-feather-learning-guide/introduction), it means you must install the support package as descript in the [Adafruit nRF52 repository](https://github.com/adafruit/Adafruit_nRF52_Arduino) to your Arduino IDE.

I buy an E73-TBB development tool from https://www.ebyte.com/, there is mainly an E73-2G4M04S1BX module on the board, the schematic of E73-2G4M04S1BX as the picture below.

![sch_E73-2G4M04S1BX](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/sch_E73-2G4M04S1BX.png?raw=true)


and the schematic of E73-TBB:

![sch_E73-TBB](https://github.com/eyesblue/nRF52832ArduinoDev/blob/main/img/sch_E73-TBB.png?raw=true)

As you can see, the E73-TBB is really simple, there are not too many elements on the board, the guide also works on raw MCU soc, but first, you must success flash the Arduino bootloader on the board, there are many guides for such procedure, and it may be the most difficult part in the project, you can use J-Link, ST-Link or many other tools for that, I can't give you any support here, the story starts after you success burn the bootloader on your development board or raw nRF52832 chip.