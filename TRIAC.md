# TRIAC
Stands for "triode for alternating current". It is two [[Thyristor]] in anti-parallel. Three-terminal device with Main Terminals 1 & 2 (MT1 & MT2) as well as a Gate (G) terminal. In most applications the G terminal is associated with MT2.

![10_TRIACs_Illustration_Guides_Assets.webp](assets/10_TRIACs_Illustration_Guides_Assets.webp)

Important parameters are,
- $V_{DRM/RRM}$ :: Max peak voltage allowed across the device
- $I_{T}$ :: Max current through device; can be RMS or average
- $I_{GT}$ :: Gate trigger current
- $V_{GT}$ :: Gate trigger voltage
- $I_{H}$ :: Holding current. The minimum value of anode current required to maintain the Thyristor in the on-state
- $I_{L}$ :: Latching current. The minimum value of anode current required to maintain the Thyristor in the on-state immediately after switching from the off-state to the on-state has occurred and the triggering signal has been removed. If not specified then it can be assumed to be three times the holding current.

It operates in 4 quadrants,
- I   :: Terminal 2 current is +ve, gate current is +ve (I+ Mode)
- II  :: Terminal 2 current is +ve, gate current is -ve (I- Mode)
- III :: Terminal 2 current is -ve, gate current is -ve (III+ Mode)
- IV  :: Terminal 2 current is -ve, gate current is +ve (III- Mode)

![220px-Triacquadrants.jpg](assets/220px-Triacquadrants.jpg)

There are triacs called snubberless (ST trademark) or 3Q, which are triacs that prevent you from triggering them on quadrant IV (See Sources below for more reading), and have higher $dV/dt$ and $dI/dt$, making them better for use with inductive loads. If not using a snuberless triac for this scenario then a [[RC Snubber]] circuit should be implemented.

## Triggering
### DIAC
Common to use a [[DIAC]] for triggering a triac in quadrants I and III. See circuit below,

![NRGKP.jpg](assets/NRGKP.jpg)

### Opto Triacs
Look into using opto triacs for triggering

[Triac Tutorial](https://www.electronics-tutorials.ws/power/triac.html)
[How Triacs Work](https://uk.rs-online.com/web/content/discovery/ideas-and-advice/how-triacs-work)
[Decoding Triac Datasheets: A Comprehensive Guide for PCB Designers](https://www.allpcb.com/blog/pcb-design/decoding-triac-datasheets--a-comprehensive-guide-for-pcb-designers.html)
[(PDF) Thyristor Applications Information](assets/THYAPPS.pdf)
[(PDF) Three-quadrant triacs bring major benefits to OEMs](assets/DSANXP0100024.pdf)
[(PDF) AN437 RC snubber circuit design for triacs](assets/an437-rc-snubber-circuit-design-for-triacs-stmicroelectronics.pdf)
[(PDF) CONTROL BY A TRIAC FOR AN INDUCTIVE LOAD](assets/AN_Triac_InductiveSwitching_SGS.pdf)
