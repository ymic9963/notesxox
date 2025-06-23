- Developing plugins for KiCAD is done using [[Python]].
- Used to use Simplified Wrapper and Interface Generator ([SWIG](https://www.swig.org/)) type bindings, but now it recommends to use the [IPC API](https://dev-docs.kicad.org/en/apis-and-binding/ipc-api/index.html) and the SWIG bindings will be deprecated.
	- Until now the [kicad-python](https://github.com/atait/kicad-python) fork made by atait was used.
	- After KiCAD v9, they recommend to use their own [kicad-python](https://gitlab.com/kicad/code/kicad-python).

## GUI
- For the GUI they use [wxFormBuilder](https://github.com/wxFormBuilder/wxFormBuilder) to generate the wxWidgets code.
- Taken from the [examples](https://gitlab.com/kicad/code/kicad-python/-/tree/main/examples).

## wxFormBuilder Tutorial
- Taken from [here](https://www.slideshare.net/slideshow/wxformbuilder-tutorial-on-a-gui-for-making-guis-for-python/57671742) and [here](https://www.codtronic.com/blog/windows/creating-a-simple-wxwidgets-calculator-form-using-wxformbuilder/) and [here](https://vcansimplify.wordpress.com/2013/04/08/ultra-quick-guis-with-wxformbuilderpython/) and [here](https://www.tutorialspoint.com/wxpython/wxpython_gui_builder_tools.htm).
- Need to add a form dialogue first, then sizers must be added to place the objects.
- Make sure to give them the correct size, alignments, and borders.
- Functionalities for the objects is defined in the 'Events' tap, which is next to 'Object Properties'. Add a function there which would be defined later.
- Generate the GUI file. Make sure the code generate is in Python by clicking on the project in the 'Object Tree' and changing the 'code_generation' property to 'Python'.
- Now in the actual Python file where the functionalities will happen, this will be added to the bottom of the file,
```python
if __name__ == '__main__':
    app = wx.App(False)
    frame = MainFrame(parent=None)
    frame.Show()
    app.MainLoop()
```
What this tells Python to do is to create an instance of the `wx.App` class. The `False` parameter tells wxPython that it shouldn't redirect stdout to a new window. Next we create an instance of your class, `MainFrame` and set its parent to `None`. After that, we `Show` the frame. If we don't, the code will still work, but you won't see anything. Finally we call the application object's `MainLoop` function so that wxPython can actually start running and processing events ([Source](https://stackoverflow.com/a/35313369)).

- Import the new gui.py file and the wx files at the top of the file,
```python
#importing wx files
import wx

#import the newly created GUI file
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