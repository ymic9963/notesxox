# Keyboard
- Video that inspired me,
	- [I Built My Dream Keyboard from Absolute Scratch by Christian Selig](https://www.youtube.com/watch?v=7UXsD7nSfDY)
- Plan,
	- Split keyboard
	- Can connect both individually or one through the other
	- Have another port so that a normal keyboard can be connected
	- Have a switch to turn off keyboard function.
	- GPIO outputs?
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

## Microcontroller
  See the compatible microcontrollers [here](https://docs.qmk.fm/compatible_microcontrollers).

### Programming
- See [[Programming ATmega]]
- Use [USBasp](https://www.fischl.de/usbasp/). Can buy online [here](https://www.amazon.co.uk/Hobby-Components-USBASP-Programmer-Adapter/dp/B06XYV162N?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=A2RXZ7AVVSC60B&gQT=3) and [here](https://www.amazon.co.uk/DollaTek-Aluminum-USBISP-USBASP-Programmer/dp/B0BGPG1VZ6?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=A3SCFTIO8CSK1X&gQT=3).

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

## QMK
- [Compatible Microcontrollers](https://docs.qmk.fm/compatible_microcontrollers)
	- Low power STM32 would be nice
		- [STM32L422RBT6](https://www.mouser.co.uk/ProductDetail/STMicroelectronics/STM32L422RBT6?qs=%252BEew9%252B0nqrA04K9eD8DXcg%3D%3D)
		- [STM32L4x2](https://www.st.com/en/microcontrollers-microprocessors/stm32l4x2/products.html)
- [Intro](https://docs.qmk.fm/newbs)
- [VIA](https://caniusevia.com/docs/specification) can be used with QMK.

## ZMK
- Used for wireless keyboards.