# GPIO
Notes on General Purpose Input Output (GPIO) ports.

Can be [[Open Drain]] or [[Push-pull]].

## Initialisation
Best to initialise as input always, since input is at high impedance, little current will flow through the pin, thus minimising damage. For example, if the pin is initialised as an output high or low, then the current flowing through that pin to or from an external device might damage the chip.
