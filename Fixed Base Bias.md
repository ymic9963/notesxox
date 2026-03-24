# Fixed Base Bias
In this biasing circuit the transistor has both resistors connected to $V_{CC}$, which means that the base current is constant for any values of $V_{CC}$ and therefore this biasing type is $\beta$ dependent. The input AC signal for this biasing circuit will be at the base of the transistor and the output will be at the collector pin.

This configuration is usually used when the transistor is setup to be a switch, due to its low stability and no feedback.

## Component Values

To bias a transistor in this way you may first decide on your max collector current $I_{C}$ and the output biasing point $V_{CE}$, so you can then find $R_{C}$. Using KVL,

$$
V_{CC} = I_{C}R_{C} + V_{CE}
R_{C} = \frac{V_{CC} - V_{CE}}{I_{C}}
$$

Value of the collector resistor defines the quiescent or Q-point voltage - as in the voltage when no input signal is present.

Finding $I_{C}$ will allow you to figure out what $\beta$ value you need from the transistor datasheet graphs. From these two values you then find the required base current $I_{B} = I_{C} / \beta$.

From $I_{B}$ you can then find $R_{B}$ from using KVL. 

$$
V_{CC} = I_{B}R_{B} + V_{BE}
R_{B} = \frac{V_{CC} - V_{BE}}{I_{B}}
$$

Value of the base resistor defines the quiescent or Q-point current - as in the current when no input signal is present.

### Small Signal
At this stage, when using an AC source, [[Small Signal Analysis]] needs to take place to understand what [[Coupling Capacitors]] value must be used at the input stage.

We first need to use the [[Hybrid-pi model]] to find the $r_{pi}$ value, then using that we can find the total resistance that the capacitor experiences or "looks into", $R_{T} = R_{in} + (R_{b}||r_{pi})$. This value is then used with the cut-off frequency formula to find the capacitor value.

The small signal current $i_{b}$ is limited by the input resistance $R_{in}$ and the small signal voltage $v_{be}$ is from the voltage divider formed between $R_{in}$ and $r_{pi}$.

## Simulation
Choosing $I_{C} = 10 mA$ at $V_{CE} = 4.5V$ by using $R_{C} = 450\Omega$. From the [2N2222 datasheet](https://www.onsemi.com/pdf/datasheet/p2n2222a-d.pdf), at that $I_{C}$, the $h_{FE} = 200$ therefore $I_{B} = 50 \mu A$. For $I_{B}$, $V_{BE} = 0.7V$, therefore $R_{B} = \frac{9 - 0.7}{50 \mu A} = 166 k\Omega$.

If wanting the transistor to act as a switch, a value of $R_{C} = 900 \Omega$ so that $V_{CE} = 0$. Simulating that, we see that $V_{CE} = 0.4V$ approx. which agrees with the datasheet. If the BJT was used as a switch you would decrease that $R_{B}$ to increase the base current so that it reaches the cutoff region.

If choosing $f_{c} = 2 Hz$ then using the cutoff frequency formula with an input signal with $R_{T} = 47.5k\Omega$,

$$
C = 1/2{\pi}Rf_{c}
  = 1/2{\pi}47.5 \times 1000 \times 2
  = 1.67 uF
$$

The small signal current is max $i_{b} = 4.3 \mu A$ which gets amplified by 200 to make the output current oscillate between $10.8 mA$ and $9.2 mA$. The small signal voltage is $v_{be} = v_{in} \times r_{pi} \div (r_{pi} + R_{in}) =  0.2 \times 500 \div 47.5 \times 10^{3} = 2.1 mV$ at max amplitude, this making $V_{BE} = 0.717$ vary between $0.719 V$ and $0.715 V$.

[fixed-bias.asc](assets/fixed-bias.asc)

([Source](https://www.electronics-tutorials.ws/amplifier/transistor-biasing.html))
