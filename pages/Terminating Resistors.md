# Terminating Resistors
- Intended to provide impedance matching to minimise reflections along a transmission line.
- Transmission line effects like reflections occur when the length of the conductor is at least 1/6 the distance that a rising/falling edge occupies when propagating.
- Characteristic impedance, $Z_{0} = \sqrt{\frac{L}{C}}$.
	- Based on telegrapher's equations.
	- Inductance and capacitance per unit length.
- Reflection coefficient, $\Gamma = \frac{Z_{L} - Z_{0}}{Z_{L} + Z_{0}} = \frac{V^{-}}{V^{+}} = - \frac{I^-}{I^{+}}$.

## Types
- Unterminated
- Series
    - Single resistor, can be thought of as source/driver termination.
- Parallel
    - Single resistor, can be thought of as load/receiver termination.
- AC
- Power
- Bidirectional
- Thevenin

## Unterminated
- Minimal current required, therefore minimal power consumption.
- Causes the most reflections.
- Could be an acceptable solution for slow data rates over short distances.

## Series (Source) Termination
- Must be placed as close to the driver pin as possible.
- Series terminating resistance $R_{T}$ with the source/driver, where $R_{T} = Z_{0} - R_{s}$.
- Used for only point to point or between a single driver and receiver configuration.
- Essentially the signal encounters a voltage divider initially, and $V_{signal} = \frac{1}{2} V_{in}$
- Then at the receiver the reflection due to the very large impedance at the receiver input, a reflection of the same magnitude (theoretically) happens, therefore $V_{signal} = \frac{1}{2} V_{in} +  \frac{1}{2} V_{in}$.
    - Using the reflection coefficient equation, $\Gamma = \frac{Z_{L} - Z_{0}}{Z_{L} + Z_{0}} = \frac{1M - 50}{1M + 50} \approx 1$.
- At the receiver, the voltage goes twice as high/low, twice as fast as the initial rise/fall time.
- Reflected wave travels back, and due to the max power transfer theorem, and  $ Z_{0} = R_{T} + R_{s}$, the resistance $R_{T}$ dissipates the power of  the reflections.
- If $R_{T} = Z_{0} - R_{s}$ is not true, then reflections continue until the system reaches a steady state.
- Adding a capacitor in series can remove the [[DC Offset]] of the wave.
- Also slows down the rise time (due to the more thinking section?)
### More Thinking
- Another way of thinking about this is that the series terminating resistance dampens the rising and falling edges of the signal, which are the ones that create the most harmonic information.
- Doing an FT on an impulse gives all of the frequencies, since a lot of frequencies are required to make that impulse.
- Dampening happens because of the capacitance of the traces/wires and the resistor forming a low-pass circuit, attenuating the lower frequencies and removing the sharp edges from the wave.

## Parallel (Load) Termination
- Most popular.
- Must be placed as close to the receiver pin as possible.
- Sometimes used between the differential lines and sometimes used as a pull-down/up.
- Parallel terminating resistance $R_{T}$ with the load/receiver, where $R_{L} || R_{T} = Z_{0}$. If $R_{L}$ is very large then $R_{T} \approx Z_{0}$.
- Therefore, once the signal gets to the load, it sees the terminating resistance which is the characteristic impedance of the line, and no reflections happen!
- This is also due to the max power theorem where there is max power transfer to the terminating resistor.
    - Which is also the biggest issue with parallel termination.
- Signal looks the same at every point along the transmission line.
- Driving something with a lot of data busses can cause a lot of power to be dissipated.
- Works well with multiple receivers/drivers as long as there's parallel termination at the start and end of the line.
    - Terminating resistance $R_{T}$ at both ends must be a value so that $Z_{0} = R_{T} || R_{T}$.
        - This is also called **Bidirectional Termination**
    - Lines going to the parallel devices should be as short as possible to avoid further impedance mismatches.

## AC Termination
- Used by putting a capacitor ($C_{T}$) and a resistance ($R_{T}$) in parallel with the receiver.
- When transitions occur $C_{T}$ behaves like a short circuit but when a steady state is reached it essentially behaves like an open circuit.
    - This reduces the power consumption and increases the noise margin.
    - Reduces DC loop current.
- Limits the max data rate of the design, due to $R_{T}$ and $C_{T}$ introducing a low-pass filtering effect.
- Capacitor $C_{T}$ is found by,
    - Finding the cable round trip delay by multiplying the length times the signal speed times two.
    - Eqn. $C_{T} \leqslant l \times v \times 2 \div Z_{0}$

## Bidirectional Termination
- Parallel termination at both ends.
- See **Parallel Termination**.

## Thevenin
- Pull-up and pull-down at the receiver.
- idk the benefits...

### Sources
- [(PDF) AN-903 A Comparison of Differential Termination Techniques](../assets/snla034b.pdf)
- [(PDF) Bus-Interface Devices With Output-Damping Resistors or Reduced-Drive Outputs](..\assets\scba012a.pdf)
- [How Signals Interact With Series or Parallel Termination](https://resources.pcb.cadence.com/blog/how-signals-interact-with-series-or-parallel-termination)
- [Online Transmission Line Simulation](http://helloworld922.blogspot.com/2013/04/online-transmission-line-simulation.html) (Series/Source Termination)
- [Termination](https://practicalee.com/termination/)
- [Impedance Calculator](https://www.mantaro.com/index.php/resources/impedance-calculator.htm)