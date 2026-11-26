# PaymentTermsType

DAYS (due payment_terms_days after the issue date), DUE_ON_RECEIPT, END_OF_MONTH or END_OF_NEXT_MONTH.

## Example Usage

```python
from tirdad_sdk.models import PaymentTermsType

# Open enum: unrecognized values are captured as UnrecognizedStr
value: PaymentTermsType = "DAYS"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"DAYS"`
- `"DUE_ON_RECEIPT"`
- `"END_OF_MONTH"`
- `"END_OF_NEXT_MONTH"`
