# Python
Notes about Python.

[The Zen of Python](https://peps.python.org/pep-0020/)

## General
- Good to be Pythonic.
	- Use list comprehensions, generator expressions, etc.
- Variables in Python are essentially objects, same with functions.
	- Can assign variables to dictionary values as shown [here](https://stackoverflow.com/questions/9205081/is-there-a-way-to-store-a-function-in-a-list-or-dictionary-so-that-when-the-inde).
- Way to specify the variable and return type in a function is,
```
  def func(var1 : str|int, var2: MyClass) -> None
```
- Specify the return with the `return` keyword.
- Use a `requirements.txt` file to install project dependencies using,`pip install -r requirements.txt`.
	- To uninstall, use `pip uninstall -r requirements.txt`.
- If outputing symbols, sometimes the output file needs to be encoded with `utf-8-sig` ([Source](https://stackoverflow.com/questions/57061645/why-is-%C3%82-printed-in-front-of-%C2%B1-when-code-is-run)).

## Project Structure
Project structure should be like this,
```
project/
│
├── src/
│   ├── __init__.py
│   └── utils.py        ← your functions live here
│
├── tests/
│   ├── __init__.py
│   └── test_utils.py   ← your tests live here
```
This allows to import the the code in `utils.py` to `test_utils.py` by doing `from src.utils import *`. Any other imports in `utils.py` will be treated as modules and if they are not they should also be made relative imports.

## Testing
To to tests on a Python project it is reccomended to use `pytest` which is installed with `pip install pytest`. Then you can use assert statements to test the code. 
