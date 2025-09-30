# KiCAD Plugins
- Developing plugins for KiCAD is done using [[Python]].
- Used to use Simplified Wrapper and Interface Generator ([SWIG](https://www.swig.org/)) type bindings, but now it recommends to use the [IPC API](https://dev-docs.kicad.org/en/apis-and-binding/ipc-api/index.html) and the SWIG bindings will be deprecated.
- Until now the [kicad-python](https://github.com/atait/kicad-python) fork made by atait was used.
- After KiCAD v9, they recommend using their own [kicad-python](https://gitlab.com/kicad/code/kicad-python), with the [docs here](https://docs.kicad.org/kicad-python-main/).

## Directory Structure
See the [round tracks example](https://gitlab.com/kicad/code/kicad-python/-/tree/main/examples/round_tracks) for how the directory should look like. Needs a `plugin.json` and `icon.png`. To check if it works from KiCAD place this entire directory in `C:\Users\<username>\Documents\KiCad\9.0\plugins`.

## Uploading to Plugin and Content Manager
To upload to the PCM, ([repo link](https://gitlab.com/kicad/addons/metadata)) you need to have a `metadata.json` file and the directory structure should adhere to the guidelines described [here](https://dev-docs.kicad.org/en/addons/index.html).

## How To Develop
- Use [kicad-python](https://gitlab.com/kicad/code/kicad-python) by doing `pip install kicad-python`.
- Use the Python bindings by enabling the option in Preferences -> Plugins.
- Also select the pythonw.exe used by the system when executing `python`. For example it might be here, `C:\Users\USERNAME\AppData\Local\Programs\Python\Python313\pythonw.exe`.

### GUI
- For the GUI they use [wxFormBuilder](https://github.com/wxFormBuilder/wxFormBuilder) to generate the wxWidgets code.
- Taken from the [examples](https://gitlab.com/kicad/code/kicad-python/-/tree/main/examples).

#### wxFormBuilder Tutorial
- Taken from [here](https://www.slideshare.net/slideshow/wxformbuilder-tutorial-on-a-gui-for-making-guis-for-python/57671742) and [here](https://www.codtronic.com/blog/windows/creating-a-simple-wxwidgets-calculator-form-using-wxformbuilder/) and [here](https://vcansimplify.wordpress.com/2013/04/08/ultra-quick-guis-with-wxformbuilderpython/) and [here](https://www.tutorialspoint.com/wxpython/wxpython_gui_builder_tools.htm).
- [Docs Class Index for wxWidgets](https://docs.wxwidgets.org/stable/classes.html).
- Need to add a form dialogue first, then sizers must be added to place the objects.
- Make sure to give them the correct size, alignments, and borders.
- Functionalities for the objects is defined in the 'Events' tap, which is next to 'Object Properties'. Add a function there which would be defined later.
- Generate the GUI file. Make sure the code generate is in Python by clicking on the project in the 'Object Tree' and changing the 'code_generation' property to 'Python'.
- Now in the actual Python file where the functionalities will happen, this will be added to the bottom of the file (taken from the [kicad-python example](https://gitlab.com/kicad/code/kicad-python/-/blob/main/examples/round_tracks/round_tracks_action.py)) ,
```python
if __name__ == "__main__":
    app = wx.App()
    rt = NetClassClearanceMatrix()
    rt.ShowModal()
    rt.Destroy()
```
- Import the wx filse and the new gui.py file at the top of the file,
```python
import wx
import gui
```
- In the body of the file, another class must be created that inherits the `MainFrame` class from the GUI file,
```python
class RoundTracks(MainFrame):
    def __init__(self):
        super(RoundTracks, self).__init__(None)
		...
```
This is done using `super()`. Passing the two arguements is the same as just calling `super()`, but better to pass them to show what is happening ([Source](https://peps.python.org/pep-3135/)). The functions that were also defined before must be defined within this new class. In the example above this would be `RoundTracks`.

Just a note because this took me hours to figure out. Use this below to refresh the window if new data is loaded,
```python
# Gets the best size based on the new grid size
self.SetSizeHints(self.GetBestSize(), self.GetBestSize())

# Fits the window to the new size
self.Fit()
```