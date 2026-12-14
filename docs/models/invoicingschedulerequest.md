# InvoicingScheduleRequest


## Fields

| Field                                        | Type                                         | Required                                     | Description                                  |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| `contract_ids`                               | List[*str*]                                  | :heavy_minus_sign:                           | N/A                                          |
| `currency`                                   | *str*                                        | :heavy_check_mark:                           | N/A                                          |
| `period_end`                                 | *str*                                        | :heavy_check_mark:                           | YYYY-MM, at most 36 months from period_start |
| `period_start`                               | *str*                                        | :heavy_check_mark:                           | YYYY-MM                                      |
| `subscription_ids`                           | List[*str*]                                  | :heavy_minus_sign:                           | N/A                                          |