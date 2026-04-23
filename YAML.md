# YAML
YAML Ain't Markup Language

[yaml.org](https://yaml.org/)

A Markup language similar to XML. It was made with [[JSON]] in mind and is considered a superset of it.

[yamllint](https://github.com/adrienverge/yamllint) for linting
[yamlfmt](https://github.com/python-jsonschema/jsonschema/) for auto-formatting

Can use JSON schemas to validate a YAML file. Example snippet below using Python and [jsonschema](https://github.com/python-jsonschema/jsonschema/),

```python
import json
import yaml
from jsonschema import validate, ValidationError

# Load YAML data
with open("KiCad-Custom-Rules.yaml") as f:
    data = yaml.safe_load(f)

# Load JSON Schema
with open("schema.json") as f:
    schema = json.load(f)

# Validate
try:
    validate(instance=data, schema=schema)
    print("Valid!")
except ValidationError as e:
    print("Validation failed:")
    print(e)
```
