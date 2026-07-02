# Transformers
![Transformer3d_col3.svg.png](assets/\Transformer3d_col3.svg.png)
A passive component that by having a varying current in one of its coils, produces magnetic flux in its core, which induces a varying EMF on any other coil wounded on the core. The coils are typically called primary and secondary.

## Equations
Faraday's law of induction,$$V_{P} = -N_{P} \frac{d\Phi}{dt}, V_{S} = -N_{S} \frac{d\Phi}{dt}$$
are then equated to get the turns ratio ($a$) equations, $$a = \frac{V_{P}}{V_{S}} = \frac{N_{P}}{N_{S}}$$
which when $a > 1$ it is for a step-down transformer and when it is $a < 1$ it is for a step-up transoformer. There's some more equations on the wikipedia article which I don't really understand yet.

## Three-Phase Transformers
Can be either in Delta or Wye (Y) configuration. Delta has no Neutral line, therefore it is only for 3-phase loads. Y configuration has a neutral line (4 wires total) and it what gets used in plugs when the transformer is used for stepping down voltages for household use. Usually for household use the primary would be a Delta configuration, and the secondary would be a Y configuration. 

## Current Transformer
Current Transformer (CT) is a type of instrument transformer used to convert a primary current into a secondary current through a magnetic medium. Its secondary winding then provides a much reduced current which can be used for detecting overcurrent, undercurrent, peak current, or average current conditions.

They are used in current clamps.

([Electronics Tutorials](https://www.electronics-tutorials.ws/transformer/current-transformer.html))

## Uses
- Step-up or step-down transformers are used to change AC voltage levels.
- Can be used for [[Digital Isolators]].
([Source](https://en.wikipedia.org/wiki/Transformer))

## Transformers vs. Coupled Inductors
[ESE Question](https://electronics.stackexchange.com/questions/96648/what-is-the-difference-between-a-transformer-and-a-coupled-inductor)

[(Video) How Power Transformers work ? | Epic 3D Animation](https://youtu.be/96Vekm8Ws4U)
