# Hybrid-pi model
Also called the $\pi$-model Used for analysing small signal behaviour of transistors.

![H_pi_model.svg.png](assets/H_pi_model.svg.png)
Image above is a simplified low-frequency model. The resistor $r_{o}$ is sometimes ommited from the model.

The value for $r_{pi}$ is $r_{pi} = \frac{\beta}{g_{m}}$ where $g_{m} = \frac{I_{C}}{V_{T}}$. Value $I_{C}$ is the collector bias current and $V_{T}$ is the thermal volage defined as $V_{T} = \frac{kT}{e}$. The value $k$ is the Boltzmann constant $1.380649 \times 10^{−23} J/K$ (Joules per Kelvin), value $e$ is the charge of an electron $1.602176634 \times 10^{−19}$, and $T$ is the temperature in Kelvin. In room temperature $V_{T} = 25 mV$ is usually assumed.

Therefore, from above, another equation for $r_{pi} = \frac{V_{T}}{I_{B}}$ where $I_{B}$ is the base bias current.

## More Reading
[(PDF) The Hybrid Pi and T Models lecture](<assets/The Hybrid Pi and T Models lecture.pdf>)
[(Wikipedia) Hybrid-Pi model](https://en.wikipedia.org/wiki/Hybrid-pi_model)
[BJTs after Biasing: Analyzing BJTs with a Small-Signal Model](https://www.allaboutcircuits.com/technical-articles/bjts-after-biasing-the-small-signal-model/)
