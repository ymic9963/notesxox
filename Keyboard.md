# Keyboard - 69SPLI
Here's the video that inspited me to start designing my own keyboard,

[I Built My Dream Keyboard from Absolute Scratch by Christian Selig](https://www.youtube.com/watch?v=7UXsD7nSfDY)

## Features
I wanted my keyboard to have these features,
- Split QWERTY keyboard with 69 keys.
- 3V3 and 5V operation.
- GPIO and PWM Outputs.
- Any remaining pins have been broken out to pin headers. This means that UART, I2C, ADCs, 5V, and 3V3 are accessible.
- Uses only USB-C cables for inter-keyboard and USB host connections.
- Have some [Quantum Keycodes](https://docs.qmk.fm/quantum_keycodes).
- Have a [Mouse Key](https://docs.qmk.fm/features/mouse_keys) for clicking.
- [Key Lock](https://docs.qmk.fm/features/key_lock#key-lock)
- [Caps Lock LED Indicator](https://docs.qmk.fm/features/led_indicators), and LED indicators for the PWM pins.

## Initial Design
Started with [Keyboard Layout Editor](https://www.keyboard-layout-editor.com/#/) (KLE) and designed the two keyboard layouts from there. I could use the arrow keys to move things around accurately, and I managed to split the Keycool 84 preset in the middle to get an idea of what keys I needed. Note the space on the side for the microcontroller (uC).

![split-normal-69.jpg](assets/split-normal-69.jpg)

My first source was markstory's keeb which then led me to the ferris/0_1, and sx60. These are a split keyboard using USB-C and I2C I/O expander, but I wanted to create one with more advanced functionality but looked more like a typical QWERTY keeb.

## Generating the Layout
The exported KiCad layout file can then be used with other tools such as [keyboard-tools.xyz](https://keyboard-tools.xyz/) to generate the layout file. I placed the layout file in the project directory and renamed it to the project name. I then manually changed the reference designators to match the schematic so that the generated layout stays as it is with no changes when importing from schematic.

Other tools that use KLE exist, such as [swillkb](http://builder.swillkb.com/) to generate a case (untested),  [Keyboard Firmware Builder](https://kbfirmware.com/) to generate firmware (untested),

Some KiCad plugins that I found that help with keyboard design: Keyboard footprints placer, KLEPlacement, [jeroen94704/klepcbgen](https://github.com/jeroen94704/klepcbgen/) which generates schematic with uUSB and uC, [adamws/kicad-kbplacer](https://github.com/adamws/kicad-kbplacer) which is the same person that made the website I linked above (needs a schematic first?). 

## Software
[QMK](https://docs.qmk.fm/newbs) was chosen since it's the most popular firmware for wired keyboards, and ZMK is used for wireless ones. It also has a configurator called [VIA](https://caniusevia.com/docs/specification) which can be used with QMK to configure the keyboard. The [Compatible Microcontrollers](https://docs.qmk.fm/compatible_microcontrollers) list, also influenced the uC choice. QMK also provides lighting options, Key Lock, Quantum Codes, and Mouse Keys.

As mentioned before, studying the [ferris/0_1](https://github.com/qmk/qmk_firmware/tree/master/keyboards/ferris/0_1) and [markstory's keeb](https://mark-story.com/posts/view/building-a-split-keyboard-part-2) ([repo](https://github.com/markstory/qmk_firmware/blob/breadboard-split-prototype/keyboards/handwired/breadboard/matrix.c)) were very important in my understanding of how to create a split keyboard. Therefore, most of the code was inspired by these two projects.

(INSERT GPIO CAPABILITIES HERE)

(write about figuring out QMK code)

### Programming
Programming the ATmega would ideally be done through a programming header with a [USBasp](https://www.fischl.de/usbasp/) which can be bought online.

### QMK
For a custom keyboard, it means that you need to fork the [QMK Firmware repository](https://github.com/qmk/qmk_firmware) and create your own keyboard under the `keyboards/` directory. See [Setting Up Your QMK Environment](https://docs.qmk.fm/newbs_getting_started) for more instructions on how to use MSYS2 on Windows to set up the QMK environment, as well as using your fork as the source for building.

Some more QMK-related links,
- [Building Your First Firmware](https://docs.qmk.fm/newbs_building_firmware)
- [Flashing Your Keyboard](https://docs.qmk.fm/newbs_flashing)
- [Test Keyboard](https://config.qmk.fm/#/test/).
- [Documentation Templates](https://docs.qmk.fm/documentation_templates)
- [Documentation Best Practices](https://docs.qmk.fm/documentation_best_practices)
- [Make Documentation](https://docs.qmk.fm/getting_started_make_guide)
- [Tips for Making Layouts Keyboard-Agnostic](https://docs.qmk.fm/feature_layouts#tips-for-making-layouts-keyboard-agnostic)
- [QMK Keyboard Guidelines](https://docs.qmk.fm/hardware_keyboard_guidelines)
- [QMK Configurator](https://config.qmk.fm/)
- [QMK Configurator: Step by Step](https://docs.qmk.fm/configurator_step_by_step)
- [QMK GPIO Drivers](https://docs.qmk.fm/drivers/gpio)
- [QMK Toolbox](https://github.com/qmk/qmk_toolbox)
- [Configuring QMK](https://docs.qmk.fm/config_options)
- [How to Customize Your Keyboard's Behavior](https://docs.qmk.fm/custom_quantum_functions) 
- [config.h](https://docs.qmk.fm/config_options)
- [rules.mk](https://docs.qmk.fm/config_options#the-rules-mk-file)
- [info.json](https://docs.qmk.fm/reference_info_json)
- [Custom Matrix](https://docs.qmk.fm/custom_matrix)

## Hardware
After figuring out the split layout, the different features listed above were implemented in the schematic. I wanted to have USB-C for every connector on the PCB just because of how ubiquitous the cables will/have become. Pin headers were added for programming, and the required external I/O. Some indicator LEDs were also implemented for the Caps Lock and the external PWM/GPIO pins.

Initially no I/O Expander would have been used, and a 24-pin USB-C Connector would connect the rows and columns on the other side of the keyboard. This would work with a USB3.0 cable, but it would mean that the cable is not reversible. For that reason (and many other reasons), it was descided to use an I/O Expander. This is what led me to the Ferris keeb and Mark's project.

The biggest hardware issue was actually soldering the USB-C connectors. The connections had to be individually verified and sometimes I wasn't sure if they were actually soldered on because of the small amount of solder required to solder them without bridging. We got there in the end so all good.

### Microcontroller
The uC chosen was the popular ATmega32U4. This is the one used in the Pro Micro and it's very popular within the mech keeb community.
  See the compatible microcontrollers [here](https://docs.qmk.fm/compatible_microcontrollers). Using the **ATmega32U4**. See Section 10.3.1 for using PWM outputs. Use PB5-7 for the PWM outputs as shown in the [(PDF) Arduino Micro schematic](assets/arduino-micro-schematic.pdf).

### Parts Sourcing
I wanted the cheapest parts possible of course, so most electronics parts were sourced from Mouser and everything else was from AliExpress. All parts are listed in the project BOM(s) and some other great suppliers I found are listed below,

- [Mechanical Keyboard Parts](https://www.alexotos.com/keyboard-vendor-list/)
- [Keyboard Parts Wiki](https://www.reddit.com/r/MechanicalKeyboards/wiki/switch_suppliers/)
 
## Development
It was quite difficult to figure out how to develop the keyboard since it's more encouraged to modify an existing one rather than to create one from scratch. Trying to understand how to do things was confusing at the start but it slowly made sense along the way. I've listed some examples and guides below that really helped me initially.

After designing the hardware, I started with developing the software. Initially I created a `readme.md` based on the template, then I started creating my `keyboard.json` based on the [`info.json` Reference](https://docs.qmk.fm/reference_info_json). This is the only mandatory file as stated in [QMK Keyboard Guidelines](https://docs.qmk.fm/hardware_keyboard_guidelines). A keyboard is only valid if there is a `keyboard.json` in the directory. An `info.json` can be used if you have multiple keyboard revisions in the same directory.

A custom matrix would be required for this keyboard, which is what the examples I listed also use, therefore based on the [Custom Matrix](https://docs.qmk.fm/custom_matrix) page, I created a `matrix.c` file and added it to a `rules.mk` file by writing `SRC += matrix.c`.

## Examples
- [HalFrgrd/SplitKeyboard](https://github.com/HalFrgrd/SplitKeyboard)
- [sx60](https://github.com/qmk/qmk_firmware/tree/master/keyboards/sx60)
- [mechwild/sugarglider](https://github.com/qmk/qmk_firmware/blob/master/keyboards/mechwild/sugarglider/matrix.c)
- [clueboard/66](https://github.com/qmk/qmk_firmware/tree/master/keyboards/clueboard/66)
- [markstory's keeb](https://mark-story.com/posts/view/building-a-split-keyboard-part-2) ([repo](https://github.com/markstory/qmk_firmware/blob/breadboard-split-prototype/keyboards/handwired/breadboard/matrix.c))
- [ferris/0_1](https://github.com/qmk/qmk_firmware/tree/master/keyboards/ferris/0_1)
- [ktec/ergodone](https://github.com/qmk/qmk_firmware/blob/master/keyboards/ktec/ergodone/matrix.c)
- [viktus/sp111](https://github.com/qmk/qmk_firmware/blob/master/keyboards/viktus/sp111/matrix.c)
- [zsa/moonlander](https://github.com/qmk/qmk_firmware/blob/master/keyboards/zsa/moonlander/matrix.c)

## Parts
- Bought these [Gateron G Pro V3](https://www.aliexpress.com/item/1005006376024657.html?spm=a2g0o.productlist.main.1.605072adiAvOlK&algo_pvid=d61302fd-4a3e-4621-9b25-2586d2310526&algo_exp_id=d61302fd-4a3e-4621-9b25-2586d2310526-0&pdp_ext_f=%7B%22order%22%3A%221854%22%2C%22eval%22%3A%221%22%7D&pdp_npi=4%40dis%21GBP%2121.38%2121.00%21%21%21202.63%21199.03%21%40210390c217497208645757005e8ffc%2112000036949493892%21sea%21UK%210%21ABX&curPageLogUid=XK9SpElfnDSy&utparam-url=scene%3Asearch%7Cquery_from%3A) for the switches.
- Right angled [Female Headers](https://www.aliexpress.com/item/1005008210852764.html?spm=a2g0o.productlist.main.11.5951RDpTRDpTDy&algo_pvid=97b5e9f2-4d46-494e-8d51-9394c2b8fe5a&algo_exp_id=97b5e9f2-4d46-494e-8d51-9394c2b8fe5a-10&pdp_ext_f=%7B%22order%22%3A%22157%22%2C%22eval%22%3A%221%22%7D&pdp_npi=4%40dis%21GBP%210.72%210.69%21%21%210.95%210.91%21%40210390b817501769764347498e95de%2112000044248658299%21sea%21UK%210%21ABX&curPageLogUid=mr5WulFFzTTN&utparam-url=scene%3Asearch%7Cquery_from%3A) for the GPIO outputs.
- [Rubber feet](https://www.aliexpress.com/item/1005005315398342.html?spm=a2g0o.productlist.main.3.4748375aiK7Q6P&algo_pvid=0eb16b67-2bd8-4d60-8ca0-8935b1df2172&algo_exp_id=0eb16b67-2bd8-4d60-8ca0-8935b1df2172-2&pdp_ext_f=%7B%22order%22%3A%221184%22%2C%22eval%22%3A%221%22%7D&pdp_npi=4%40dis%21GBP%211.36%210.77%21%21%211.78%211.00%21%40211b876717502407321936814e95f2%2112000032599811957%21sea%21UK%210%21ABX&curPageLogUid=ai25pIIcWdIf&utparam-url=scene%3Asearch%7Cquery_from%3A) for the PCB.

## Links
- [Keebfolio](https://keebfolio.netlify.app/en/staggered/) : List of keyboards
- [Keyboard University](https://www.keyboard.university/) : Dead website?
- [Keebsallday](https://rawatakhilesh.github.io/keebsallday/) : List enthusiast mechanical keyboard related websites
- [Keyboard PCB Guide](https://github.com/ruiqimao/keyboard-pcb-guide) : Old GitHub guide for getting started on designing mech keebs
- [r/MechanicalKeyboard Wiki](https://www.reddit.com/r/MechanicalKeyboards/wiki/index/)
	- [Custom Keyboards](https://www.reddit.com/r/MechanicalKeyboards/wiki/customkeyboards/)
- [Ergogen](https://ergogen.xyz/#)
	- To generate ergonomic keyboard layouts.
	- [GitHub](https://github.com/ergogen/ergogen)
	- [Absolem Keyboard Example](https://zealot.hu/absolem/)
	- [Ergogen Tutorial](https://flatfootfox.com/ergogen-introduction/)
- [A cool guide](https://www.masterzen.fr/2020/05/03/designing-a-keyboard-part-1/) (unfinished unfortunately)

## Future work
Maybe,
- Implement the [PCAL6416A](https://www.nxp.com/docs/en/data-sheet/PCAL6416A.pdf) so that the output level of the GPIOs can be changed on the right keyboard only.
    - This would therefore remove the need for a 3V3 LDO on the left side which can just be DNP.
    - Right side would implement the LDO.
    - Might not do this actually since someone might want the broken out GPIOs to be 3V3...
- More ESD protection? See if it's a problem.
- Power indicator lights... 
- Add SP3T switch for 5V/3V3 and have the off point being the middle. This is to ensure proper switching from 5V to 3V3.
- Organise notes for posting 
- Maybe use the MCP23018 since [QMK supports it](https://github.com/qmk/qmk_firmware/blob/master/drivers/gpio/mcp23018.c)? MCP23018 and MCP23017 [use the same code](https://github.com/qmk/qmk_firmware/pull/19824#discussion_r1543839681)? 
- Put the two projects together like the Ferris does it...this should go well.
- uC might be an issue so maybe best to move it closer to USB connector
- QMK LUFA Bootloader?
- Use the Split Keyboard feature with 2 uCs? That could be beneficial for better performance and more advanced usage.
- USB-C could be to the side to signify it's the keyboard connector
- Use as much SMT as possible?
- Could the PWM be low-passed into a voltage to have a variable voltage output capable of driving very small loads? Simulate...

Highest priority for next version:
- Add a mechanical/off-board/auxiliary parts schematic sheet where the extras would be put there for the fully system BOM.
- Rounded traces
- Fix size of PCBs 
- uC 45 degree angle
- Artsy silkscreen
- Hardware fuse
- Fix 3V3 operation based on Figure 21-4
- uC should not need USBASP header so breakout to regular header or keep it as a 6 pin but just close to that
- Remove the Vcc from the prog header? Or add a jumper to disconnect or add a Vcc to the breakout header
- Use Pro Micro schematic for 5V and 3V3 operation using a solder jumper
- Add Vcc Gnd and I2C headers for second half of board.
- Use recommended layout for TVS on D+/- and maybe have it before the series resistors?
- Change MCP23017 to MCP23018 to match drivers (even though it should be the same code)
- Change ALL USB-C to [GCT USB4085](https://www.mouser.co.uk/ProductDetail/GCT/USB4085-GF-A?qs=KUoIvG%2F9Ilba1bQOahfWjw%3D%3D) because it is THT. 
- Maybe try to have LEDs on the actual GPIOs instead of indicators
- Place diodes on front layer
- Move D33 and D7
- Think aabout size of space keys and if a full set of a normal keyboard will work for it
- Add checks in sofrtware to check if right side has been removed
- Add more GND connections to right board
- Create a GPIO layer for controlling the GPIOs such as PWM or on off input output.
- Make one output be port C and one output be port B for the two timer things
- Is it really necessary to have GPIO outputs from MCU on right side...?
- Speaker thing is NOT tested so must be figured out before next version...
- Use a SSD1306 OLED on I2C line? See QMK OLED feature. This would be on the right side probably.
- Maybe make it...6split7? 67split? 67 keys. No need for it to be 18+ like this!!! 67 keyboards are also common so I could see what they use. Can also have a GIF with the keyboard halves going up and down like the motion. PgUp/PgDn keys would be removed and moved to the arrow keys Fn layer. Hopefully this works with Shift for Home/Insert.
- Use as many of the PWM features as possible
- Sinewave generation from PWM?
- Use an op amp for amplifying sine waves to drive a speaker?

## Notes
they describe their [Data Driven Configuration](https://docs.qmk.fm/data_driven_config) uses these files, and that it aims to use info.json as the single source of truth.

Other than these files, because of the I2C I/O expander configuration, a [Custom Matrix](https://docs.qmk.fm/custom_matrix) in a matrix.c file is needed. 

Use the [Backlight](https://docs.qmk.fm/features/backlight) feature for external LEDs?

The [Split Keyboard](https://docs.qmk.fm/features/split_keyboard) feature is ONLY for using a uC on each side!

Column 6 is on both sides...I  believe this is wong!

New version should have rounded traces and be more artistic!

Features it can have (these must be specified in the keymap file),
[Audio](https://docs.qmk.fm/features/audio)
[Mouse Keys](https://docs.qmk.fm/features/mouse_keys)
[Layers](https://docs.qmk.fm/feature_layers)
[Combos](https://docs.qmk.fm/features/combo)

Maybe:
[Leader Key](https://docs.qmk.fm/features/leader_key)
[Key Lock](https://docs.qmk.fm/features/key_lock)
Custom functions like the F(0) [here](https://docs.qmk.fm/keymap#base-layer)

Using the [ISO Keycodes](https://docs.qmk.fm/faq_keymap#what-are-the-default-keycodes)
Can adapt the `matrix.c` used by [QMK](https://github.com/qmk/qmk_firmware/blob/master/quantum/matrix.c) 
See my [issue here](https://github.com/qmk/qmk_firmware/issues/26082) for properly setting up the matrix pins

Must add a [Debounce](https://docs.qmk.fm/feature_debounce_type) type

COL2ROW is how the current flows

Rows are inputs with pull-up resistors therefore appearing constantly high. Columns are outputs with also a default high state. The matrix scan drives each column low, which means that the row will go low on that key press. Then you read the rows.

Examples using mcp23018.h found using vimgrep
[ktec/ergodone](https://github.com/qmk/qmk_firmware/blob/master/keyboards/ktec/ergodone/matrix.c)
[mechwild/sugarglider](https://github.com/qmk/qmk_firmware/blob/master/keyboards/mechwild/sugarglider/matrix.c)
[viktus/sp111](https://github.com/qmk/qmk_firmware/blob/master/keyboards/viktus/sp111/matrix.c)
[zsa/moonlander](https://github.com/qmk/qmk_firmware/blob/master/keyboards/zsa/moonlander/matrix.c)

Generated `compile_commands.json` using `qmk compile -kb 69split -km default --compiledb` then used that to have some good LSP hints for fixing issues

Compiled the keyboard hex file with `qmk compile -kb 69split -km default` and fixed the issues until I got the compiled binaries!

I had to add some source files to `rules.mk` so that they could be linked.

Install [QMK Toolbox](https://qmk.fm/toolbox) for easier flashing and debugging of keyboard...but I'm not sure if it works since it didn't set the fuses

[(PDF) Arduino Pro Micro Schematic v13b.pdf](assets/Pro_Micro_v13b.pdf)

Make note for this setting [I2C Master Driver](https://docs.qmk.fm/drivers/i2c)

The [zsa](https://www.zsa.io) keyboards use the MCP23018 and the dev on the QMK discord (drashna) said that there were reports of missed keystrokes. They also recommended the STM32G0B1 ([Mouser](https://eu.mouser.com/c/semiconductors/embedded-processors-controllers/microcontrollers-mcu/arm-microcontrollers-mcu/?q=STM32G0B1&instock=y&sort=pricing))

[tzarc/djinn](https://github.com/qmk/qmk_firmware/tree/master/keyboards/tzarc/djinn)

[uC for QMK keyboards comparison](https://gist.github.com/drashna/9acf0368f9a2789fa12bdf749206969c)

HWBE must be set to 0 so that the HWB pin can force bootloader execution
BOOTRST must also be set so that bootloader starts after a reset
Each of these settings allows entering the bootloader. Can just have HWBE. See USB DFU datasheet.

So the USB signal itself was fine...issue was with connector and the soldering of the IC. I flashed the regular QMK firmware and it worked after some bugfixing. Now I need to get a custom one to work. The HWBE thing puts the device in the bootloader mode on reset but needs to be reset via dfu-bootloader in order to enter the application. I guess this is fine? I don't want to have the Caterina on because it has a 8s window for the bootloader.

[Post on AVRfreaks](https://www.avrfreaks.net/s/topic/a5CV4000000wg0TMAQ/t405606) 

400 kHz max I2C/TWI speed on ATmega32u4

To use custom functions with the keys you need to first define a [Custom keycode](https://docs.qmk.fm/custom_quantum_functions#custom-keycodes) then use the process_record_user() function as shown in the example to check for that keycode. I think you can define the keycode in the keymap file and then use process_record_kb() in the keyboard source file and not the keymap if that's desired.

Next steps,
Flash left side with the new code to test the GPIO stuff. It would need to have the HWBE fuse set again in order to flash it...
Figure out how to do PWM stuff. Could also try out the audio feature or backlight feature but that might be a hacky way
Test audio feature
When all of these things are tested, the high priority future work should be done.

## PWM
Example for using PWM pins on AVRs here https://www.electronicwings.com/avr-atmega/atmega1632-pwm
Also a PDF on it here https://ww1.microchip.com/downloads/en/AppNotes/Atmel-2542-Using-the-AVR-High-speed-PWM_ApplicationNote_AVR131.pdf
Arduino docs https://docs.arduino.cc/tutorials/generic/secrets-of-arduino-pwm/#using-the-atmega-pwm-registers-directly
See sections 13.6.3/4 of the ATmega32U4 datasheet for more information on Fast PWM and phase correct PWM.
There are 8-bit, 10-bit, and 16-bit timers on the chip
B5/6/7 are on Timer 1
C6 is on Timer 3
C6/7 are on Timer 4



