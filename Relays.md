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
A [[Flyback Diodes]] might is necessary on the coil side due to the very high di/dt when you power off the relay. 

Good practice is to also use a [[Zener Diodes]] in series with the Flyback to clamp that voltage and to allow the coil to discharge faster. This is because $V = L di/dt$, therefore a higher voltage means a higher current rate of change for the same inductor. Can also be thought as higher voltage means more energy dissipated. The switch to turn on the relay in this case needs to be rated for the Zener voltage + Diode + Safety margin.

([Electronics SE](https://electronics.stackexchange.com/a/763267/278524))
([Electronics SE](https://electronics.stackexchange.com/questions/171974/can-a-zener-diode-that-protects-a-switch-against-inductance-when-the-switch-open))
[(PDF) The application of relay coil suppression with DC relays](assets/ENG_CS_13C3311_AppNote_0513_Application_of_Coil_Suppression_with_DC_relays_13c3311.pdf) - Table at the end shows different types of suppression
