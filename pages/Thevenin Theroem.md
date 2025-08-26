# Thevenin Theorem

Used to simplify a linear circuit (no semiconductors) to its Thevenin equivalent circuit to make it easier to evaluate the changes in the load. Can be thought of the circuit from the perspective of the load.

- Steps,
	- 1 - Remove the load and replace it with an open circuit.
	- 2 - Calculate the Thevenin voltage which is the voltage across the open circuit.
	- 3 - Replace the voltage sources with short circuits, and current sources with open circuits.
	- 4 - Calculate the Thevenin resistance which is the total resistance between the open circuit points after all sources have been removed.
	- 5 - Draw the Thevenin equivalent circuit with the load.

Example image,
![7yu46.png](../assets/7yu46_1745513694250_0.png)

### Sources,
- [Electronics StackExchange](https://electronics.stackexchange.com/questions/707073/bjt-four-resistor-bias-circuit-analysis-parallel-resistors)
- [How to Use Thevenin’s Theorem](https://www.allaboutcircuits.com/textbook/direct-current/chpt-10/thevenins-theorem/)