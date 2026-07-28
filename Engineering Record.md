# Engineering Record
Notes on what I have done in my engineering career.

## Short Version
- Designed and tested CAN board that accepts CAN signals from external uC SPI or a USB host. Convinced company to open source the hardware design.
- Designed and developed plugins for KiCad. A BOM generation plugin and a Net Class Clearance Matrix plugin.
- Designed and tested a drone motherboard containing, main/backup power switching using hardware logic with comparators, discrete buck covnerter, supercapacitor used in power failure conditions, and more.
- Designed and tested a battery monitoring solution capable of 100A.
- Simulink drivers.
- Hardware debugging of returned PCBs.
- Integration testing.

## Hardware
- BMS using a BQ76940 battery monitor IC.
    - 2 x 12S batteries.
    - Up to 150A with parallel MOSFETs for switching on/off.
    - Implements current sensing, SPI communication to a uC, and programmable short circuit and undervoltage detection.
- Input switcher using the LTC4359 to switch between two power sources.
    - Implemented hardware logic using comparators for when the system should switch between the supplies.
- Buck DCDC regulator designs using LTC3891,
    - Adjustable and fixed voltage output.
    - Synchronous.
    - Compensation network was also implemented.
- Motor drivers,
    - DRV8434.
- USB Hub,
    - TUSB2046 USB Hub IC.
    - TPS2044 Power Management IC to be used with the power on and overcurrent signals of the Hub IC.
    - FT2232HL Dual USB to UART IC for one of the ports.
- Supercapacitor charging using the BQ25173,
    - Charge a supercapacitor to be used in the case of power failure.
- PWM ORing,
    - ORing of multiple PWM signals using nMOSFETS.
    - Level shifting and un-inverting the output using a pMOSFET.
- USB CAN Node,
    - Using the MCP2551 and MCP2515.
    - Choose between external 5V uC input or USB input.
    - Send or receive CAN messages.
    - Broken out pins provided extra features.
- Triac (T835T-6L) circuits using opto-triacs (MOC3020M)
- Optocoupler circuits (DPC817D-C-TU)

## Software
- Implemented an Explainable AI with hardware on a RasPi.
- ESP32 WiFi Ultra Low Powered Stereo Camera,
    - Sends images via HTTP Request.
    - One uC enters sleep mode and switches off the other one.
    - Can change settings through the website.
- MSP430,
    - Generic programming with interrupts.
- C6748 Development board,
    - Programmed multiple filters.
    - Modulation.
- Personal projects written in C,
    - DFT tool with my own FFT implementation.
    - Simple Wave generator (swavgen) with different encodings.
    - Trace Width Calculator.
