# Unregulated Power Supplies
Converts the 230 VAC RMS mains supply and converts it to a lower DC voltage (rectification). Unregulated because the voltage changes based on the load R or I. **NOT** stable and needs to match V/I of operating device. Can be "regulated" using a [[Zener Diode]].

([Source](https://www.electronics-tutorials.ws/blog/unregulated-power-supply.html))

## Half Wave Unregulated Power Supply
![image.png](assets/image_1720519501588_0.png)
- Mains supply is applied to the primary windings of **T1**, and it gets stepped down to a lower voltage.
- Diode only lets the positive half of the wave through.
- Smoothing capacitor (bulk capacitor?) **C1** charges up and smooths the output by discharging at every negative wave cycle, and charging at every positive wave cycle.
    - Rate of discharge is determined by the load time constant
    - Amount of charge depends on $V_{T1-peak}$ since capacitor charge $Q = V \cdot C$
- $V_{out} = \frac{1}{\pi} \cdot V_{T1-peak} = 0.318 \cdot V_{T1-peak}$.

### Issues
- **C1** cannot provide a perfect smooth DC output.
    - Looks somewhat sawtooth.
    - Variations are called **ripples**.
        - In the Half-wave case, the ripples are the same as the input AC frequency.
        - Amount of ripple depends on load characteristics.
        - For a given **C** value, smaller **R_{L}** (or greater **I_{L}**) leads to more discharge --> increases ripple.
- Can increase **C** size by having multiple **C**s in parallel --> improving the ripples.

## Full Wave Unregulated Power Supply
![image.png](assets/image_1720521226939_0.png)
- **T1**'s secondary winding is wired in 180 degrees phase difference between the upper and lower part.
    - Also called a centre tapped transformer which generates two equal and opposite waveforms.
- When the top half is positive V the bottom half is negative V, and vice versa.
- Kind of two half wave rectifiers together.
- $V_{out} = \frac{2}{\pi} \cdot V_{T1-peak} = 0.636 \cdot V_{T1-peak}$.

### Advantages
- Requires half the smoothing capacitor size as half wave since it discharges at twice the time.
- Results in a higher ripple frequency which is easier to filter out.
