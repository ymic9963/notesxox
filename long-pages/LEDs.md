## LEDs
- You know what it is.
- Use **millicandela** or [mcd] to measure the brightness.
- Check supply V and add a resistance before it,
	- e.g. $V_{s} = 3V3, V_{LED} = 2V, I_{LED} = 20 mA$
	- Minimum resistor value required, $R = \frac{V}{I} = \frac{3.3 - 2}{20 \times 10^{-3}} = 650 \Omega$.
    - $I_{LED}$ can be based on the current/luminance in the datasheet, which means it can be anything between very small values and max supported current.
- LEDs that are >10V usually have a resistor built-in.
([Source](https://learn.sparkfun.com/tutorials/light-emitting-diodes-leds/get-the-details))