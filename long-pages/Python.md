# Python
Notes about Python.

[The Zen of Python](https://peps.python.org/pep-0020/)

- Good to be Pythonic.
	- Use list comprehensions, generator expressions, etc.
- Variables in Python are essentially objects, same with functions.
	- Can assign variables to dictionary values as shown [here](https://stackoverflow.com/questions/9205081/is-there-a-way-to-store-a-function-in-a-list-or-dictionary-so-that-when-the-inde).
- Way to specify the variable and return type in a function is,
```
  def func(var1 : str, var2: MyClass) -> None
```
- Specify the return with the `return` keyword.
- Use a `requirements.txt` file to install project dependencies using,`pip install -r requirements.txt`.
	- To uninstall, use `pip uninstall -r requirements.txt`.
- If outputing symbols, sometimes the output file needs to be encoded with `utf-8-sig` ([Source](https://stackoverflow.com/questions/57061645/why-is-%C3%82-printed-in-front-of-%C2%B1-when-code-is-run)).