# Designing a DCDC Regulator
This is for [[DC to DC Converter]]. Equations below are for current continuous mode (never $I = 0$).

May also need a [[Compensation Network]].

[(XLSX) Switching Regulator Helper Spreadsheet](assets/switching-reg-calc.xlsx)

[(PDF) Step-Down DC/DC Converter Examination of Losses](assets/TWHB-01e.pdf) 

## Equations
- Ripple current equation, $\Delta I_{L} = \frac{(V_{in} - V_{out})D}{fL}$.
    - Another form of the equation not taking into account efficiency,  $\Delta I_{L} = \frac{1}{fL} V_{out}(1 - \frac{V_{out}}{V_{in}})$.
    - Reasonable starting point is $\Delta I_{L} = 0.3 I_{max}$.
    - Can also be between 0.2 and 0.4.
    - Rearranging in terms of $L = \frac{1}{f\Delta I_{L} } V_{out}(1 - \frac{V_{out}}{V_{in}})$.
- Efficiency, $\eta = P_{out}/P_{in}$.
- Duty cycle,
    - For buck, $D = V_{o}/(V_{i}\eta)$.
    - For boost, $D = (1 - \frac{V_{i}}{V_{o}})/\eta$.
    - Using efficiency in the calculation considers the power dissipation losses. If we don't care about that then it can be ommited.
- Input Capacitor, $C_{MIN} = \frac{I_{OUT} \times D(1 - D) \times 1000}{f_{sw} V_{P, max}}$,
    - Modifying the magnitude to use the actual freq, $C_{MIN} = \frac{I_{OUT} \times D(1 - D) \times 10^{6}}{f_{sw} V_{P, max}}$
    - Minimum required input cap. in $\mu F$.
    - Peak-peak ripple voltage $V_{P, max}$.
    - Recommended VPmax is 75 mVpp.
- Bulk Capacitor,
    - Find the input transient for each regulator, $\Delta I_{IN} = \frac{V_{OUT}}{V_{IN} \times \eta} \times \Delta I_{OUT} $.
        - For $ \Delta I_{OUT}$, assume the worst load current change.
            - e.g. if the load can vary between 10 mA and 1 A, the output transient is 0.990 A.
        - Load (current) transients cause larger voltage deviations on larger duty cycles which leads to larger voltage deviations.
    - Sum up all the input transients in $I_{tr}$.
    - Final eqn, $ C_{MIN} = \frac{1.21 I_{tr}^{2}L}{\Delta V^{2}}$,
        - Gives the minimum bulk capacitance, the actual value may need to be determined through experimentation.
        - Use $L = 50$ nH for stray inductance if not using an inductor, but don't use an inductor greater than 560 nH.
        - Voltage deviation $\Delta V$.
            - If the transient load current is doubled, then the input voltage disturbance is also doubled.
            - More capacitance is required if higher voltage deviation.
- Output capacitor, $C_{out} = \frac{\Delta I_{L}}{8 \times f_{s} \times \Delta V_{out}}$.
    - Desired output voltage ripple $\Delta V_{out}$.
    - Also equation with overshoot in sources.
    - Make sure to check if output capacitor can handle the current ripple.
- [(PDF) Input and Output Capacitor Selection](assets/slta055.pdf).
- [(PDF) Basic Calculation of a Buck Converter's Power Stage](assets/slva477b.pdf).

## Steps
- Decide on $V_{in}$, $V_{out}$, $I_{out, max}$, $f_{sw}$ of the regulator.
- Initially find efficiency $\eta$ through the graphs provided in the datasheet.
- Find input current by rearranging the efficiency formula, $I_{in} = P_{out}/V_{in}$.
- Use the ripple current formula to decide on an inductor value depending on the desired ripple current, $L = \frac{1}{f\Delta I_{L}} V_{out}(1 - \frac{V_{out}}{V_{in}})$.
- Input capacitor selection is normally given in the datasheet.
    - Choose a low ESR MLCC cap. with dielectric of X5R or better.
    - If no input capacitor specified, use equation above.
- Output capacitor selection should be same as input, but should follow the equation above.
- For the feedback path, best to check the datasheet of the regulator.
