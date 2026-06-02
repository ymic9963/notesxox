# Optocoupler
Notes for how to use and choose an optocoupler.

Four types,
- Photo-transistor
- Photo-darlington
- Photo-SCR
- Photo-TRIAC

## Photo Transistor
A diode in anti-parralel at the LED inputs is common in order to remove reverse voltage spikes from exceeding the LED's reverse voltage. A Zener can also be put to clamp the reverse voltage at e.g. 3V before the diode conducts. This must be higher than the LED's forward voltage.

## Photo Triac
The input to the LED must fullfil the LED trigger current sufficiently.

[(PDF) Wurth - ANO007 | Understanding Phototransistor Optocouplers](<assets/o760909v410 ANO007a_EN.pdf>)
[(PDF) Vishay - Guidelines for reading an optocoupler datasheet](assets/edn0715.pdf)

[Electronics Tutorials](https://www.electronics-tutorials.ws/blog/optocoupler.html)
