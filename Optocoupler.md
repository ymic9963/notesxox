# Optocoupler
Notes for how to use and choose an optocoupler.

Four types,
- Photo-transistor
- Photo-darlington
- Photo-SCR
- Photo-TRIAC

For high speed communications you would usually have a [[Digital Isolators]].

Used for [[Zero Cross Detection]].

## Design Considerations
CTR equation $CTR = \frac{I_{c}}{I_{f}} \times 100%$.

The input to the LED must fullfil the LED trigger current sufficiently.

A diode in anti-parralel at the LED inputs is common in order to remove reverse voltage spikes from exceeding the LED's reverse voltage. A Zener can also be put to clamp the reverse voltage at e.g. 3V before the diode conducts. This must be higher than the LED's forward voltage.

CTR can vary quite a bit between models so it is important to consider. The minimum CTR must allow for enough current through the transistor to ensure proper turn on. To figure this out use the CTR equation $I_{c} = CTR_{min} \times I_{f} ( \times N_{CTR})$. Then use the typical transistor biasing equation to find the required load resistor,

$$
R_{L} = \frac{V_{CC} - V_{CE}}{I_{C}} = \frac{V_{CC} - V_{CE}}{CTR_{min} \times I_{f} ( \times N_{CTR})}
$$
The value of $V_{CE}$ might be negligible when the transistor is fully open so that could be set to 0.
 
[(PDF) How to Use Optocoupler Normalized Curves](assets/applicationnote45.pdf)
[(PDF) Wurth - ANO007 | Understanding Phototransistor Optocouplers](<assets/o760909v410 ANO007a_EN.pdf>)
[(PDF) Vishay - Guidelines for reading an optocoupler datasheet](assets/edn0715.pdf)

[Electronics Tutorials](https://www.electronics-tutorials.ws/blog/optocoupler.html)
