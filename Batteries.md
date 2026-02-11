# Batteries
Battery chargers or BMSs are needed so that batteries are used safely and predictably, i.e. to prevent overcharging. A typical chip to charge a Li-Ion via USB is the [TP4056](https://datasheet.lcsc.com/lcsc/1809261820_TOPPOWER-Nanjing-Extension-Microelectronics-TP4056-42-ESOP8_C16581.pdf).

## Terminology
- 1 cell of a battery is 1S and is 4V, e.g. 3S is 12V.
- **C Rating** normalises the discharge current against battery capacity.
	- Defined by the rate of time it takes to charge or discharge, e.g. A 10 Ah battery rated at 1C will be able to provide 10 A for 1 hour. Same battery with 2C rating will be able to provide 5 A for 30 minutes.
	- Time per C rating $t = 60 / C$ [minutes].
	- Max amps per C rating = $Ah / C$.
- **SoC** is the State Of Charge and reflects the current charge stored in the battery.
	- Expressed with percentages i.e. 0% is empty, 100% is full.
- **DoD** is the Depth Of Discharge and reflects the percentage of the battery discharged relative to the capacity of the battery.
	- Expressed in Amp hours [Ah] or percentages i.e. 0% is full and 100% is empty.
- **Cycle life** is the number of charge/discharge cycles the battery can sustain.
	- There is a correlation between the DoD and the cycle life where the the higher the DoD percentage, the less the cycles.
- Popular connectors is the XT60 or XT30 by AMASS for multiple cell batteries.
- The role of a Battery Monitoring (or Management) System [[BMS]] is to protect the battery.
- **Voltage sag** is an effect of the battery chemistry where the voltage drops temporarily during high demand.

- [What is Depth of Discharge and why is it so important?](https://federalbatteries.com.au/news/what-depth-discharge-and-why-it-so-important)
- [What Is A Battery C Rating](https://www.power-sonic.com/blog/what-is-a-battery-c-rating/)
- [(PDF) A Guide to Understanding Battery Specifications](assets/summary_battery_specifications.pdf)

## DIY
You can buy the 18650 batteries on their own in bulk and then buy either Power Bank containers or Storage Boxes that come with the nickel for connecting them, as well as a BMS. You can also buy the BMS separately. If welding you should use a battery spot welder which instantly welds the nickler onto the battery, preventing high temperature from making the battery explode. You can even combine them with [[Solar Panels]] to charge them.
