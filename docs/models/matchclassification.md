# MatchClassification

## Example Usage

```python
from tirdad_sdk.models import MatchClassification

# Open enum: unrecognized values are captured as UnrecognizedStr
value: MatchClassification = "exact_match"
```


## Values

This is an open enum. Unrecognized values will not fail type checks.

- `"exact_match"`
- `"partial_payment"`
- `"multiple_invoices"`
- `"overpayment"`
- `"likely_match"`
- `"ambiguous_match"`
- `"unknown_customer"`
- `"customer_unclear"`
- `"no_matching_invoice"`
- `"double_payment"`
- `"currency_mismatch"`
- `"not_customer_payment"`
- `"suggestion_failed"`
