# Emitter Feedback Bias
Also called self-emitter biasing. A resistor is added to the emitter which provides further stability. The voltage across the emitter resistor affects the voltage at the base, and therefore the current flowing through the collector-base resistor. If more current flows through the collector and then the emitter, the new higher voltage would provide more stability.

## Component Values
To bias a transistor in this way you may first decide on your max collector current $I_{C}$ and the output biasing point $V_{CE}$, so you can then find $R_{C}$. Using KVL,

$$
V_{CC} = (I_{C} + I_{B1})R_{C} + V_{C}
R_{C} = \frac{V_{CC} - V_{C}}}{I_{C} + I_{B1}}
$$

In this configuration $I_{B1}$ is said to usually be set at 1/10 of the collector current.

Value of the collector resistor defines the quiescent or Q-point voltage - as in the voltage when no input signal is present.

Finding $I_{C}$ will allow you to figure out what $\beta$ value you need from the transistor datasheet graphs. From these two values you then find the required base current $I_{B} = I_{C} / \beta$.

The emitter resistor $R_{E}$ is valued to have (generally) $V_{E} = 0.1 \times V_{CC}$, and $I_{E} = I_{C} + I_{B}$.

From $I_{B1}$ you can then find $R_{B1}$ and $R_{B2}$ from using KVL.

$$
R_{B1} = \frac{V_{C} - V_{BE} - V_{E}}{I_{B1}}
I_{B2} = I_{B1} - I_{B}
R_{B2} = \frac{V_{B}}{I_{B2}} = \frac{V_{BE} + V_{E}}{I_{B1} - I_{B}}
$$

Value of the base resistors defines the quiescent or Q-point current - as in the current when no input signal is present.

### Small Signal
Similar approach is used to the other bias circuits for figuring out what capacitor to use in the input stage. The emitter resistor affects the input impedance such that $R_{T} = R_{in} + (R_{B1 + C}||R_{B2}||(r_{pi} + \beta(r_{e} + R_{E})))$. See the [[Hybrid-pi model]] and [[Transport model]] for more info on this equation.

## Simulation
Similar approach to the other bias circuits (I got tired of repeating the same things).

[emitter-feedback-bias.asc](assets/emitter-feedback-bias.asc)

([Source](https://www.electronics-tutorials.ws/amplifier/transistor-biasing.html))
