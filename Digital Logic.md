# Digital Logic
OR, AND, NOR, NAND, XOR, XNOR gates, comparators, etc.

Most often NAND Logic is used because NAND (and NOR) gates can make the rest of the gates. 

Usual steps is to create a truth table first with the required inputs and outputs, the create a [Karnaugh Map](https://www.geeksforgeeks.org/introduction-of-k-map-karnaugh-map/). Using the Sum Of Products (SOP), create the equation, then use [DeMorgan's Theorem](https://www.electronics-tutorials.ws/boolean/demorgan.html) (double invert) to make the equation only use NAND gates.
