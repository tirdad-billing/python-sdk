# Recognition

Recognition is straight_line (over ServiceDuration, or from ServiceStart to ServiceEnd) or point_in_time
(on DeliveryDate).

## Example Usage

```python
from tirdad_sdk.models import Recognition

# Open enum: unrecognized values are captured as UnrecognizedStr
value: Recognition = "straight_line"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"straight_line"`
- `"point_in_time"`
