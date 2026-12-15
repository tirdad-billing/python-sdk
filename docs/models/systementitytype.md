# SystemEntityType

## Example Usage

```python
from tirdad_sdk.models import SystemEntityType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: SystemEntityType = "feature"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"feature"`
- `"customer"`
- `"plan"`
- `"subscription"`
- `"invoice"`
- `"payment"`
- `"credit_note"`
- `"refund"`
- `"bank_transaction"`
- `"alias"`
- `"wallet"`
- `"entitlement"`
- `"checkout_session"`
- `"payment_method"`
- `"price"`
- `"event"`
- `"commitment"`
- `"billing_term"`
- `"billing_instalment"`
