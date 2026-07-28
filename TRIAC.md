# TRIAC
Stands for "triode for alternating current". It is two [[Thyristor]] in anti-parallel. Three-terminal device with Main Terminals 1 & 2 (MT1 & MT2) as well as a Gate (G) terminal. In most applications the G terminal is associated with MT2. The current to the gate flows between the gaterminal and MT1.

![10_TRIACs_Illustration_Guides_Assets.webp](assets/10_TRIACs_Illustration_Guides_Assets.webp)

Important parameters are,
- $V_{DRM/RRM}$ :: Max peak voltage allowed across the device
- $I_{T}$ :: Max current through device; can be RMS or average
- $I_{GT}$ :: Gate trigger current
- $V_{GT}$ :: Gate trigger voltage
- $I_{H}$ :: Holding current. The minimum value of anode current required to maintain the Thyristor in the on-state
- $I_{L}$ :: Latching current. If the current through the device doesn not reach the latching current while it is in the on-state, it will not stay on once the gate trigger is removed.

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
Common to use opto-triacs for triggering since the triacs can then be isolated from the control circuit. See the resource below for a circuit.

[(PDF) AN5114 Controlling a Triac with a phototriac](assets/dm00451014-controlling-a-triac-with-a-phototriac-stmicroelectronics.pdf)

### Zero Cross Detection
Used to know when to trigger a triac. See [[Zero Cross Detection]].

## Reading
- [Triac Tutorial](https://www.electronics-tutorials.ws/power/triac.html)
- [How Triacs Work](https://uk.rs-online.com/web/content/discovery/ideas-and-advice/how-triacs-work)
- [Triac vs. Relay](https://electronics.stackexchange.com/questions/3352/triac-versus-relay/3647#3647)
- [(PDF) AN2703 Parameter list for SCRs, Triacs, AC Switches, and Diacs](assets/an2703-parameter-list-for-scrs-triacs-ac-switches-and-diacs-stmicroelectronics.pdf)
- [(PDF) Thyristor Applications Information](assets/THYAPPS.pdf)
- [(PDF) AN303 Thyristors and TRIACs: latching current](assets/an303-thyristors-and-triacs-latching-current-stmicroelectronics.pdf)
- [(PDF) Three-quadrant triacs bring major benefits to OEMs](assets/DSANXP0100024.pdf)

- [(PDF) CONTROL BY A TRIAC FOR AN INDUCTIVE LOAD](assets/AN_Triac_InductiveSwitching_SGS.pdf)
- [(PDF) AN307 USE OF TRIACS ON INDUCTIVE LOADS](assets/AN307.pdf)
- [(PDF) AN308 TRIAC analog control circuits for inductive loads](assets/an308-triac-analog-control-circuits-for-inductive-loads-stmicroelectronics.pdf)
- [(PDF) AN-3003 Applications of Random Phase Crossing Triac Drivers](<assets/AN-3003 Applications of Random Phase Crossing Triac Drivers.pdf>)
- [(PDF) Universal motor speed control and light dimmer with TRIAC and ST7LITE microcontroller](<assets/Universal motor speed control with TRIAC.pdf>)
- [(PDF) AN4363 How to select the triac, ACS, or ACST that fits your application](assets/an4363-how-to-select-the-triac-acs-or-acst-that-fits-your-application-stmicroelectronics.pdf)

