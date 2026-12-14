# CreateContractChargeRequest


## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `billing_period`                                               | [Optional[models.BillingPeriod]](../models/billingperiod.md)   | :heavy_minus_sign:                                             | N/A                                                            |
| `billing_period_count`                                         | *Optional[int]*                                                | :heavy_minus_sign:                                             | N/A                                                            |
| `billing_terms`                                                | List[[models.BillingTermInput](../models/billingterminput.md)] | :heavy_check_mark:                                             | N/A                                                            |
| `description`                                                  | *Optional[str]*                                                | :heavy_minus_sign:                                             | N/A                                                            |
| `display_name`                                                 | *Optional[str]*                                                | :heavy_minus_sign:                                             | N/A                                                            |
| `metadata`                                                     | Dict[str, *str*]                                               | :heavy_minus_sign:                                             | N/A                                                            |
| `product_id`                                                   | *Optional[str]*                                                | :heavy_minus_sign:                                             | N/A                                                            |
| `product_lookup_key`                                           | *Optional[str]*                                                | :heavy_minus_sign:                                             | N/A                                                            |
| `total_amount`                                                 | *Optional[str]*                                                | :heavy_minus_sign:                                             | N/A                                                            |