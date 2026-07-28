# TVS Diode
Transient Voltage Suppressor Diode. Used to protect sensitive components and designed to react to Voltage spikes (e.g. ESD) and clamp the Voltage at a set amount before going into the circuit. Should be forward biased in parallel with the circuit. [[Zener Diode]] are a type of TVS diode but do not operate the same or are used the same way.

![The clamping voltage - TVS - mcc semi - micro commercial components 800x800.webp](<assets/The clamping voltage - TVS - mcc semi - micro commercial components 800x800.webp>)

- $V_{RWM}$, The reverse working maximum voltage ($V_{RWM}$) is defined as the voltage that can be applied to a TVS diode with an assurance that the diode will not, over process or temperature, conduct significant current.
- $V_{BR}$, The breakdown voltage ($V_{BR}$) is the voltage where a TVS diode begins to conduct current, defined typically at 1 mA leakage. VBR defines the inflection point on the diode curve where the leakage begins to increase exponentially, which is typically referred as the diode ‘turning on’. 
- $V_{CLAMP}$, determines the voltage that the system will be exposed to during a surge – the lower the $V_{CLAMP}$, the less chance that the protected system will see failures due to electrical overstress (EOS). In a system, if $V_{CLAMP}$ violates the absolute maximum voltage of your input circuitry system, failures can occur even if the TVS diode is shunting current. 

- [(PDF) How to select a Surge Diode](assets/slvae37.pdf)
- [Understanding TVS Diodes](https://solutions.mccsemi.com/understanding-tvs-diodes-a-comprehensive-guide)
- [(PDF) Wurth Electronics - Over-Voltage & Digital Isolators](<assets/Over-Voltage & Digital Isolators.pdf>)

([Source](https://uk.rs-online.com/web/content/discovery/ideas-and-advice/tvs-diodes-guide))
