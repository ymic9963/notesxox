# Transport model
Also called T-model. Used for modelling transistors.

![IL9zJ3Wk.png](assets/IL9zJ3Wk.png)

Used to find $R_{IN}$ when biasing transistors. From the image above $V_{IN} = I_{E}r_{e} + I_{E}R_{E} = I_{E}(r_{e} + R_{E})$ and $I_{E} = I_{B} + I_{C} = I_{B} + \beta∗I_{C} = I_{B}(\beta + 1)$. Therefore $V_{IN} = I_{B}(\beta + 1)(r_{e}+ R_{E})$ and $R_{IN} = \frac{V_{IN}}{I_{B}} = (\beta + 1)(r_{e} + R_{E})$. Sometimes this is approximated to be $\beta R_{E}$.

Note that we want $R_{E} >> r_{e}$ because $r_{e}$ is vary variable!

[(ESE) Find input impedance of BJT circuit](https://electronics.stackexchange.com/questions/751756/find-input-impedance-of-bjt-circuit/751760#751760)
