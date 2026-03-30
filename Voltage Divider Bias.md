# Voltage Divider Bias
Most common transistor biasing circuit. It uses a resistor divider across two base resistors to increase stability.

## Component Values
To bias a transistor in this way you may first decide on your max collector current $I_{C}$ and the output biasing point $V_{C}$, so you can then find $R_{C}$. Using KVL,

$$
V_{CC} = I_{C}R_{C} + V_{C}
R_{C} = \frac{V_{CC} - V_{C}}}{I_{C}}
$$

Value of the collector resistor defines the quiescent or Q-point voltage - as in the voltage when no input signal is present.

The voltage at $V_{E}$ and therefore $V_{B}$ is usually decided. The current $I_{B1}$ is also decided on the required base current and how much current should not go to the base, which leaves through $R_{B2}$. Generally 10 times the required base current is chosen to flow through $R_{B1}$. From these values you can then find $R_{B1}$, $R_{B2}$, and $R_{E}$.

$$
V_{B} = V_{BE} + V_{E}
I_{B1} = I_{B} + I_{B2} = I_{B} + 10I_{B} = 11I_{B}
R_{B1} = \frac{V_{CC} - V_{B}}{I_{B1}}
R_{B2} = \frac{V_{B}}{I_{B2}}
R_{E} = \frac{V_{E}}{I_{E}} = \frac{V_{E}}{I_{C} + I_{B}}
$$

Value of the base resistors defines the quiescent or Q-point current - as in the current when no input signal is present.

### Small Signal
Similar approach is used to the other bias circuits for figuring out what capacitor to use in the input stage. The emitter resistor affects the input impedance such that $R_{T} = R_{in} + (R_{B1 + C}||R_{B2}||(r_{pi} + \beta(r_{e} + R_{E})))$. See the [[Hybrid-pi model]] and [[Transport model]] for more info on this equation.

## Simulation
Similar approach to the other bias circuits (I got tired of repeating the same things).

[voltage-divider-bias.asc](assets/voltage-divider-bias.asc)

([Source](https://www.electronics-tutorials.ws/amplifier/transistor-biasing.html))
