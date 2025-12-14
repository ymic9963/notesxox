# Keyboard - 69SPLIT

- Video that inspired me,
	- [I Built My Dream Keyboard from Absolute Scratch by Christian Selig](https://www.youtube.com/watch?v=7UXsD7nSfDY)

## Features
- 3V3 and 5V operation.
- GPIO and PWM Outputs.
- Split QWERTY keyboard with 69 keys.
- Any remaining pins have been broken out to pin headers. This means that UART, I2C, ADCs, 5V, and 3V3 are accessible.
- Uses only USB-C cables for inter-keyboard and USB host connections.
- Have some [Quantum Keycodes](https://docs.qmk.fm/quantum_keycodes).
- Have a [Mouse Key](https://docs.qmk.fm/features/mouse_keys) for clicking.
- [Documentation for using GPIOs](https://docs.qmk.fm/drivers/gpio).
- [Key Lock](https://docs.qmk.fm/features/key_lock#key-lock)
- [Caps Lock LED Indicator](https://docs.qmk.fm/features/led_indicators), and LED indicators for the PWM pins.

## Links
- [Keebfolio](https://keebfolio.netlify.app/en/staggered/)
- [Keyboard University](https://www.keyboard.university/)
- [Mechanical Keyboard Parts](https://www.alexotos.com/keyboard-vendor-list/)
- [More Resources](https://rawatakhilesh.github.io/keebsallday/)
- [Keyboard PCB Guide](https://github.com/ruiqimao/keyboard-pcb-guide)
- [r/MechanicalKeyboard Wiki](https://www.reddit.com/r/MechanicalKeyboards/wiki/index/)
	- [Keyboard Parts Wiki](https://www.reddit.com/r/MechanicalKeyboards/wiki/switch_suppliers/)
	- [Custom Keyboards](https://www.reddit.com/r/MechanicalKeyboards/wiki/customkeyboards/)
		- [HalFrgrd/SplitKeyboard](https://github.com/HalFrgrd/SplitKeyboard)
- [Keyboard Layout Editor](https://www.keyboard-layout-editor.com/#/)
	- Can use arrow keys to move keys around.
	- Keycool 84 seems cool.
	- Use [swillkb](http://builder.swillkb.com/) to generate a case and a plate from KLE.
		- Can use with [Keyboard Firmware Builder](https://kbfirmware.com/).
- [Ergogen](https://ergogen.xyz/#)
	- To generate ergonomic keyboard layouts.
	- [GitHub](https://github.com/ergogen/ergogen)
	- [Absolem Keyboard Example](https://zealot.hu/absolem/)
	- [Ergogen Tutorial](https://flatfootfox.com/ergogen-introduction/)
- [mb kits](https://mechboards.co.uk/collections/kits?sort_by=best-selling&filter.v.m.custom.kits-size=Split)
- [QMK Configurator](https://config.qmk.fm/)
- [A cool guide](https://www.masterzen.fr/2020/05/03/designing-a-keyboard-part-1/) (unfinished unfortunately)
- This guy [here](https://mark-story.com/posts/view/building-a-split-keyboard-part-2) also created a split keyboard using USB-C and I2C IO expander.
    - His repo is [here](https://github.com/markstory/qmk_firmware/blob/breadboard-split-prototype/keyboards/handwired/breadboard/matrix.c).
    - The Ferris keyboard he talks about is [here](https://github.com/qmk/qmk_firmware/blob/master/keyboards/ferris/0_1/matrix.c).

## KiCAD
- Plugins available that help design,
    - Keyboard footprints placer
    - KLEPlacement
    - [jeroen94704/klepcbgen](https://github.com/jeroen94704/klepcbgen/)
        - Generates schematic with uUSB and uC.
    - [adamws/kicad-kbplacer](https://github.com/adamws/kicad-kbplacer)
        - Needs a schematic first.
        - Tool to generate schematic from layout is weird so don't use.
        - Has a website ([link](https://keyboard-tools.xyz/)) to generate the layout file and skipping the schematic part which is weird.
        - Website can generate layout with USB-C and uC.

### Generating the Layout
- Use [KLE](https://www.keyboard-layout-editor.com/#/) and download the json.
- Use [keyboard-tools.xyz](https://keyboard-tools.xyz/) to generate the layout file.
- Place layout file in project directory and rename file to the project name.
- Manually change the reference designators to match the schematic.
- This is done so that the generated layout stays as it is with no overwrites.

## Software
The software for the keyboard is what will be on the microcontroller.

### QMK
- [Compatible Microcontrollers](https://docs.qmk.fm/compatible_microcontrollers)
	- Low power STM32 would be nice
		- [STM32L422RBT6](https://www.mouser.co.uk/ProductDetail/STMicroelectronics/STM32L422RBT6?qs=%252BEew9%252B0nqrA04K9eD8DXcg%3D%3D)
		- [STM32L4x2](https://www.st.com/en/microcontrollers-microprocessors/stm32l4x2/products.html)
- [Intro](https://docs.qmk.fm/newbs)
- [VIA](https://caniusevia.com/docs/specification) can be used with QMK.

### ZMK
- Used for wireless keyboards.

### Microcontroller
  See the compatible microcontrollers [here](https://docs.qmk.fm/compatible_microcontrollers). Using the **ATmega32U4**. See Section 10.3.1 for using PWM outputs. Use PB5-7 for the PWM outputs as shown in the [(PDF) Arduino Micro schematic](assets/arduino-micro-schematic.pdf).

#### Programming
- See [[Programming ATmega]]
- Use [USBasp](https://www.fischl.de/usbasp/). Can buy online [here](https://www.amazon.co.uk/Hobby-Components-USBASP-Programmer-Adapter/dp/B06XYV162N?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=A2RXZ7AVVSC60B&gQT=3) and [here](https://www.amazon.co.uk/DollaTek-Aluminum-USBISP-USBASP-Programmer/dp/B0BGPG1VZ6?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=A3SCFTIO8CSK1X&gQT=3).

## Questions
- How do you know what pins are assigned?
    - Done in `config.h`.
- How do you create a `keyboard.json`?
    - From the configurator thing but we will use config.h.

## Keyboard Development
- [QMK Keyboard Guidelines](https://docs.qmk.fm/hardware_keyboard_guidelines)
- The line`#include QMK_KEYBOARD_H` at the top in `config.h` includes all keyboard files. ([Source](https://docs.qmk.fm/feature_layouts#tips-for-making-layouts-keyboard-agnostic))

## Examples
- [sx60](https://github.com/qmk/qmk_firmware/tree/master/keyboards/sx60)
- [clueboard/66](https://github.com/qmk/qmk_firmware/tree/master/keyboards/clueboard/66)
- [ferris/0_1](https://github.com/qmk/qmk_firmware/tree/master/keyboards/ferris/0_1) 
    - Code taken from here and markstory? 

## Environment Setup
Setting the environment to develop QMK.

### [Setting Up Your QMK Environment](https://docs.qmk.fm/newbs_getting_started)
- Make sure to install MSYS2 correctly as instructed.
- Because this is a custom keyboard, make sure to make a fork as instructed.

### [Building Your First Firmware](https://docs.qmk.fm/newbs_building_firmware)
- Here you create a `keymap.c` file, which is the layout of the keyboard and the different layers. Example [here](https://github.com/qmk/qmk_firmware/blob/master/keyboards/clueboard/66/keymaps/default/keymap.c).
- Then you compile.

### [Flashing Your Keyboard](https://docs.qmk.fm/newbs_flashing)
- Flashing your keyboard.
- Test it [here](https://config.qmk.fm/#/test/).

Also see,
		- [Configuring QMK](https://docs.qmk.fm/config_options)
			- Explains `ruke.mk` [here](https://docs.qmk.fm/config_options#the-rules-mk-file)
			- Explains `config.h` [here](https://docs.qmk.fm/config_options#the-config-h-file).
			- Add an `info.json` as shown [here](https://docs.qmk.fm/reference_info_json).
				- This file is the same as `keyboard.json`!
		- The [Data Driven Configuration](https://docs.qmk.fm/data_driven_config) page also talks about the files needed by QMK.
		- [QMK Configurator: Step by Step](https://docs.qmk.fm/configurator_step_by_step)
		- **Documentation**,
			- Should be done with [Documentation Templates](https://docs.qmk.fm/documentation_templates).
			- Also see [Documentation Best Practices](https://docs.qmk.fm/documentation_best_practices).
		- [Make Documentation](https://docs.qmk.fm/getting_started_make_guide) (?)

## Parts
- Bought these [Gateron G Pro V3](https://www.aliexpress.com/item/1005006376024657.html?spm=a2g0o.productlist.main.1.605072adiAvOlK&algo_pvid=d61302fd-4a3e-4621-9b25-2586d2310526&algo_exp_id=d61302fd-4a3e-4621-9b25-2586d2310526-0&pdp_ext_f=%7B%22order%22%3A%221854%22%2C%22eval%22%3A%221%22%7D&pdp_npi=4%40dis%21GBP%2121.38%2121.00%21%21%21202.63%21199.03%21%40210390c217497208645757005e8ffc%2112000036949493892%21sea%21UK%210%21ABX&curPageLogUid=XK9SpElfnDSy&utparam-url=scene%3Asearch%7Cquery_from%3A) for the switches.
- Right angled [Female Headers](https://www.aliexpress.com/item/1005008210852764.html?spm=a2g0o.productlist.main.11.5951RDpTRDpTDy&algo_pvid=97b5e9f2-4d46-494e-8d51-9394c2b8fe5a&algo_exp_id=97b5e9f2-4d46-494e-8d51-9394c2b8fe5a-10&pdp_ext_f=%7B%22order%22%3A%22157%22%2C%22eval%22%3A%221%22%7D&pdp_npi=4%40dis%21GBP%210.72%210.69%21%21%210.95%210.91%21%40210390b817501769764347498e95de%2112000044248658299%21sea%21UK%210%21ABX&curPageLogUid=mr5WulFFzTTN&utparam-url=scene%3Asearch%7Cquery_from%3A) for the GPIO outputs.
- [Rubber feet](https://www.aliexpress.com/item/1005005315398342.html?spm=a2g0o.productlist.main.3.4748375aiK7Q6P&algo_pvid=0eb16b67-2bd8-4d60-8ca0-8935b1df2172&algo_exp_id=0eb16b67-2bd8-4d60-8ca0-8935b1df2172-2&pdp_ext_f=%7B%22order%22%3A%221184%22%2C%22eval%22%3A%221%22%7D&pdp_npi=4%40dis%21GBP%211.36%210.77%21%21%211.78%211.00%21%40211b876717502407321936814e95f2%2112000032599811957%21sea%21UK%210%21ABX&curPageLogUid=ai25pIIcWdIf&utparam-url=scene%3Asearch%7Cquery_from%3A) for the PCB.

## Future work
- Implement the [PCAL6416A](https://www.nxp.com/docs/en/data-sheet/PCAL6416A.pdf) so that the output level of the GPIOs can be changed on the right keyboard only.
    - This would therefore remove the need for a 3V3 LDO on the left side which can just be DNP.
    - Right side would implement the LDO.
    - Might not do this actually since someone might want the broken out GPIOs to be 3V3...
- More ESD protection? See if it's a problem.
- Add SP3T switch for 5V/3V3 and have the off point being the middle. This is to ensure proper switching from 5V to 3V3.
- Power indicator lights... 
- Fix size of PCBs 
- Organise notes for posting 
