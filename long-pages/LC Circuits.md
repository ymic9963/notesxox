# LC Circuits
- Also called a resonant circuit, tank circuit, or tuned circuit.
- A condition of resonance will happen when $X_{L}$ and $X_C$ are equal to each other.
- Equating $X_{L}$ and $X_{C}$ gives the resonant frequency $f_{0} = \frac{1}{2 \pi \sqrt{LC}}$.
	- At $\omega_{0}$, $X_{L0} = X_{C0} = \sqrt{\frac{L}{C}}$.
- Observed in [[Signal Ringing]].

## How
- Capacitor discharges and drives inductor.
- Inductor builds up its magnetic field and voltage due to current change.
- Induced voltage of opposite polarity causes a current to recharge the capacitor in the opposite polarity comparison to the start.
- Charge flows back and forth between capacitor and inductor.
- Oscillations occur and die out due to the internal resistances in the components.
- Known mathematically as a harmonic oscillator, or a pendulum.
- If the frequency of the applied current is the circuit's $f_{0}$, resonance will occur and a small driving current can cause large A and V.

## Series
- Max current at resonance.
- For $f < f_{0}$, $X_{L} \ll X_{C}$.
- For $f > f_{0}$, $X_{L} \gg X_{C}$.
- When connected in series with a load it is a band-pass filter.

## Parallel
- Min current at resonance.
- Parallel LC circuit connected to a load,
    - in series will be a band-stop.
    - in parallel will be a band-pass.

## Applications
- Radio receivers.
- Oscillators.
- Bandpass filters.
- Notch filters.

- [Tank Circuits: The Operation and Application of an LC Circuit](https://www.digikey.com/en/maker/tutorials/2025/tank-circuits-the-operation-and-application-of-an-lc-circuit)
- [LC circuit](https://en.wikipedia.org/wiki/LC_circuit)
- [Simple Parallel (Tank Circuit) Resonance](https://www.allaboutcircuits.com/textbook/alternating-current/chpt-6/parallel-tank-circuit-resonance/)