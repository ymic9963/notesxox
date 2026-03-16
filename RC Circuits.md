# RC Circuits
- Time constant T or $\tau = RC$, is  the time delay which represents the time response of the circuit when an input step signal is applied at the input.
- Cutoff freq. equation, $f_{c} = \frac{1}{2 \pi RC}$.

![rc-rc1.webp](assets/rc-rc1_1733158661934_0.webp "rc-rc1.webp")

## Charging
- Capacitor voltage, $V_{C} = V_{S} (1 - e^{-t/RC})$.
    - Variable $t = $ the time input of the equation, i.e. 0.5T, 2T, etc.
- 1T is the $0.63V_{s}$ voltage point or when the capacitor charges up to 63%.
- 4T point is called the Transient Period.
- 5T the capacitor is said to be fully charged.
    - Also called the Steady State Period.

([Source](https://www.electronics-tutorials.ws/rc/rc_1.html))

## Discharging
- Capacitor voltage, $V_{C} = V_{S} \times e^{-t/RC}$.
- At 1T the capacitor has dropped 63% of its initial value, meaning it has 37% of its final value.
([Source](https://www.electronics-tutorials.ws/rc/rc_2.html))

## Waveforms
- 5T Square Wave,
    - Charges at 5T and discharges up until 10T
- 8T Square Wave,
    - Stays charged for longer
- 4T Square Wave
    - Does not charge fully,
    - Looks more like a triangle.

([Source](https://www.electronics-tutorials.ws/rc/rc_3.html))

## RC Integrator
- Integrator is a type of Low Pass filter.
- First $R$ and then $C$, where the output is across $C$.
- Example input is square wave which gives you a triangular output.
- Higher the frequency, the lower the output amplitude (due to Cap. Reactance).
- The period T of the input sq. wave, has to be T << RC, because for a good triangle wave at the output, the capacitor shouldn't fully charge or discharge.
- Equation, $V_{out} = \frac {1}{RC} \times \int_{0}^{t}V_{in}dt$.
- Can have two integrator circuits connected to each other to go from square -> triangle -> sine.
([Source](https://www.electronics-tutorials.ws/rc/rc-integrator.html))

## RC Differentiator
- Differentiator is a type of High Pass filter.
- First $C$ and then $R$, where the output is across $R$.
- Example input is square wave into spikes at the output.
- Output $V$ is highest at discharged state, and slowly goes down.
- When capacitor is fully charged, output V is 0.
- Shape of output waveform depends on ratio of pulse width to the RC time constant.
    - For the spike to discharge to 37%, the on-pulse period must be equal to RC.
    - e.g. RC = 10ms, C = 1uF and R = 10kOhm.
- Equation, $V_{out}=RC \frac{dV_{in}}{dt}$.
([Source](https://www.electronics-tutorials.ws/rc/rc-differentiator.html))

## Sine Wave Input
- Inputting a sine wave, the resultant output will only have its amplitude affected.
- Low Pass and High Pass filters.
    - Low Pass attenuates high-freq. signals to almost 0, and passes low-freq.
    - High Pass attenuates low-freq. signals to almost 0, and passes high-freq.
- 3dB point is used to define the filter bandwidth.
- Loss of 3dB corresponds to $0.707V_{in}$ or 70.7% of the input.
- Cutoff freq. equation, $f_{c} = \frac{1}{2 \pi RC}$.
