# LTspice
Notes on LTspice

`CTRL+ALT+SHIFT+R` to re-annotate

[AKO](https://ltwiki.org/?title=Undocumented_LTspice#AKO_Aliases_.28A_Kind_Of.29)

To create parameters use the following, and use the value with `{NAME}` in the component value field,
```
.param NAME=VALUE
```

Use the following to do multiple simulations on with different values where X is used in the component value field as `{X}`.
```
.STEP PARAM X LIST 0.1u 0.2u 0.3u
```
[Repeated analysis using .STEP](https://www.analog.com/en/resources/technical-articles/ltspice-using-the-step-command-to-perform-repeated-analysis.html)

[LTspice How to: Importing Third-Party Models](https://www.analog.com/en/resources/technical-articles/ltspice-how-to-import-third-party-models.html)

To measure a max voltage value for a wave use,
```
.meas TRAN Vmax MAX V(Vout)
```
and read the output logs in View->Output Log

To view frequency of a wave, use cursors.
## Components
### MOSFETs
[SPICE MODEL PARAMETERS OF MOSFETS](https://www.seas.upenn.edu/~jan/spice/spice.MOSparamlist.html)
[MOSFET Simulation Guide](https://www.seas.upenn.edu/~jan/LTspice/ESE216LTSpiceMOSGuide.pdf)

### Switches
Use voltage control switches (`sw` component) to emulate switching behaviour it LTspice. Use this SPICE directive to define the switch,
```
.model MySW SW(Ron=1 Roff=1Meg Vt=.5 Vh=-.4)
```
and then use `MYSW` as the reference for the switch.
([Source](https://www.analog.com/en/resources/technical-articles/ltspiceiv-voltage-controlled-switches.html))

### OpAmps
Use the universal opamp with the supply rails and if possible use the actual component.

### Zener Diodes
Use the following directive to create a simple Zener,
```
.model Dzener D(Ron=0.2 Roff=1Meg Vfwd=0.7 Vrev=3.6)
```

## Links
Model links [here](https://ltwiki.org/index.php?title=SPICE_Model_Links), [here](http://bordodynov.ltwiki.org/),
[r/PCB SPICE](https://www.reddit.com/r/PrintedCircuitBoard/wiki/spice/)
[r/AskElectronics SPICE](https://old.reddit.com/r/AskElectronics/wiki/index)
[LTspice Information Centre](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html)
[LTspice Recommended Reading List](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator/ltspice-recommended-reading-list.html)
[LTspice Cheat Sheet](https://www.analog.com/media/en/news-marketing-collateral/solutions-bulletins-brochures/ltspice-keyboard-shortcuts-ink-saver.pdf)
[Loads of example circuits](https://github.com/mick001/Circuits-LTSpice)
[(PDF) ROHM - How to Use LTspice Models](assets/how_to_use_ltspice_models_an-e.pdf)
[SPICE Overview](https://www.seas.upenn.edu/~jan/spice/spice.overview.html)
[Bordodynov's Electronics web page](http://bordodynov.ltwiki.org/)
[(PDF) Wurth - The LTspice XVII Simulator eBook](assets/the-ltspice-xvii-simulator-ebook.pdf)

[(PDF) ADI LTspice and Other Tools](<assets/ADI Power Supply Seminar Section 2.pdf>)
