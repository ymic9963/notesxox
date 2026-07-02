# Python
Notes about Python.

[The Zen of Python](https://peps.python.org/pep-0020/)

## General
Good to be Pythonic. Use list comprehensions, generator expressions, etc.

Variables in Python are essentially objects, same with functions. Can assign variables to dictionary values as shown [here](https://stackoverflow.com/questions/9205081/is-there-a-way-to-store-a-function-in-a-list-or-dictionary-so-that-when-the-inde).

Way to specify the variable and return type in a function is,
```
  def func(var1 : str|int, var2: MyClass) -> None
```
and this is a type hint which is not enforced at runtime.

Use a `requirements.txt` file to install project dependencies using,`pip install -r requirements.txt`. To uninstall, use `pip uninstall -r requirements.txt`.

If outputing symbols, sometimes the output file needs to be encoded with `utf-8-sig` ([Source](https://stackoverflow.com/questions/57061645/why-is-%C3%82-printed-in-front-of-%C2%B1-when-code-is-run)).

The [`yeild`](https://www.w3schools.com/python/ref_keyword_yield.asp) keyword returns a value from a function but does not `return` from the function. It gives a list of values. 

Use `pathlib` for paths e.g. `Path(__file__).resolve().parent / "file"` where file is in the current file's directory

Quick way to use `pickle`,

```
# To load,
with open(dir, 'rb') as f:
    obj = pickle.load(f)

# To save,
with open(dir, 'wb') as f:
    pickle.dump(obj, f, protocol=pickle.HIGHEST_PROTOCOL)
```

For regular scripts use `print()` but for more complex stuff consider using the `logging` module. See [docs](https://docs.python.org/3/howto/logging.html).

If `pip` is not recognised on Windows but it's installed, do `py -m pip [opts]`.

## Classes
- If having multiple classes with duplicate code, then the code they share can be in another base class, and then they can inherit from that class.
- If the class members use a lot of `self` values in function arguements, consider making them function members.
- If the function members might be overwritten by other subclasses (or want cleaner code) consider making them into private members by using an underscore like `_function_name()`, and they return the non-member function.

## Project Structure
Project structure should be like this,
```
project/
│
├── src/
│   ├── __init__.py
│   ├── other.py
│	└── utils.py	← your functions live here
│
├── tests/
│   ├── __init__.py
│   └── test_utils.py   ← your tests live here
```
This allows to import the the code in `utils.py` to `test_utils.py` by doing `from src.utils import *`. Any other imports in `utils.py` will be treated as modules and if they are not they should also be made relative imports e.g. in `utils.py` do `from .other.py import *`.

## Testing
[[Pytest]]
To do tests on a Python project it is recommended to use `pytest` which is installed with `pip install pytest`. Then you can use assert statements to test the code. 

As shown in the above project structure, the `test_utils.py` file will need to import from the files in `src/`. If the `src/__init__.py` file is empty (or does not exist) and does not expose functions for the module then the following code must be used so that the type of import changes depending on how the file itself is used, i.e. as a script or as a module.
```python
if __name__ == "__main__" and __package__ is None:
    # Append to the system path list so that an absolute import is allowed when using as a script
    sys.path.append(os.path.dirname(__file__))
    import kicad_netlist_reader
    main()
else:
    # Use relative imports if it is imported as a package
    from . import kicad_netlist_reader
```
The above is necessary if the `kicad_netlist_reader` module is a file. If it is then that code can be ignored and the module can just be imported at the top.
## Coverage
[[Pytest]]

## GUI
`wxPython` is a good option for a GUI since you can build apps with wxFormBuilder. See [[KiCAD Plugins]] for an example. It can also be tested with `pytest`. To test a GUI app you would need to use pytest fixtures like so,
```python
import pytest
import wx
from my_app import MyFrame

@pytest.fixture(scope="module")
def app():
    app = wx.App()
    yield app
    app.Destroy()

@pytest.fixture
def frame(app):
    frame = MyFrame()
    yield frame
    frame.Destroy()

def test_frame_title(frame):
    assert frame.GetTitle() == "My wxPython App"
```
## Documentation
To document Python code, docstrings are used after the function declaration. There style guides like the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html), [Numpy Style Guide](https://numpydoc.readthedocs.io/en/latest/format.html), and [Sphinx](https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html). Official ones also exist like [PEP 8](https://peps.python.org/pep-0008/) for Python code and [PEP 257](https://peps.python.org/pep-0257/) for docstring conventions. Professionally, Sphinx should be used with [`autodoc`](https://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html#module-sphinx.ext.autodoc). Create a `docs/` directory and specify that with `spinx-quickstart docs`. In the `conf.py` file specify the source path like so,
```python
import sys
from pathlib import Path

sys.path.insert(0, str(Path('..', '.').resolve()))
```
This would work if the project source looks like this, with `conf.py` in `docs/` and source files in `src/`.
```
C:.
├───src
│   ├───docs   
└───tests
```
Then do `sphinx-build -M html . .\_build\ ` to build the docs.

In Neovim, the Neogen plugin can be used to generate the reST docstrings by changing its Python language settings since it defaults to Google docstrings. 

To use Sphinx with GitHub pages, see [here](https://www.sphinx-doc.org/en/master/tutorial/deploying.html#id5).

## Virtual Environments
It is recommended to use virtual environments in Python so that the dependencies for a project are defined locally and not globally on the system's Python. On Linux it is not recommended to install packages ontop of the system Python although that can be overwritten. To use virtual environments, install the `python-venv` module with,
```
pip install python-venv
```
and then create a `venv` with,
```
python -m venv /path/to/new/virtual/environment
```
Then it must be activated using (this depends on OS, see docs),
```
source <venv>/bin/activate
```
and after finishing, deactivated using,
```
deactivate
```

([Source](https://docs.python.org/3/library/venv.html#))

[Python Packaging User Guide](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/)
