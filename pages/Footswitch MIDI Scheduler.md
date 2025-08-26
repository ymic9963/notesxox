## Concept
- An open-source MIDI pedal that can be told via Bluetooth, USB, or WiFi to send custom MIDI messages through USB or MIDI IN/OUT.
- Only large MIDI foot controllers exist, they offer a large amount of presets and settings.
    - MIDIF will be a single, small, foot switch that will send the programmed MIDI event over the desired communication.
- Main point for this is that anyone can make it, and is very inexpensive.
- Size is still under consideration.
- Main use will be to move through DAW markers or to play/pause a backing track from the foot of the musician.
    - Could also send keyboard commands?
- Can use the switch in different ways,
    - Momentary switch
    - Toggle
    - Activate when depressed
    - Activate when pressed
- Can program what the next input will be so that a set list can sort of be made,
    - e.g. Song 1 has Midi Even A, B and C, Song 2 has Midi event D, E, F, but on the MIDIF it'll be listed in sequential order like A B C D E F and the user can choose when to trigger the events.

## Existing Products
- [M-VAVE Chocolate BT Wireless MIDI Controller](https://www.amazon.co.uk/QIONGHA-Chocolate-Wireless-Controller-Rechargeable/dp/B09SX43R2P)
    - Great [tutorial](https://www.youtube.com/watch?v=H2Nt3csPPzs)
    - Great [guide](https://forum.mod.audio/t/midi-chocolate-controller-with-the-mod-dwarf-an-introduction/7003)
- [Ampero Control](https://www.hotoneaudio.com/products/controlers/Ampero%20Control)
- [Xsonic Airstep Smart Controller](https://www.thomann.de/ie/xsonic_airstep_smart_controller.htm)
- [Xsonic Airstep Lite Controller](https://www.thomann.de/ie/xsonic_airstep_lite_controller.htm)

## Specification Notes
- Will use the strongly reciprocal [[CERN OHL]].
- Will need to use Bluetooth, USB, or WiFi to be programmed to change the MIDI event.
- [[ESP32]] will be used for the onboard WiFi and Bluetooth capabilities.
    - Dev-board or chip?
- USB to UART for Sending the MIDI data over USB.
    - Shouldn't really need to receive anything back.
- 3D printed enclosure.
    - Will it be strong enough?
        - Probably not but oh well
- Program it via a cli tool...hehe

## Components
- [[ESP32]]
    - On [Mouser UK](https://www.mouser.co.uk/c/semiconductors/wireless-rf-integrated-circuits/rf-system-on-a-chip-soc/?m=Espressif&type=BLE%205.0%2C%20Wi-Fi)
- USB to UART (Serial)Chip
    - Based on this ESP32 IDF [guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/establish-serial-connection.html)
        - CP2012 is only in QFN packages
        - FTDIs come in SOP, Mouser [link](https://www.mouser.co.uk/c/semiconductors/integrated-circuits-ics/interface-ics/usb-interface-ic/?q=usb&package%20%2F%20case=SOIC-20~~SSOP-28&product%20type=USB%20Interface%20IC&type=Bridge%2C%20USB%20to%20UART&instock=y&sort=pricing&rp=semiconductors%2Fintegrated-circuits-ics%2Finterface-ics%2Fusb-interface-ic%7C~Package%20%2F%20Case)
            - Possible canditate [here](https://www.mouser.co.uk/ProductDetail/FTDI/FT230XS-U?qs=sGAEpiMZZMsX%252BY3VKDPZyP5eriYtgtkavaou6tk%2F0oE%3D) ?
        - UART ESP32 IDF guide [here](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/uart.html)

## Software
- [Repo](https://gitlab.com/fos-midifootswitch/fos-midifootswitch)
- Check other examples for how to use MIDI with ESP32s
    - ESP32-BLE-MIDI [repo](https://github.com/max22-/ESP32-BLE-MIDI/blob/master/src/utility/Midi.cpp)
    - Arduino MIDI Library [repo](https://github.com/FortySevenEffects/arduino_midi_library)
    - MIDIUSB [repo](https://github.com/arduino-libraries/MIDIUSB)
        - Can be considered a transport layer for the Arduino MIDI Lib
- Make sure to check drivers for the FTDI chip [here](https://ftdichip.com/drivers/vcp-drivers/)
- Can use a YAML file for the MIDI programming?
- Write a User-Mode driver using UMDF
    - [What is User-mode and Kernel-mode?](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/user-mode-and-kernel-mode)
    - [Write your first driver](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/writing-your-first-driver)

## Dev Board
- Need to make a board to use for development.
- Have a programming header
- USB C connector for UART to USB
- Try to allow for future development with WiFi/Bluetooth
