- Developing plugins for KiCAD is done using [[Python]].
- Used to use Simplified Wrapper and Interface Generator ([SWIG](https://www.swig.org/)) type bindings, but now it recommends to use the [IPC API](https://dev-docs.kicad.org/en/apis-and-binding/ipc-api/index.html) and the SWIG bindings will be deprecated.
	- Until now the [kicad-python](https://github.com/atait/kicad-python) fork made by atait was used.
	- After KiCAD v9, they recommend to use their own [kicad-python](https://gitlab.com/kicad/code/kicad-python).

## GUI
- For the GUI they use [wxFormBuilder](https://github.com/wxFormBuilder/wxFormBuilder) to generate the wxWidgets code.
- Taken from the [examples](https://gitlab.com/kicad/code/kicad-python/-/tree/main/examples).