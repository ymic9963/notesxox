# AVR
Notes on AVR microcontrollers. Used on Arduino boards.

To find the compiled binaries go to `Tools > Preferences > Show verbose output during` and ensure on compile is selected.

When using GPIOs the pin number is an integer except if it's an analogue pin when e.g. `A1` can be used. Usually a pin labelled `D7` is pin 7 and `IO13` is pin 13.

A board reference file can be created when making a custom board.

[(PDF) AVR Microcontroller Hardware Design Considerations](assets/AN2519-AVR-Microcontroller-Hardware-Design-Considerations-00002519B.pdf)

## Burning the bootloader
This term is mentioned a lot when using AVR microncontrollers. It essentially means to burn/write a bootloader onto the chip. This is usually done when using bare metal AVRs that won't have a bootloader on them. Through the Arduino IDE you would have a programmer board with a programmer sketch which you will then used to burn the bootloader. Tutorial for this linked [here](https://www.instructables.com/Burning-Bootloaders-Into-AVRs-Using-Arduino/).

## Programming
Some models can be programmed with using In-Circuit Serial Programming (ICSP) using a programmer like [USBasp](https://www.fischl.de/usbasp/). Other models don't have to be programmed in this way and can just use a USB connection for example.

[avrdude docs](https://avrdudes.github.io/avrdude/8.1/avrdude.html#Top)

**NOTE**: When using ICSP the bootloader also gets removed!

### ATmega32U4
Does not need a ICSP method for programming. The model might come with the required bootloader for programming through USB, and also with the appropriate fuses for an external 8-16 MHz crystal oscillator.

### ATmega328P
Programmed with using In-Circuit Serial Programming (ICSP) using a programmer like [USBasp](https://www.fischl.de/usbasp/) via a 10-pin or 6-pin header, which just removes the GND/NC connections in the 10-pin. For any driver issues, install `zadig` and install the `libusb-win32` drivers. It is recommended to use `AVRDUDESS` (which is the GUI version of `avrdude`) to program with `USBasp`. If you need the bootloader, it should be located in `C:\Users\USER\AppData\Local\Arduino18\packages\arduino\hardware\avr\1.8.6\bootloaders\atmega` and in the case of CANBOB you should choose the bootloader for the `ATmega328P`, which is the file named `ATmegaBOOT_168_atmega328_pro_8MHz.hex`.

1) Connect programmer.
2) Open `AVRDUDESS` and select `USBasp ISP and TPI programmer` under the `Programmer` dropdown list.
3) For the rest of the settings: select `usb` under the port list, set the value under `Baud rate` to be 115200, set the `Bit clock` to `32 kHz` from the dropdown list.
4) Now press `Detect` at the top right of the window. The chip model should now be outputted in the black terminal window at the bottom. If not then your connections and that your chip is functional.
5) Next is to set the fuse settings. An example for a fuse setting is the external oscillator.
6) After you set the fuses, the `Bit clock` can now be set to the default `376 kHz`.
7) Under the `Flash` section, click on the three dots on the side and select the provided (or compiled) `.hex` file.
8) Press `Program!` and it should be successful.

[Old Arduino IDE Docs](https://docs.arduino.cc/software/ide-v1/tutorials/Environment/)

