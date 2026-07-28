# Batteries
Battery chargers or BMSs are needed so that batteries are used safely and predictably, i.e. to prevent overcharging. A typical chip to charge a Li-Ion via USB is the TP4056.

Popular connectors is the XT60 or XT30 by AMASS for multiple cell batteries.

The role of a Battery Monitoring (or Management) System [[BMS]] is to protect the battery.

## Types
- Lead-Acid (PB). Used in engines.
- Lithium-ion (Li-ion) battery. Most commonly 3.7V per cell, but depends on chemistry. Used in most consumer electronics devices. A [[BMS]] is critical for when using Li-ion so that it can protect from overcharging, excessive discharging, temperature monitoring and more ([The Battery Tips][])
- Nickel
- Sodium

[(PDF) Common and Alternative Battery Chemistries](assets/BCI-Common-and-Alternative-Battery-Chemistries_2.18.25.pdf)

## Terminology
- 1 cell of a battery is 1S and multiple in series are 2S, 3S, etc.
- **C Rating** normalises the discharge current against battery capacity. It is defined by the rate of time it takes to charge or discharge, e.g. A 10 Ah battery rated at 1C will be able to provide 10 A for 1 hour. Same battery with 2C rating will be able to provide 5 A for 30 minutes. Time per C rating $t = 60 / C$  in minutes. Max amps per C rating = $Ah / C$.
- **SoC** is the State Of Charge and reflects the current charge stored in the battery. Expressed with percentages i.e. 0% is empty, 100% is full.
- **DoD** is the Depth Of Discharge and reflects the percentage of the battery discharged relative to the capacity of the battery. Expressed in Amp hours (Ah) or percentages i.e. 0% is full and 100% is empty.
- **Cycle life** is the number of charge/discharge cycles the battery can sustain. There is a correlation between the DoD and the cycle life where the the higher the DoD percentage, the less the cycles.
- **Voltage sag** is an effect of the battery chemistry where the voltage drops temporarily during high demand.

## DIY
You can buy the 18650 batteries on their own in bulk and then buy either Power Bank containers or Storage Boxes that come with the nickel for connecting them, as well as a BMS. You can also buy the BMS separately. If welding you should use a battery spot welder which instantly welds the nickler onto the battery, preventing high temperature from making the battery explode. You can even combine them with [[Solar Panels]] to charge them.

- [What is Depth of Discharge and why is it so important?](https://federalbatteries.com.au/news/what-depth-discharge-and-why-it-so-important)
- [What Is A Battery C Rating](https://www.power-sonic.com/blog/what-is-a-battery-c-rating/)
- [(PDF) A Guide to Understanding Battery Specifications](assets/summary_battery_specifications.pdf)

[The Battery Tips]: https://thebatterytips.com/battery-specifications/do-i-need-a-bms-for-lithium-ion-battery/

