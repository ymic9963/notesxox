# Smoothing Capacitor
Usually after the [[Rectifier]], a capacitor is used to minimise the voltage ripple at the output. 

[rectifier.asc](assets/rectifier.asc)

The equation for it is derived below. It is an approximation.
$$
C = Q / V = I \times t / V
C = I / (f_{ripple} \times V_{pp})
$$

It can also be derived from the $I = C dv/dt$ equation where $ dt = \Delta t = 1 / f_{ripple}$ and $dv = \Delta V = V_{pp}$. The value of $f_{ripple}$ is the AC frequency in the half bridge configuration, and it is double in the case of the full bridge.

[Electronics Notes.com](https://www.electronics-notes.com/articles/analogue_circuits/power-supply-electronics/capacitor-smoothing-circuits.php)
[ESE Question](https://electronics.stackexchange.com/questions/73863/cap-value-for-full-wave-rectifier-circuit)
[ESE Question](https://electronics.stackexchange.com/questions/751959/full-bridge-rectifier-smoothing-capacitor)


