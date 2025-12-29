Notes related to testing hardware.

## General
- Take the necessary ESD precautions (i.e. antistatic mat, wrist strap, etc.) 
- Check if all necessary components are soldered.
- Check first if polarised components are correctly soldered.
- Check resistances,
    - This can be between different nets to ensure no shorts,
    - or to check if resistance values are correct.
- Check diode orientations.
- Slowly ramp up voltage at a logical current limit to see if components power on correctly.
    - Important with regulators.
- Test current draws after all voltages are correct.
- Important to note the current draw when nothing is running/connected so that when the next board is being switched on you know what to expect.
    - After this is done, then you connect an actual load and do functional tests.
- Be as quantitative as possible and not qualitative when doing developmental testing.
- If doing HV tests (i.e. mains voltage), the board should be on an insulator like a piece of cardboard to minimise the risk of the antistatic mat being connected to live or earth from the board. 

## PCB Design
- Make sure to add test points to probe if necessary.
- Add 0R resistors so that components can be replaced or reconfigured.
- Add headers near regulator/power outputs to test current draws.

### Bed Of Nails
- [Reddit](https://www.reddit.com/r/embedded/comments/189ay35/what_exactly_do_you_test_with_a_bed_of_nails_test/)
