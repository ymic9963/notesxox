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
- [Ergogen](https://ergogen.xyz/#)
	- To generate ergonomic keyboard layouts.
	- [GitHub](https://github.com/ergogen/ergogen)
	- [Absolem Keyboard Example](https://zealot.hu/absolem/)
	- [Ergogen Tutorial](https://flatfootfox.com/ergogen-introduction/)
- [mb kits](https://mechboards.co.uk/collections/kits?sort_by=best-selling&filter.v.m.custom.kits-size=Split)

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