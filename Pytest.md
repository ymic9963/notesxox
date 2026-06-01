# Pytest
Notes on Pytest

## Testing
Do `pip install pytest` and run `pytest` on the directory with an `__init__.py` and the testing Python script. Can also do `pytest -k "test name"` to execute specific tests.

## Coverage
To get the coverage of the code use `pytest-cov` which is a coverage plugin for pytest. Install with `pip install pytest-cov` and run with `pytest --cov`. Generate an html report by doing `pytest --cov --cov-report=html:abom-cov`.
