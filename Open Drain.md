# Open Drain
Open Drain (or Open Collector depending on transistor used) is a pin configuration where [[Pull-up and Pull-down Resistors]] are used either internally or externally on the transistor used. When the transistor is off or "open" (hence the name) the voltage on that line, whether high or low, stays the same. When the transistor closes, it connects this pulled up/down line to a high or low voltage to signal a change.

For example, a line is pulled high, then the transistor in an open drain configuration connects it to the low side (or ground) to signal a state change.

Used in [[I2C]].

![Open-vs-Drain-Collector.png](assets/Open-vs-Drain-Collector.png)
