# Relays
Electromechanical switch.

## Configurations
- Form A = Normally Open
- Form B = Normally Closed
- Form C = 1 Normally Open and 1 Normally Closed circuit (NONC)
 
Picure below for contacts in their off-state,

![relays-default.png](assets/relays-default.png)

([Source](https://forum.digikey.com/t/understanding-form-a-form-b-form-c-contact-configuration/811))

## Temrinology
- **Pickup voltage** = The minimum amount of relay coil voltage necessary to energize or operate the relay.
- **Pickup current** = The minimum amount of relay coil current necessary to energize or operate the relay.
- **Holding current** = The minimum amount of current required to keep a relay energized or operating. Note (The holding current is less than the pickup current.)
- **Dropout voltage** = The maximum relay coil voltage at which the relay is no longer energized.
- **Contact voltage rating** = The maximum voltage the relay contacts can switch safely.
- **Contact current rating** = The maximum current the relay contacts can switch safely.
- **Contact voltage drop** = The voltage drop across the closed contacts of a relay when operating.
- **Insulation resistance** = The resistance measured across the relay contacts in the open position.

([Source](https://forum.digikey.com/t/relay-terminology/799))

## Design Considerations
- A [[Flyback Diodes]] might is necessary on the coil side due to the very high di/dt when you power off the relay. 
- Good practice is to also use a Zener in series with the Flyback to clamp that voltage and to allow the coil to discharge faster ([Electronics SE](https://electronics.stackexchange.com/a/763267/278524))
