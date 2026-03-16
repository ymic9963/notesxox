# Crystal Oscillators
Send clock signals. Place as close to pins as possible.

[(PDF) Pierce Gate Introduction](assets/pierce-gateintroduction.pdf) - Ignore $C_{in}$ and $C_{out}$ for simplicity.

## How to choose
- Usually choose the most common on Mouser or other suppliers
    - Choose the desired frequency
    - Choose the $C_{L}$ with the most results

## C1 & C2
$C_{1}$ and $C_{2}$ are in series with the crystal. They are used to provide the required phase lag/shift to satisfy the [Barkhausen criteria for sustaining oscillation](https://en.wikipedia.org/wiki/Barkhausen_stability_criterion).

Choose them by using the forumla,
$
C_{L} = \frac{C_{1} \cdot {C_{2}}}{C_{1}+{C_{2}}}  =\frac{C}{2} + [2 \sim 3 pF] (PCB trace capacitance),
$

Therefore, $$C =  2(C_{L} - [2 \sim 3 pF])$$, and usually the same value for both.

## Rs
Series resistance can be important to limit the current to the oscillator/crystal. Usually it is not needed for **external crystals** but may be needed for **external oscillators**. Important to check the IC datasheet for what might be needed.

To calculate this value, it should be treated as an [[RC Circuits]].


