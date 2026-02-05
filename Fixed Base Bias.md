# Fixed Base Bias
In this biasing circuit the transistor has both resistors connected to $V_{CC}$, which means that the base current is constant and therefore this biasing type is $\beta$ dependent. The input AC signal for this biasing circuit will be at the base of the transistor and the output will be at the collector pin.

(insert picture)

## Component Values

To bias a transistor in this way you may first decide on your max collector current $I_{C}$ so you can then find $R_{C}$. Using KVL,
$$
V_{CC} = I_{C}R_{C} + V_{CE}
R_{C} = \frac{V_{CC} - V_{CE}}{I_{C}}
$$

The value of $V_{CE}$ can be found from the transistor datasheets but it will be roughly 0 and can be considered negligible.

Finding $I_{C}$ will allow you to figure out what $\beta$ value you need from the transistor datasheet graphs. From these two values you then find the required base current $I_{B} = I_{C} / \beta$.

From $I_{B}$ you can then find $R_{B}$ from using KVL. 
$$
V_{CC} = I_{B}R_{B} + V_{BE}
R_{B} = \frac{V_{CC} - V_{BE}}{I_{B}}
$$

(this below may not be valid as I need to familiarise myself with small signal analysis of a BJT)

At the input stage, the [[Coupling Capacitors]] should be chosen for a specific cutoff frequency. If choosing $f_{c} = 2 Hz$ then using the cutoff frequency formula with an input signal with $R_{in} = 47k\Omega$,
$$
C = 1/2{\pi}Rf_{c}
  = 1/2{\pi}47 \times 1000 \times 2
  = 1.69 uF
$$

## Simulation
Choosing $I_{C} = 10 mA$ by using $R_{C} = 900\Omega$. From the [2N2222 datasheet](https://www.onsemi.com/pdf/datasheet/p2n2222a-d.pdf), at that $I_{C}$, the $h_{FE} = 200$ therefore $I_{B} = 0.05 mA$. For $I_{B}$, $V_{BE} = 0.7V$, therefore $R_{B} = \frac{9 - 0.4}{0.05mA} = 172 k\Omega$.

Simulating that, we see that $V_{CE} = 0.4V$ approx. which agrees with the datasheet. If the BJT was used as a switch you would decrease that resistor to increase the base current so that it reaches the cutoff region.

[fixed-bias.asc](assets/fixed-bias.asc)

([Source](https://www.electronics-tutorials.ws/amplifier/transistor-biasing.html))
