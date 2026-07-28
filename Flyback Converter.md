# Flyback
Exact same as Buck-Boost converter but with a transformer, with the secondary winding out of phase with the first. The transformer creates isolation and can have multiple secondary coils to have multiple outputs. Large voltage ratios are also possible.

![Flyback_conventions.svg.png](assets/Flyback_conventions.svg_1720608463215_0.png)

Equations:
$$
\frac{V_{out}}{V_{in}}
= \frac{T_{on}}{T_{off}} \cdot \frac{N_{2}}{N_{1}}
=  \frac{D}{1 - D} \cdot \frac{N_{2}}{N_{1}}
$$
