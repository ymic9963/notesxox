# Switches
Any switches

## Terminology
- **Pole** is the number of separate circuits the switch controls.
- **Throw** is the number of output connections (or contacts) each pole has.
- **NCNO** means Normally Closed, Normally Open.
- **Shorting** switch means the contacts are momentarily connected together during switching.
- **Non-shorting** switch means the contacts don't touch during switching.

([Source](https://cantakswitch.com/rotary-switch-short-circuit-and-non-short-circuit/)) 
([Source](https://www.arrow.com/en/research-and-events/articles/understand-the-fundamentals-of-switch-poles-and-throws))

 Example types,
- **SPST** = Single Pole Single Throw, standard ON/OFF.
- **SPDT** = Single Pole Double Throw. Three terminals and input connects to one of the outputs. Usually ON/ON configurations where at least one circuit is on at a time. ON/OFF/ON configurations allow an off state where no circuit is on.
- **DPST** = Dual Pole Single Throw Essentially two SPSTs together. Usually used to turn on a LED and another HV circuit.
- **DPDT** = Dual Pole Dual Throw Each input turns on two outputs.

![what-are-poles-and-throws.jpg](assets/what-are-poles-and-throws.jpg)

## Types
- [[Relays]]
- Limit switches. Usually microswitches, but they can be any switch that detects when something has reached the limit. Hall effect switches are a good example.
- Mercury switches, used for tilt.
- [[Reed Switches]],

## Design Considerations
- For [[Relays]], a [[Flyback Diodes]] might be necessary.
- For buttons when used for a uC reset, a capacitor across the button can be connected for a debounce effect.
