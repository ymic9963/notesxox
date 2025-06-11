Can either be relays or regular switches.

## Terminology
- **Pole** = Number of separate circuits the switch controls.
- **Throw** = Number of output connections each pole has.
- Examples types,
    - **SPST** = Single Pole Single Throw
        - Standard ON/OFF.
    - **SPDT** = Single Pole Double Throw
        - Three terminals and input connects to one of the outputs.
        - Usually ON/ON configurations where at least one circuit is on at a time.
        - ON/OFF/ON configurations allow an off state where no circuit is on.
    - **DPST** = Dual Pole Single Throw
        - Essentially two SPSTs together.
        - Usually used to turn on a LED and another HV circuit.
    - **DPDT** = Dual Pole Dual Throw
        - Each input turns on two outputs.
- **NCNO** = Normally Open Normally Closed.
([Source](https://www.arrow.com/en/research-and-events/articles/understand-the-fundamentals-of-switch-poles-and-throws))

## Types
- Limit switches,
    - Usually microswitches but they can be any switch that detects when something has reached the limit.
    - Hall effect switches are a good example.
- Mercury switches,
    - Used for tilt.
- Reed switches,
    - Use magnetic fields to turn on/off.
    - [More info](https://uk.rs-online.com/web/content/discovery/ideas-and-advice/reed-switches-guide).

## Design Considerations
- For relays, a [[Flyback Diode]] might be necessary.
- For buttons when used for a uC reset, a capactor across the button can be connected for a debounce effect.