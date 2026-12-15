# BankTransactionSplit


## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `customer_name`                                                                | *Optional[str]*                                                                | :heavy_minus_sign:                                                             | CustomerName is the confirmed customer's name when the line was confirmed.     |
| `lines`                                                                        | List[[models.BankTransactionSplitLine](../models/banktransactionsplitline.md)] | :heavy_minus_sign:                                                             | N/A                                                                            |
| `unapplied_amount`                                                             | *Optional[str]*                                                                | :heavy_minus_sign:                                                             | N/A                                                                            |