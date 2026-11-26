# ~~SubscriptionResponseV2PaymentTerms~~

Deprecated: use payment_terms_type and payment_terms_days. "<days> NET" (days 1–365), DUE_ON_RECEIPT, END_OF_MONTH or END_OF_NEXT_MONTH.

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

## Example Usage

```python
from tirdad_sdk.models import SubscriptionResponseV2PaymentTerms

# Open enum: unrecognized values are captured as UnrecognizedStr
value: SubscriptionResponseV2PaymentTerms = "15 NET"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"15 NET"`
- `"30 NET"`
- `"45 NET"`
- `"60 NET"`
- `"75 NET"`
- `"90 NET"`
- `"DUE_ON_RECEIPT"`
- `"END_OF_MONTH"`
- `"END_OF_NEXT_MONTH"`
