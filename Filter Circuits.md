# Filter Circuits
Notes on the different configurations for filter circuits.

## Definitions
Cut off frequency is the point where $P_{out}$ is half of $P_{in}$, therefore $\frac{P_{o}}{P_{i}} = \frac{1}{2}$. This therefore defines the $-3 dB$ point to be the half power point since $dB = 10 \log{\frac{P_{o}}{P_{i}}} = -3 dB$. This then defines the cutoff frequency as the frequency where this occurs.

For voltages, power depends on voltage squared, therefore the point where the voltage is halved is
$$
\frac{V_{o}^{2}/R}{V_{i}^{2}/R} = \frac{1}{2}
\frac{V_{o}^{2}}{V_{i}^{2}} = \frac{1}{2}
\frac{V_{o}}{V_{i}} = \frac{1}{\sqrt{2}} = 0.707
$$

the above is also proven from the following,
$$
dB  = 10 \log{\frac{V_{o}^{2}}{V_{i}^{2}}}
    = 20 \log{\frac{V_{o}}{V_{i}}}
    = 20 \log{\frac{1}{\sqrt{2}}}
    = - 3 dB
$$

## Low Pass Filter

### RC Circuit
The RC circuit is a common analogue low pass filter. Its cutoff frequency of $-3 dB$ point is when $R = X_{C}$. It can be treated as a voltage devider where,
$$
V_{out} = V_{in} \times \frac{X_{C}}{\sqrt{R^{2} + X_{C}^{2}}}
$$
when $V_{o} / V_{i} = 1 / \sqrt{2}$, it is when $R = X_{C}$.

For the cutoff frequency ($f_{c}$) formula, it is derived from that equality.

$$
R = X_{C}
R = 1 / 2{\pi}fC
f = 1 / 2{\pi}RC = f_{c}
$$

## See more
[[Mains Filter]]
[[RC Circuits]]
[[RL Circuits]]
[[RLC Circuits]]
[[LC Circuits]]
