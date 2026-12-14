# DataType

## Example Usage

```python
from tirdad_sdk.models import DataType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: DataType = "string"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"string"`
- `"number"`
- `"date"`
- `"array"`
