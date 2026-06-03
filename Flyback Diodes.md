# Flyback Diodes

A **flyback diode** (or a **freewheel diode**) is a diode connected across an [[Inductors]] or a [[MOSFETs]] switch (in [[DCDC Regulators]]) or [[Relays]] to eliminate the sudden voltage spikes across an inductive load when its supply is suddenly interrupted.

  ![Flyback_Diode.svg.png](assets/Flyback_Diode.svg_1742579859587_0.png)

On state,
- Inductor magnetic field builds up and current flows through the circuit.
- Rate of increase is limited to a value of $V = L \frac{di}{dt}$.
- As the current rises and reaches a steady state, more voltage is dropped across the resistor than the inductor with a current value of $I = V / R$.

Off state,
- Switch is opened and inductor polarity suddenly switches to possibly many times higher than the source.
- Current flows through the diode, creating a loop with the inductor until the system subsides.
- If no diode, there could be possible arcing on the switch, damaging it because of the high $\frac{di}{dt}$.

Can be considered a snubber like an [[RC Snubber]] is.

[Flyback diode](https://en.wikipedia.org/wiki/Flyback_diode)
