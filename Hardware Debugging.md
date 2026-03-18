# Hardware Debugging
Notes on testing things

## Finding a Short Circuit
A short can either be closed or open, meaning a connection is made to the components downstream, or there is no connection and now there is an open circuit.

### LDOs
Usually you would have multiple LDOs in a circuit and if one of them shorts closed, it would mean the next LDO in the chain would get the full voltage from the previous LDOs input. Remove the shorted LDO and check if the board is still shorted. If there still is a short then it might mean the next LDO in the chain is shorted as well. There is also a high chance that the components on the shorted line are destroyed, so a short should be checked between each component as well.

Use debug headers to inject a voltage to see in the line behaves normally. If resistance measurements were taken of the board when it was fully assembled and working the those can be compared to the current board's resistance measurements to see if the problem has been resolved. Remember that injected voltages can reach down the chain of regulators, so it's important to start from the lowest one and go backwards from there.
