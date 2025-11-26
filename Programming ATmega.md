# Programming ATmega
Notes for programming ATmega family chips using In-Serial Programming (ISP).

## Programmer
Use a [USBasp](https://www.fischl.de/usbasp/) to use In-System Programming ([ISP](https://en.wikipedia.org/wiki/In-system_programming)), to program the ATmega chip. You can use either the 10-pin or 6-pin header, which just removes the GND/NC connections in the 10-pin. For any driver issues, install `zadig` and install the `libusb-win32` drivers. It is recommended to use `AVRDUDESS` (which is the GUI version of `avrdude`) to program with `USBasp`. If you need the bootloader, it should be located in `C:\Users\USER\AppData\Local\Arduino18\packages\arduino\hardware\avr\1.8.6\bootloaders\atmega` and in the case of CANBOB you should choose the bootloader for the `ATmega328P`, which is the file named `ATmegaBOOT_168_atmega328_pro_8MHz.hex`.

## Programming Procedure
1) First find the programming header, should either be a 6-pin or 10-pin SPI header. Connect `USBasp` to the PC and to the programming header.
2) Open `AVRDUDESS` and select `USBasp ISP and TPI programmer` under the `Programmer` dropdown list.
3) For the rest of the settings,
    - Select `usb` under the port list.
    - Set the value under `Baud rate` to be 115200.
    - Set the `Bit clock` to `32 kHz` from the dropdown list.
4) Now press `Detect` at the top right of the window. The chip model should now be outputted in the black terminal window at the bottom. If not then your connections and that your chip is functional.
5) Next is to set the fuse settings.
    - Click where it says `Fuse settings` and it should open up the browser to an AVR Fuse Calculator webpage.
    - Choose the AVR part name from the dropdown list. Newer chips like the `ATmega328PB` are not listed, but choosing their older versions called `ATmega328P` also works.
    - Under `Feature configuration`, uncheck the `Divide clock by 8 internally` box, and use the first dropdown to select an External Full-swing Crystal that is similar to the default one. For example, the default ATmega328P setting is `Int. RC Osc. 8 MHz; Start-up time PWRDWN/RESET: 6 CK/14 CK + 65 ms;  [CKSEL=0010 SUT=10]; default value`, therefore a similar one would be `Ext. Full-swing Crystal; Start-up time PWRDWN/RESET: 17K CK /14 CK + 65 ms; [CKSEL=0111 SUT=11]`.
    - Once both settings are set click on `Apply feature settings`.
    - Scroll down to find the fuse values under `Current settings`. The full number under the `Low`, `High`, and `Extended` columns need to be written in the `L`, `H`, and `E` boxes respectively, in `AVRDUDESS`.
    - Once the values are copied over, check the `Set fuses` checkbox and press `Write`.
6) After you set the fuses, the `Bit clock` can now be set to the default `376 kHz`.
7) Under the `Flash` section, click on the three dots on the side and select the provided (or compiled) `.hex` file.
8) Press `Program!` and it should be successful.

## Known Issues
Listed below are some potential problems you may have when trying to program an ATmega using ISP.

- `USBasp` has driver issues and `AVRDUDESS` can't program it or Windows doesn't recognise it correctly.
    - **SOLUTION:** Use `zadig` and go to `Options -> List All Devices`, select USBasp from the dropdown list. Different PCs need different drivers but the ones confirmed to work were `libusb-win33 (v1.4.0.0)` and `libusbK (v3.1.0.0)`. The driver that was actually correctly installed should appear on the left dialogue box upon re-opening the program to refresh the list.
- `AVRDUDESS` cannot detect the chip after a flash,
    - **SOLUTION:** Unplug and plug back in the programmer and press detect again.
- Arduino IDE does not recognise the ATmega and therefore refuses to generate the hex file for flashing.
    - **SOLUTION:** Download the `arduino-cli` and copy it to the sketch directory where the `.ino` is saved. Execute `arduino-cli booard listall` to list all of the compiler-compatible boards. The board list is used to figure out what chip to compile for. For example, the board name `arduino:avr:pro` is for the Arduino Pro Mini which uses an `ATmega328P`. Once the board name is figured out use  `.\arduino-cli.exe compile -b <BOARDNAME> . --build-path "./build"` to generate the hex file under a new folder called `/build`.
- When using a USB to flash a board (usually Arduino boards), the Arduino IDE would only be able to upload/flash once or not at all,
    - **SOLUTION:** Use `AVRDUDESS` to set the fuses for an external oscillator. Could also flash the bootloader through `AVRDUDESS` but can also select `Burn Bootloader` from `Tools -> Burn Bootloader` in the Arduino IDE. To burn the bootloader a programmer needs to be connected and selected under `Tools -> Programmer` first. It was noticed that the problem would only be fixed if both the programmer and USB were connected when uploading, but in theory the programmer need not be connected.
