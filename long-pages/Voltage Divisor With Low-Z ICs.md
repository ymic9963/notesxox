Notes to point out why you can't use voltage divisors with ICs or any processor.

## Circuit
![image.png](../assets/image_1720791370772_0.png)

- In this scenario $R_{3}$ is a processor with a very low input impedance that needs 3V3 to work (this won't happen in cases where $R_{3}$ is high $Z$).
- $R_{1}$ and $R_{2}$ act as a voltage divisor to create 3V3 at $R_{2}$.
- This turns on the processor $R_{3}$ which requires a high current from the source therefore stressing $R_{1}$ very much.
- The voltage divisor is also compromised because the parallel resistance is now $R_{T} = (\frac{1}{2 \cdot 10^{3}} + \frac{1}{1})^{-1} = 0.99 \Omega$, therefore the voltage drops to $V_{O} = 5 \cdot \frac{0.99}{1000.99} = 0.005 V$ which turns off the device!
- Now the voltage divisor is back to normal and the device can turn back on?!
- This happens multiple times very fast and...oh no... it's broken.