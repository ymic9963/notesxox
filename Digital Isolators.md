# Digital Isolators
Devices using **galvanic isolation** to isolate the electrical circuit to prevent current flow, but information can still be transmitted. 

## Uses
- When two or more electric circuits must communicate, but their grounds may be at different potentials. This breaks ground loops by preventing unwanted current from flowing between two devices.
- For safety, preventing accidental electric shocks.

## Types

### Transformers
- [[Transformers]] are the most common means of galvanic isolation.
- Used in Ethernet cables.
- Couple via magnetic flux.

### Optoisolator
- Also called [[Optocoupler]].
- Transmit information via modulating light.
- Limited in power capacity.
- Used to transfer high speed data signals.
- Inside an opto-coupler,

 ![Optoisolator_topologies_both.svg.png](assets/Optoisolator_topologies_both.svg_1722244798355_0.png)

### Hall effect
- [[Inductors]] are used to transfer information across a small gap magnetically
- Do not contain a light source with a finite life, and in contrast to a transformer based approach they do not require DC balancing.

[Galvanic Isolation](https://en.wikipedia.org/wiki/Galvanic_isolation)
[(PDF) Considerations for Selecting Digital Isolators](assets/slla426.pdf)
[(PDF) Wurth Electronics - Over-Voltage & Digital Isolators](<assets/Over-Voltage & Digital Isolators.pdf>)
