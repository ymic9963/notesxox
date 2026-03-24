# Collector Feedback Bias
Another beta-dependent biasing method however, the base resistor is connected to the collector resistor instead, and not directly to the supply.

This has the effect of changing the base current if the collector current changes, because of the increased voltage drop across $R_{C}$, and therefore across $R_{B}$. In the fixed base bias configuration, it would stay the same regardless of collector current changes. For this reason, more stability is achieved with the collector feedback implementation.

## Component Values
To bias a transistor in this way you may first decide on your max collector current $I_{C}$ and the output biasing point $V_{CE}$, so you can then find $R_{C}$. Using KVL,

$$
V_{CC} = (I_{C} + I_{B})R_{C} + V_{CE}
R_{C} = \frac{V_{CC} - V_{CE}}{I_{C} + I_{B}}
$$

The base current in this case can be negligible because it is very small in comparison to the collector current. 

Value of the collector resistor defines the quiescent or Q-point voltage - as in the voltage when no input signal is present.

Finding $I_{C}$ will allow you to figure out what $\beta$ value you need from the transistor datasheet graphs. From these two values you then find the required base current $I_{B} = I_{C} / \beta$.

From $I_{B}$ you can then find $R_{B}$ from using KVL. 

$$
R_{B} = \frac{V_{CE} - V_{BE}}{I_{B}}
$$

Value of the base resistor defines the quiescent or Q-point current - as in the current when no input signal is present.

### Small Signal
At this stage, when using an AC source, [[Small Signal Analysis]] needs to take place to understand what [[Coupling Capacitors]] value must be used at the input stage.

We first need to use the [[Hybrid-pi model]] to find the $r_{pi}$ value, then using that we can find the total resistance that the capacitor experiences or "looks into", $R_{T} = R_{in} + (R_{b}||r_{pi})$. This value is then used with the cut-off frequency formula to find the capacitor value.

The small signal current $i_{b}$ is limited by the input resistance $R_{in}$ and the small signal voltage $v_{be}$ is from the voltage divider formed between $R_{in}$ and $r_{pi}$.

## Simulation
Choosing $I_{C} = 10 mA$ at $V_{CE} = 4.5V$ by using $R_{C} = 450\Omega$. From the [2N2222 datasheet](https://www.onsemi.com/pdf/datasheet/p2n2222a-d.pdf), at that $I_{C}$, the $h_{FE} = 200$ therefore $I_{B} = 50 \mu A$. For $I_{B}$, $V_{BE} = 0.7V$, therefore $R_{B} = \frac{4.5 - 0.7}{50 \mu A} = 76 k\Omega$.

If choosing $f_{c} = 2 Hz$ then using the cutoff frequency formula with an input signal with $R_{T} = 47.5k\Omega$,

$$
C = 1/2{\pi}Rf_{c}
  = 1/2{\pi}47.5 \times 1000 \times 2
  = 1.67 uF
$$

Simulating both fixed base and collector feedback configurations, you can see how the collector feedback remains stable for longer. This was simulated using a value of $Rload = R = 1k / time / 100$.

Another simulation that would simulate the stability more correctly would be to vary the beta value. That can be done with these two lines to create a new transistor model and to step the beta value,
```
.model m2N2222 AKO: 2N2222 (Bf = {beta} )
.step param beta list 200 150 100
```

[collector-feedback-bias.asc](assets/collector-feedback-bias.asc)

([Source](https://www.electronics-tutorials.ws/amplifier/transistor-biasing.html))

