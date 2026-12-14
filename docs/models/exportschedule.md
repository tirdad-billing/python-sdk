# ExportSchedule


## Fields

| Field                             | Type                              | Required                          | Description                       |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `day_of_month`                    | *Optional[int]*                   | :heavy_minus_sign:                | Required for monthly.             |
| `day_of_week`                     | *Optional[int]*                   | :heavy_minus_sign:                | Required for weekly; 0 is Sunday. |
| `hour`                            | *Optional[int]*                   | :heavy_minus_sign:                | N/A                               |
| `minute`                          | *Optional[int]*                   | :heavy_minus_sign:                | N/A                               |
| `timezone`                        | *str*                             | :heavy_check_mark:                | N/A                               |