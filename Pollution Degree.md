# Pollution Degree

A pullution degree describes how contaminated the environment is around the electronics, which in turn determines the required creepage and clearance to prevent insulation failure.

The definition for this is found in the standard below in page 75,

[(PDF) IEC 62368-1](<assets/IEC 62368-1.pdf>)

and on page 93, is the clearance and creepage table for the different material classes, which are defined in page 92.

The different material groups are somewhat explained in this [(PDF) Demystifying Clearance and Creepage Distance for High-Voltage End Equipment](<assets/slup419.pdf>) but they are hard to find exactly what they are. IC packages are ususally group I and the PCB FR4 material is usually IIIa.

Looking at [(PDF) TI - Demystifying Clearance and Creepage Distance for High-Voltage End Equipment](assets/TI_Creepage-and-clearance.pdf) on page 11, it shows the recommended slot width.

Here is also a more generic version of the IEC document above, but they seem to be similar [(PDF) IEC 60664-1](assets/IEC_60664-1_2018-draft.pdf).

## Example of a PD3 Environment
A factory floor or workshop where air contains,
* Conductive dust (e.g., carbon dust, metal particles)
* Deposits of pollutants that can absorb moisture
* Occasional condensation
* High humidity and temperature variations
* Machinery oil mist or chemical vapors

Other PD3 examples:
* Food-processing plants
* Agricultural facilities (barns, grain processing, fertilizer handling)
* Heavy manufacturing plants
* Outdoor enclosures **without environmental protection**

## Applications
Pollution degrees only apply to the point of insulation. If a manufacturer provides an enclosure that adheres to the IP54/IP55 etc. standards, then the pollution degree can drop to PD1.

For example, if the PCB is sealed within an IP65 enclosure, then the internal electronics will see a specific PD environment, and therefore the creepage should be adjusted accordingly.

